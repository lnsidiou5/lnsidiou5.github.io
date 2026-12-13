---
title: 'Switching Between Models on a DGX Spark with One Script'
date: 2026-11-07
last_modified_at: 2026-12-10
permalink: /posts/2026/11/dgx-spark-model-switcher/
excerpt: 'How I string together Flash-Next, Qwen3-VL, Ollama, ComfyUI and Qwen4-35B on a DGX Spark, with one shell script to switch between them and OmniRoute to reach them.'
tags:
  - dgx-spark
  - llm
  - linux
  - tutorial
---

**Contents**

* TOC
{:toc}

The Spark can't hold everything I run at once, so I wrote a small shell script, `managemodels.sh`, that switches between two setups or turns everything off.

*Updated December 10, 2026: the script now includes [Qwen4-35B-A3B](/posts/2026/12/dgx-spark-qwen4-35b/).*
{: .notice--info}

## The pieces

| Service | Port | Tutorial |
| ----- | ----- | ----- |
| Qwen3.8 Flash-Next (vLLM) | 18300 | [Flash-Next](/posts/2026/10/dgx-spark-qwen38-flash-next/) |
| Qwen3-VL 4B (vLLM) | 8001 | [Qwen3-VL](/posts/2026/10/dgx-spark-qwen3-vl/) |
| Ollama | 11434 | [Ollama](/posts/2026/10/dgx-spark-ollama/) |
| ComfyUI | 8188 | [ComfyUI](/posts/2026/10/dgx-spark-comfyui/) |
| Qwen4-35B-A3B NVFP4 (vLLM) | 18400 | [Qwen4-35B](/posts/2026/12/dgx-spark-qwen4-35b/) |

## Why two setups

Memory decides the grouping.

**Setup a: Flash-Next + Qwen3-VL.** The [blazux optimizations](/posts/2026/10/dgx-spark-qwen38-flash-next/) fit Flash-Next into memory, but only about 10 GB is left free. Qwen3-VL goes in that space. Those optimizations also disable vision in Flash-Next, so OmniRoute sends images to Qwen3-VL to supplement it.

**Setup b: Ollama + ComfyUI + Qwen4-35B.** Flash-Next leaves no room for ComfyUI, so this setup uses Qwen4-35B as the LLM, with 16 GB reserved for ComfyUI.

Ollama originally ran Qwen3.8 27B here, before I switched to the newer Qwen4-35B. I keep it in the switcher for quickly testing other models, though it usually sits unused.

**Option c** turns everything off.

## OmniRoute ties it together

OmniRoute runs on my [Oracle Cloud server](/posts/2026/09/free-oci-server-setup/) and reaches the Spark over my [NetBird network](/posts/2026/12/self-hosted-netbird-setup/), using addresses like `http://spark:18300/v1/`.

## Before you use the script

Set up each service with its tutorial first. The script starts and stops things that are already installed, and expects these folders in your home directory: `qwen3.8-Flash-DGX`, `qwen3-vl`, `qwen4-nvfp4`, `spark-comfyui` and `ollama`.

## The script

Save this as `~/managemodels.sh`:

