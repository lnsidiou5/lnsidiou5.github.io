---
title: 'Running Qwen4-35B-A3B NVFP4 on a DGX Spark'
date: 2026-12-10
permalink: /posts/2026/12/dgx-spark-qwen4-35b/
excerpt: 'Deploy the NVFP4 build of Qwen4-35B-A3B on a DGX Spark with Docker Compose and vLLM, leaving room for ComfyUI.'
tags:
  - dgx-spark
  - llm
  - vllm
  - docker
  - tutorial
---

**Contents**

* TOC
{:toc}

This is part of my DGX Spark series. [The model switcher post](/posts/2026/11/dgx-spark-model-switcher/) shows how all the pieces fit together.

## Why this model

The reason is memory. [Qwen3.8 Flash-Next](/posts/2026/10/dgx-spark-qwen38-flash-next/) fills nearly all of it, so I can't run that next to ComfyUI. Qwen4-35B-A3B is the LLM I run when [ComfyUI](/posts/2026/10/dgx-spark-comfyui/) has 16 GB reserved, alongside [Ollama](/posts/2026/10/dgx-spark-ollama/).

I use the [RadixArk/Qwen4-35B-A3B-NVFP4](https://huggingface.co/RadixArk/Qwen4-35B-A3B-NVFP4) checkpoint, a quantized derivative of [Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B), deployed with Docker Compose under `~/qwen4-nvfp4`.

## Directory layout

```text
~/qwen4-nvfp4/
├── compose.yaml
└── model/
    ├── config.json
    ├── configuration.json
    ├── generation_config.json
    ├── hf_quant_config.json
    ├── model-00001-of-00011.safetensors
    ├── ...
    ├── model-00011-of-00011.safetensors
    ├── model.safetensors.index.json
    ├── tokenizer-compat/
    ├── tokenizer_config.json
    ├── tiktoken.model
    └── ...             # processor, tokenizer, README, and support files
```

## 1. Check prerequisites

Make sure you have Docker (with Compose, check with `docker compose version`) and enough storage.

```bash
command -v docker python3
df -h "$HOME"
```

The upstream setup reports about 46.9 GB for the NVFP4 checkpoint. Leave extra room for the Docker image and working space.

## 2. Install the Hugging Face CLI, if needed

If `hf --help` already works, skip the venv. Otherwise:

```bash
mkdir -p "$HOME/qwen4-nvfp4"
python3 -m venv "$HOME/qwen4-nvfp4/.hf-venv"
"$HOME/qwen4-nvfp4/.hf-venv/bin/pip" install 'huggingface_hub[cli]'
```

Select whichever CLI is available:

```bash
if command -v hf >/dev/null 2>&1; then
  HF=hf
else
  HF="$HOME/qwen4-nvfp4/.hf-venv/bin/hf"
fi
"$HF" --help
```

If the Hub asks for authentication, run `"$HF" auth login` interactively. Never put an access token in `compose.yaml` or a shell script.

## 3. Download the checkpoint

```bash
"$HF" download RadixArk/Qwen4-35B-A3B-NVFP4 \
  --local-dir "$HOME/qwen4-nvfp4/model"
```

This is the NVFP4 repository, not the FP8 checkpoint. Let the command finish, and don't start several downloads into the same folder.

## 4. Create compose.yaml

Save this as `~/qwen4-nvfp4/compose.yaml`:

```yaml
services:
  qwen4-nvfp4:
    image: vllm/vllm-openai@sha256:63a160daa7b2c7eac713d2097c6d84d52d4ccf9a935788acdd610a563d39d286
    container_name: qwen4-nvfp4
    restart: "no"
    gpus: all
    ipc: host
    ulimits:
      memlock: -1
      stack: 67108864
    ports:
      - "18400:8000"
    volumes:
      - ./model:/models/qwen4:ro
    environment:
      HF_HUB_OFFLINE: "1"
      VLLM_USE_RUST_FRONTEND: "1"
    command:
      - /models/qwen4
      - --served-model-name
      - qwen4-35b-a3b-nvfp4
      - --host
      - 0.0.0.0
      - --port
      - "8000"
      - --trust-remote-code
      - --tensor-parallel-size
      - "1"
      - --max-model-len
      - "262144"
      - --kv-cache-memory-bytes
      - "5905580032"
      - --max-num-seqs
      - "4"
      - --kv-cache-dtype
      - fp8
      - --attention-config.indexer_kv_dtype
      - fp8
      - --disable-flashinfer-autotune
      - --enable-prefix-caching
      - --enable-auto-tool-choice
      - --tool-call-parser
      - qwen4
      - --reasoning-parser
      - qwen4
      - --engram-config
      - '{"disk_offload":true}'
```

Some notes on this configuration:

- The `./model` mount makes the weights available at `/models/qwen4` inside the container.
- The pinned image digest keeps the runtime reproducible.
- `--engram-config '{"disk_offload":true}'` selects disk-backed n-gram offload.
- The weights are NVFP4, while `--kv-cache-dtype fp8` sets a separate FP8 KV cache.
- The KV cache gets an explicit 5.5 GiB (`5905580032` bytes), with four request slots and no `--gpu-memory-utilization`. Four slots don't promise four simultaneous 262,144-token requests, so check the capacity reported in the logs.
- `"18400:8000"` publishes port 18400 on **all** host interfaces. `--host 0.0.0.0` only controls the process inside the container.

Validate the file:

```bash
cd "$HOME/qwen4-nvfp4"
docker compose config --quiet
docker compose config
```

The first command should exit 0. Then check the model mount, image digest, GPU reservation, port and disk-offload argument in the rendered output. This checks the syntax, not that the model will start.

## 5. Start and verify

Make sure port 18400 is free, then:

```bash
cd "$HOME/qwen4-nvfp4"
docker compose pull
docker compose up -d
docker compose ps
docker compose logs --tail=100
```

`up -d` returning successfully means the container started, not that the model is ready. Test the endpoint:

```bash
curl --fail --silent --show-error http://spark:18400/v1/models
curl --fail --silent --show-error \
  http://spark:18400/v1/chat/completions \
  -H 'Content-Type: application/json' \
  -d '{"model":"qwen4-35b-a3b-nvfp4","messages":[{"role":"user","content":"Say ready."}],"max_tokens":32}'
```

You should get JSON listing `qwen4-35b-a3b-nvfp4` and a generated response. Then check the running arguments and resource use:

{% raw %}
```bash
docker inspect qwen4-nvfp4 --format '{{json .Args}}' | grep -F disk_offload
docker compose logs --tail=100 qwen4-nvfp4
free -h
```
{% endraw %}

Confirm the arguments include `disk_offload` set to `true`, and check the logs for a successful model load and the reported KV capacity. If Ollama and ComfyUI are also running, watch memory and swap during a completion. The Spark's memory is unified, so don't assume Docker's memory statistic covers GPU allocations, and remember the 5.5 GiB KV cache is not the model's total memory use.

## Sources

- [RadixArk NVFP4 checkpoint and model card](https://huggingface.co/RadixArk/Qwen4-35B-A3B-NVFP4)
- [Qwen4 DGX Spark setup repository](https://github.com/tonyd2wild/Qwen4-35B-A3B-DGX-Spark)
- [Reference NVFP4 vLLM launcher](https://github.com/tonyd2wild/Qwen4-35B-A3B-DGX-Spark/blob/main/launch/vllm_nvfp4.sh)
- [Reference CONTEXT launcher with Engram disk offload](https://github.com/tonyd2wild/Qwen4-35B-A3B-DGX-Spark/blob/main/launch/context.sh)
