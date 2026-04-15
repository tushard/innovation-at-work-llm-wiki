---
title: "NVIDIA AITune"
type: product
created: 2026-04-15
updated: 2026-04-15
sources: [nvidia-releases-aitune-the-toolkit-that-72e373b5.md]
tags: [nvidia, inference, pytorch, optimization, mlops]
---

# NVIDIA AITune

Open-source toolkit (v0.3.0, April 2026) that automatically benchmarks and selects the fastest inference backend for any PyTorch model. Part of NVIDIA's `ai-dynamo` organization.

---

## Supported Backends

TensorRT · Torch-TensorRT · TorchAO · Torch Inductor

## Two Modes

- **AOT** — full control, saves portable `.ait` checkpoint
- **JIT** — single import or env var, zero code changes, no caching

## Positioning

- Targets general PyTorch models (vision, NLP, diffusion) — not LLMs
- For LLMs: use TensorRT-LLM, vLLM, or SGLang instead
- Complements NVIDIA Dynamo (multi-node distributed serving)

## Install

```
pip install --extra-index-url https://pypi.nvidia.com aitune
```

---

## Related Pages

- [[nvidia-aitune-inference-backend]] — source
- [[glossary]] — TensorRT, PyTorch
