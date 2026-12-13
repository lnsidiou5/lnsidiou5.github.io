---
title: 'Running ComfyUI on a DGX Spark'
date: 2026-10-23
permalink: /posts/2026/10/dgx-spark-comfyui/
excerpt: 'Install and manage ComfyUI on a DGX Spark with the spark-comfyui script.'
tags:
  - dgx-spark
  - comfyui
  - image-generation
  - tutorial
---

**Contents**

* TOC
{:toc}

This is part of my DGX Spark series. [The model switcher post](/posts/2026/11/dgx-spark-model-switcher/) shows how all the pieces fit together.

I use [bjarkebolding/spark-comfyui](https://github.com/bjarkebolding/spark-comfyui) to run ComfyUI on the Spark.

## Install

```bash
cd ~
git clone https://github.com/bjarkebolding/spark-comfyui.git
cd spark-comfyui
./spark-comfyui.sh install
```

Verify the install:

```bash
./spark-comfyui.sh doctor
```

## Run it

Start it:

```bash
./spark-comfyui.sh service
```

Check the run status:

```bash
./spark-comfyui.sh status --watch
```

Stop it:

```bash
./spark-comfyui.sh stop
```

Then open `http://spark:8188` in a browser.

## Sharing memory with an LLM

In my [model switcher](/posts/2026/11/dgx-spark-model-switcher/), ComfyUI starts with 16 GB reserved and bound to the Spark's NetBird IP, and it runs next to Ollama and [Qwen4-35B](/posts/2026/12/dgx-spark-qwen4-35b/).
