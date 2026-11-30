---
title: How to run and scale JAX on NVIDIA GPUs (Step-by-Step)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=1bpRQlLVDjU
video_id: 1bpRQlLVDjU
published: '2026-11-24'
duration: '45:26'
topics:
- infra-cost
- coding-agents
- ux-for-ai
relevance: 1
status: active
superseded_by: []
---

# How to run and scale JAX on NVIDIA GPUs (Step-by-Step)

[![How to run and scale JAX on NVIDIA GPUs (Step-by-Step)](../assets/thumbs/1bpRQlLVDjU.webp)](https://www.youtube.com/watch?v=1bpRQlLVDjU)

**Google Cloud Tech** · 2026-11-24 · 45:26 · relevance 1/5 · [Watch on YouTube](https://www.youtube.com/watch?v=1bpRQlLVDjU)

## Summary

A Google Cloud Live session where Ivan Nardini (Google Cloud) and Katja Sirazitdinova (NVIDIA) walk through running JAX on NVIDIA GPUs, from NGC containers and JAX Toolbox to multi-GPU data-parallel training. They demo GPU verification with nvidia-smi and jax.devices(), the one-line NumPy-to-jax.numpy swap, stacking jit/grad/vmap, a learning-path notebook sharding batches across a Mesh, and answer FAQs on profiling and serving. The main takeaway is that pinned prebuilt containers plus a disciplined profiling workflow (block_until_ready, XProf, Nsight) are the fastest route to performant JAX on GPUs.

## Key insights

- NVIDIA publishes an official JAX container on NGC, updated at least monthly, with CUDA, cuDNN, NCCL and Transformer Engine versions pinned against each other. There are two variants: plain JAX for scientific users and a MaxText container for LLM training and fine-tuning.
  - _Relies on:_ NGC JAX containers published since 2023; Update cadence at least monthly; Includes CUDA, cuDNN, NCCL, Transformer Engine; Two variants: JAX and MaxText _(as of 2026-11-24)_
- JAX dispatches work asynchronously, so a timer placed right after a call can stop before the GPU has finished. Call block_until_ready() before stopping the timer to get an accurate measurement.
  - _Relies on:_ block_until_ready() _(as of 2026-11-24)_
- In a profiler trace, many tiny kernel blocks indicate that XLA is not fusing operations, and large gaps between kernels indicate an idle GPU or CPU-GPU transfers. Low memory use usually means the batch size is too small.
  - _Relies on:_ Recommended visualization: XProf with TensorBoard, or Perfetto; CUDA-level analysis: NVIDIA Nsight Systems / Nsight Compute _(as of 2026-11-24)_
- Profiling is becoming more important because so much code is now written by agents. The speakers note a growing practice of handing captured traces to an agent for diagnosis, but caution that humans must still judge the result.
- Serving options for trained JAX models include staying in Python with jit or AOT compile, which moves compile cost to server startup. For portability you can use jax.export to StableHLO, or jax2tf to serve on TF Serving or managed platforms; JAX weights can also be converted for vLLM.
  - _Relies on:_ jax.export / StableHLO; jax2tf for TF Serving; AOT compile; vLLM _(as of 2026-11-24)_

## Tools, models & APIs mentioned

- **JAX** (framework)
- **XLA** (other)
- **NVIDIA NGC JAX container** (product)
- **JAX Toolbox** (product)
- **MaxText** (framework)
- **Tunix** (framework)
- **Optax** (framework)
- **Flax** (framework)
- **NCCL** (sdk)
- **cuDNN** (sdk)
- **Transformer Engine** (sdk)
- **XProf** (product)
- **NVIDIA Nsight Systems** (product)
- **Perfetto** (product)
- **TensorBoard** (product)
- **vLLM** (framework)
- **StableHLO** (other)

## How this applies to AX / design systems

This barely applies to Parag's work. The only tangential angle is "agentic profiling", where a user hands a trace to an agent and must decide whether to trust its diagnosis. That could inspire an AX pattern pairing an agent's explanation with highlighted evidence on a timeline or Gantt view.

_Relevance 1/5: This is ML infrastructure and GPU performance content with almost no bearing on agentic UX, design systems, Web Components or developer portal design._

## Best moments

- [30:13](https://www.youtube.com/watch?v=1bpRQlLVDjU&t=1813s): Multi-GPU Mesh sharding walkthrough in the notebook
- [33:10](https://www.youtube.com/watch?v=1bpRQlLVDjU&t=1990s): How to read a bad profiling trace: tiny kernels and gaps
- [36:20](https://www.youtube.com/watch?v=1bpRQlLVDjU&t=2180s): Recommended profiling flow and block_until_ready
- [39:01](https://www.youtube.com/watch?v=1bpRQlLVDjU&t=2341s): Agentic profiling and the question of trusting agents
- [40:05](https://www.youtube.com/watch?v=1bpRQlLVDjU&t=2405s): Options for serving trained JAX models
