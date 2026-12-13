---
title: 'Running Ollama on a DGX Spark with Docker'
date: 2026-10-23
last_modified_at: 2026-12-10
permalink: /posts/2026/10/dgx-spark-ollama/
excerpt: 'Run Ollama in Docker on a DGX Spark, reachable over your private network, and download an NVFP4 GGUF build of Qwen3.8 27B.'
tags:
  - dgx-spark
  - llm
  - ollama
  - docker
  - tutorial
---

**Contents**

* TOC
{:toc}

This is part of my DGX Spark series. [The model switcher post](/posts/2026/11/dgx-spark-model-switcher/) shows how all the pieces fit together.

I originally used Ollama to run `qwen3.8:27b`.

*Updated December 10, 2026: I've since switched to the newer [Qwen4-35B](/posts/2026/12/dgx-spark-qwen4-35b/). Ollama stays in my [model switcher](/posts/2026/11/dgx-spark-model-switcher/) for quickly testing other models, though it usually sits unused.*
{: .notice--info}

## Set up the folder

The port is bound to the Spark's [NetBird](/posts/2026/12/self-hosted-netbird-setup/) IP, so Ollama is reachable over my private network.

```bash
mkdir -p ~/ollama
cd ~/ollama
mkdir data
NETBIRD_IP=$(netbird status --ipv4)
echo "NETBIRD_IP=$NETBIRD_IP" > .env
nano docker-compose.yml
```

## The Compose file

```yaml
services:
  ollama:
    image: ollama/ollama:latest
    container_name: ollama
    restart: unless-stopped
    ports:
      - "${NETBIRD_IP}:11434:11434"
    volumes:
      - ./data:/root/.ollama
    environment:
      - OLLAMA_HOST=0.0.0.0:11434
      - OLLAMA_KEEP_ALIVE=5m
      - OLLAMA_CONTEXT_LENGTH=262144
      - OLLAMA_FLASH_ATTENTION=1
      - OLLAMA_KV_CACHE_TYPE=q8_0
      - OLLAMA_NUM_PARALLEL=2
      - OLLAMA_MAX_LOADED_MODELS=2
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
```

## Run it

```bash
docker compose up -d
docker exec -it ollama ollama run qwen3.8:27b
```

To get a shell inside the container:

```bash
docker compose exec ollama bash
```

## Add it to OmniRoute

I add `http://spark:11434/v1/` to OmniRoute on my [Oracle Cloud server](/posts/2026/09/free-oci-server-setup/).

## Optional: download an NVFP4 build

For a more optimized model, I download an NVFP4 GGUF from Hugging Face. Do this inside the `data` folder; you'll need a Hugging Face token.

```bash
python3 -m venv hf_env
source hf_env/bin/activate
pip install huggingface_hub
nano download.py
```

```python
from huggingface_hub import hf_hub_download

# bigger/slower options: utautako/Qwen3.8-27B-NVFP4-MTP-Q8attn-GGUF
hf_hub_download(
    repo_id='akopytko/Qwen3.8-27B-NVFP4-GGUF',
    filename='Qwen3.8-27B-NVFP4-MTP-N4_0.gguf',
    local_dir='.',
    token='HF_TOKEN'
)
```

Replace `HF_TOKEN` with your token, then:

```bash
python3 download.py
deactivate
```
