---
title: 'Running Qwen3.8 Flash-Next on a DGX Spark'
date: 2026-10-02
permalink: /posts/2026/10/dgx-spark-qwen38-flash-next/
excerpt: 'Serve Qwen3.8 Flash-Next on a single DGX Spark with vLLM, using the blazux setup scripts, and expose it as an OpenAI-compatible API.'
tags:
  - dgx-spark
  - llm
  - vllm
  - tutorial
---

**Contents**

* TOC
{:toc}

This is part of my DGX Spark series. [The model switcher post](/posts/2026/11/dgx-spark-model-switcher/) shows how all the pieces fit together.

Qwen3.8 Flash-Next is my main model on the Spark. I run it on vLLM using [blazux/qwen3.8-Flash-DGX](https://github.com/blazux/qwen3.8-Flash-DGX), whose optimizations fit the model into the Spark's memory. Those optimizations also disable vision in Flash-Next, so I run [a small vision-language (VL) model](/posts/2026/10/dgx-spark-qwen3-vl/) alongside it, in the roughly 10 GB of memory left free.

## Quick start

```bash
cd ~
git clone https://github.com/blazux/qwen3.8-Flash-DGX.git
cd qwen3.8-Flash-DGX
./flash doctor native
./flash setup default
./flash serve default
./flash wait
./flash test
```

The rest of this post walks through the same process step by step.

## Check your system

After cloning the repository, look at the available native profiles:

```bash
./flash profiles
```

Make sure the system is ready and there is enough disk space. You want at least 140 GB free:

```bash
./flash doctor native
df -h ~
```

## Set up the Docker image

Optionally, log in to Hugging Face first to avoid rate limiting:

```bash
hf auth login
```

or:

```bash
export HF_TOKEN=hf_XXX
```

Then run the setup:

```bash
./flash setup native
```

## Serve the model

```bash
./flash serve native
```

Check the logs for `Application startup complete`:

```bash
./flash logs
```

Or just wait for it to finish:

```bash
./flash wait
```

## Test it

```bash
./flash test
```

Once it is running, this should return a successful HTTP response:

```bash
curl http://localhost:18300/health
```

Then test generation (use `localhost` instead of `spark` if you're testing on the server itself):

```bash
curl http://spark:18300/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen3.8-flash-next",
    "messages": [
      {
        "role": "user",
        "content": "Write a Python function that implements binary search."
      }
    ],
    "max_tokens": 512
  }'
```

The repository exposes an OpenAI-compatible API at `http://localhost:18300/v1` with the model name `qwen3.8-flash-next`.

To check the context size:

```bash
./flash status
```

## Stopping, starting and changing profiles

```bash
./flash stop
./flash start
```

To change profiles, stop the server and serve a different one:

```bash
./flash stop
./flash serve native/default
```

Swap `default` for `speed`, `published` or `context-1m` to use one of the other profiles. `./flash profiles` lists them.

## Add it to OmniRoute

I add the endpoint `http://spark:18300/v1/` to OmniRoute, which runs on my [Oracle Cloud server](/posts/2026/09/free-oci-server-setup/). The `spark` hostname comes from my [NetBird network](/posts/2026/12/self-hosted-netbird-setup/).

## Updating

```bash
cd ~/qwen3.8-Flash-DGX
./flash stop
git pull --ff-only
./flash setup
./flash serve
./flash wait
./flash test
```
