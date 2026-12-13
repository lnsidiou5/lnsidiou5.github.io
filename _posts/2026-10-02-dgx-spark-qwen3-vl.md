---
title: 'Adding Vision with Qwen3-VL on a DGX Spark'
date: 2026-10-02
permalink: /posts/2026/10/dgx-spark-qwen3-vl/
excerpt: 'Run a small NVFP4 Qwen3-VL model in the memory left over by Qwen3.8 Flash-Next, and use OmniRoute to give the setup vision.'
tags:
  - dgx-spark
  - llm
  - vllm
  - vision
  - tutorial
---

**Contents**

* TOC
{:toc}

This is part of my DGX Spark series. [The model switcher post](/posts/2026/11/dgx-spark-model-switcher/) shows how all the pieces fit together.

## Why this model

The [blazux optimizations](/posts/2026/10/dgx-spark-qwen38-flash-next/) that fit Qwen3.8 Flash-Next into memory leave only about **10 GB** free. Qwen3-VL 4B in NVFP4 is small enough to use that space. The same optimizations disable vision in Flash-Next, so OmniRoute (running on my [Oracle Cloud server](/posts/2026/09/free-oci-server-setup/)) sends images to Qwen3-VL to supplement it.

## Create the Compose file

```bash
mkdir -p ~/qwen3-vl
cd ~/qwen3-vl
mkdir -p models
nano docker-compose.yml
```

```yaml
services:
  qwen3-vl:
    image: vllm/vllm-openai:latest-aarch64
    container_name: qwen3-vl
    restart: unless-stopped
    gpus: all
    ipc: host
    ports:
      - "8001:8000"
    volumes:
      - ./models:/root/.cache/huggingface
    command:
      - "JEILDLWLRMA/Qwen3-VL-4B-Instruct-NVFP4"
      - "--host"
      - "0.0.0.0"
      - "--port"
      - "8000"
      - "--quantization"
      - "compressed-tensors"
      - "--dtype"
      - "bfloat16"
      - "--max-model-len"
      - "4096"
      - "--max-num-seqs"
      - "2"
      - "--gpu-memory-utilization"
      - "0.06"
      - "--limit-mm-per-prompt"
      - '{"image":1}'
```

`--gpu-memory-utilization 0.06` is what keeps this model within the leftover memory.

## Start it

```bash
docker compose up -d
docker compose logs -f qwen3-vl
```

Wait for `Application startup complete`.

## Test it

```bash
curl http://spark:8001/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "JEILDLWLRMA/Qwen3-VL-4B-Instruct-NVFP4",
    "messages": [
      {
        "role": "user",
        "content": "Reply with exactly: Qwen3-VL is working"
      }
    ],
    "max_tokens": 32,
    "temperature": 0
  }'
```

## Add it to OmniRoute

The API is at `http://spark:8001/v1/`. Add it to OmniRoute alongside [Flash-Next](/posts/2026/10/dgx-spark-qwen38-flash-next/) so image requests can go to it.