{% raw %}
```bash
#!/bin/bash
set -u

QWEN_DIR="$HOME/qwen3.8-Flash-DGX"
VISION_DIR="$HOME/qwen3-vl"
QWEN4_DIR="$HOME/qwen4-nvfp4"
OLLAMA_CONTAINER="ollama"
COMFY_DIR="$HOME/spark-comfyui"

echo
echo "=============================="
echo "      DGX Spark Model Switch"
echo "=============================="
echo
echo "a) Qwen3.8 Flash-Next + Qwen3-VL (vLLM)"
echo "b) Ollama + ComfyUI + Qwen4-35B-A3B NVFP4"
echo "c) Everything off"
echo
read -rp "Choose [a-c]: " choice

# ----------------------------------------
# Helper functions
# ----------------------------------------

stop_ollama() {
    if docker ps --format '{{.Names}}' | grep -qx "$OLLAMA_CONTAINER"; then
        echo "Stopping Ollama..."
        docker stop "$OLLAMA_CONTAINER" >/dev/null
        echo "Ollama stopped."
    else
        echo "Ollama is already off."
    fi
}

start_ollama() {
    if docker ps --format '{{.Names}}' | grep -qx "$OLLAMA_CONTAINER"; then
        echo "Ollama is already running."
        return
    fi

    if docker ps -a --format '{{.Names}}' | grep -qx "$OLLAMA_CONTAINER"; then
        echo "Starting existing Ollama container..."
        docker start "$OLLAMA_CONTAINER" >/dev/null
    else
        echo "Ollama container does not exist."
        echo "Starting it with docker compose..."
        cd "$HOME/ollama" || return 1
        docker compose up -d || return 1
    fi

    echo "Ollama started."
}

stop_vllm() {
    if [ ! -d "$QWEN_DIR" ]; then
        echo "WARNING: $QWEN_DIR does not exist."
        return 0
    fi

    echo "Stopping Qwen3.8 Flash-Next..."

    (
        cd "$QWEN_DIR" &&
        ./flash stop
    )

    echo "Qwen3.8 Flash-Next stop requested."
}

start_vllm() {
    if [ ! -d "$QWEN_DIR" ]; then
        echo "ERROR: $QWEN_DIR does not exist."
        return 1
    fi

    echo "Starting Qwen3.8 Flash-Next..."

    (
        cd "$QWEN_DIR" &&
        ./flash start &&
        ./flash wait
    ) || return 1

    echo "Qwen3.8 Flash-Next ready."
}

# ----------------------------------------
# Qwen3-VL vision model
# ----------------------------------------

stop_vision() {
    if [ ! -f "$VISION_DIR/docker-compose.yml" ] &&
       [ ! -f "$VISION_DIR/compose.yaml" ]; then
        echo "Qwen3-VL Compose configuration not found."
        return 0
    fi

    echo "Stopping Qwen3-VL..."

    (
        cd "$VISION_DIR" &&
        docker compose down
    ) || return 1

    echo "Qwen3-VL stopped."
}

start_vision() {
    if [ ! -d "$VISION_DIR" ]; then
        echo "ERROR: $VISION_DIR does not exist."
        return 1
    fi

    echo "Starting Qwen3-VL NVFP4..."

    (
        cd "$VISION_DIR" &&
        docker compose up -d
    ) || return 1
}

# ----------------------------------------
# Qwen4-35B-A3B NVFP4 (Docker Compose, port 18400)
# ----------------------------------------

stop_qwen4() {
    if [ ! -f "$QWEN4_DIR/compose.yaml" ]; then
        echo "Qwen4 Compose configuration not found (skipping stop)."
        return 0
    fi

    echo "Stopping Qwen4 NVFP4..."
    (cd "$QWEN4_DIR" && docker compose down) || return 1
    echo "Qwen4 stopped."
}

start_qwen4() {
    if [ ! -f "$QWEN4_DIR/compose.yaml" ]; then
        echo "ERROR: $QWEN4_DIR/compose.yaml is missing"
        return 1
    fi

    echo "Starting Qwen4 NVFP4 on :18400..."
    (cd "$QWEN4_DIR" && docker compose up -d --no-build) || return 1
    echo "Qwen4 launch requested; readiness is not guaranteed until /v1/models responds."
}

# ----------------------------------------
# ComfyUI
# ----------------------------------------

stop_comfyui() {
    if [ ! -d "$COMFY_DIR" ]; then
        echo "WARNING: $COMFY_DIR does not exist."
        return 0
    fi

    echo "Stopping ComfyUI..."

    (
        cd "$COMFY_DIR" &&
        ./spark-comfyui.sh stop
    )

    echo "ComfyUI stop requested."
}

start_comfyui() {
    if [ ! -d "$COMFY_DIR" ]; then
        echo "ERROR: $COMFY_DIR does not exist."
        return 1
    fi

    echo "Starting ComfyUI with 16 GB reserved..."

    (
        cd "$COMFY_DIR" &&
        BIND_ADDR="$(netbird status --ipv4)" \
        SPARK_RESERVE_VRAM=16 \
        ./spark-comfyui.sh service
    ) || return 1

    echo "ComfyUI started."
}

# ----------------------------------------
# Main
# ----------------------------------------

case "$choice" in
    a)
        echo
        echo "Switching to Qwen3.8 Flash-Next + Qwen3-VL..."

        stop_comfyui || exit 1
        stop_ollama || exit 1
        stop_qwen4 || exit 1

        # Start large model first, then vision model.
        start_vllm || exit 1
        start_vision || exit 1
        ;;

    b)
        echo
        echo "Switching to Ollama + ComfyUI + Qwen4-35B-A3B NVFP4..."

        stop_vision || exit 1
        stop_vllm || exit 1

        start_ollama || exit 1
        start_comfyui || exit 1
        start_qwen4 || exit 1
        ;;

    c)
        echo
        echo "Turning everything off..."

        stop_vision || exit 1
        stop_vllm || exit 1
        stop_qwen4 || exit 1
        stop_ollama || exit 1
        stop_comfyui || exit 1

        echo "Everything is off."
        ;;

    *)
        echo
        echo "Invalid choice. Please enter 1, 2, or 3."
        exit 1
        ;;
esac

echo
echo "Done."
```
{% endraw %}

Make it executable and run it:

```bash
chmod +x ~/managemodels.sh
~/managemodels.sh
```

## How it works

- Each service has its own `start_` and `stop_` function, using whatever that project provides: `./flash` for Flash-Next, `./spark-comfyui.sh` for ComfyUI, and Docker for the rest.
- Switching stops the other setup **before** starting the new one, so the memory is free.
- In setup a, the large model starts first and the script waits for it to be ready before starting the vision model.
- In setup b, Qwen4 is launched but not waited on. Check `/v1/models` on port 18400 to know when it's ready.

If you haven't done the first-boot setup yet, start with my [DGX Spark and UPS setup post](/posts/2026/09/dgx-spark-setup/).
