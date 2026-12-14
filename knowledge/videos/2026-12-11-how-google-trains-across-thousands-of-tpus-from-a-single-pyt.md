---
title: How Google trains across thousands of TPUs from a single Python process
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=8moLZjbSxOI
video_id: 8moLZjbSxOI
published: '2026-12-11'
duration: '7:15'
topics:
- infra-cost
relevance: 1
status: active
superseded_by: []
---

# How Google trains across thousands of TPUs from a single Python process

[![How Google trains across thousands of TPUs from a single Python process](../assets/thumbs/8moLZjbSxOI.webp)](https://www.youtube.com/watch?v=8moLZjbSxOI)

**Google Cloud Tech** · 2026-12-11 · 7:15 · relevance 1/5 · [Watch on YouTube](https://www.youtube.com/watch?v=8moLZjbSxOI)

## Summary

A Google Cloud Tech conversation between Ivan Nardini and Cloud Pathways engineer Sujeeth explaining why SPMD-style distributed training breaks down at thousands of chips. They walk through three pain points (multi-host debugging, idle compute over slow inter-slice networks and pipeline/RL workloads, and full restarts on hardware failure) and show how Cloud Pathways, now GA, drives JAX on Cloud TPUs from a single Python controller using virtual devices. The takeaway is that a single-controller runtime lets you debug like local code, overlap multi-program workloads like RL, and keep training through host failures, sitting below orchestrators like Ray.

## Key insights

- Cloud Pathways runs a JAX program once on a CPU controller and dispatches compiled XLA programs to virtual devices, which a resource manager maps onto physical TPU chips. This lets you set a breakpoint and inspect a thousands-of-chip run from one shell.
  - _Relies on:_ Cloud Pathways is Generally Available on Google Cloud; Supports JAX on Cloud TPUs; C++ workers on each host run compiled XLA programs _(as of 2026-12-11)_
- Intra-slice TPU interconnect is roughly 200x faster than the inter-slice data center network, so SPMD collectives across slices leave chips waiting.
  - _Relies on:_ ~1200 GB/s within a slice; ~6 GB/s between slices over the data center network _(as of 2026-12-11)_
- Naive pipeline parallelism wastes compute in 'pipeline bubbles'. In their 3-stage example, 12 of 36 timeslots sit idle. A single controller makes overlapping MPMD workloads like RL sampler/reward/trainer practical without hand-written send/receive code.
  - _Relies on:_ Example: 12 of 36 timeslots idle _(as of 2026-12-11)_
- Dispatch from the single controller is asynchronous and returns futures. Because XLA knows input shapes upfront, Pathways pre-arranges buffer transfers. Co-located Python offloads data-heavy work like checkpointing to workers.
  - _Relies on:_ Asynchronous dispatch returns futures; Co-located Python runs custom code on workers _(as of 2026-12-11)_
- Google saw hardware failures multiple times an hour while training Gemini 2.5. Pathways keeps the controller and healthy slices alive, remaps virtual devices on planned preemptions, and on crashes raises a catchable error so code can re-mesh onto surviving slices and restore from in-memory snapshots.
  - _Relies on:_ Gemini 2.5 training saw failures multiple times per hour _(as of 2026-12-11)_
- Ray and Pathways operate at different layers. Ray orchestrates clusters and schedules TPUs as resources, while Pathways sits at chip execution, so the two can be combined.

## Tools, models & APIs mentioned

- **Cloud Pathways** (product)
- **JAX** (framework)
- **Cloud TPU** (product)
- **XLA** (other)
- **PyTorch DDP/FSDP** (framework)
- **Ray** (framework)
- **Gemini** 2.5 (model)

## How this applies to AX / design systems

This barely applies to Parag's work. The only loose analogy is the single-controller 'one place to look' observability idea, which echoes supervision dashboards for multi-agent systems.

_Relevance 1/5: This is low-level ML training infrastructure for TPUs, with no bearing on agentic UX, design systems or developer portals._

## Best moments

- [1:37](https://www.youtube.com/watch?v=8moLZjbSxOI&t=97s): Why debugging SPMD across hosts is painful
- [2:08](https://www.youtube.com/watch?v=8moLZjbSxOI&t=128s): How Pathways' virtual devices and single controller work
- [2:43](https://www.youtube.com/watch?v=8moLZjbSxOI&t=163s): Network bandwidth gap and pipeline bubbles
- [3:43](https://www.youtube.com/watch?v=8moLZjbSxOI&t=223s): RL as an MPMD workload with three programs
- [5:03](https://www.youtube.com/watch?v=8moLZjbSxOI&t=303s): Failure rates in Gemini 2.5 training and elastic recovery
