---
title: Inference Engineering for Coding Agents — Philip Kiely, Baseten
channel: AI Engineer
url: https://www.youtube.com/watch?v=u-Gy1PQ4dYw
video_id: u-Gy1PQ4dYw
published: '2026-12-06'
duration: '24:32'
topics:
- infra-cost
- coding-agents
- agent-memory
- evals
- agents
relevance: 2
status: active
superseded_by: []
---

# Inference Engineering for Coding Agents — Philip Kiely, Baseten

[![Inference Engineering for Coding Agents — Philip Kiely, Baseten](../assets/thumbs/u-Gy1PQ4dYw.webp)](https://www.youtube.com/watch?v=u-Gy1PQ4dYw)

**AI Engineer** · 2026-12-06 · 24:32 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=u-Gy1PQ4dYw)

## Summary

A conference talk by Philip Kiely of Baseten on inference engineering for coding agents, covering model routing, prefix caching with subagent session affinity, context compaction economics, and agent-driven kernel optimization. He shows how Baseten trained a two-model router (Opus 5.5 vs GLM-5.3 Flash) using success and cost predictors plus internal activations, then explains when subagents should keep session IDs and why isolated kernel speedups rarely improve end-to-end model performance. The takeaway is to optimize the whole system, starting with the routing layer where savings can be 50% rather than 5%, before tuning individual inference components.

## Key insights

- Baseten's coding-agent router routes on the ratio of a predicted success advantage to a predicted per-task cost advantage, not on either alone. Cost is measured per task rather than per million tokens, because a model using 10x tokens at 10x cheaper prices costs the same per task.
  - _Relies on:_ Router chooses between Opus 5.5 and GLM-5.3 Flash; Embedding starting points: Qwen 3 Embedding or EmbeddingGemma; Score = probability of success minus cost penalty _(as of 2026-12-06)_
- To control label and selection noise when training a router on benchmark traces, each task was run multiple times and results averaged. This greatly improved signal-to-noise compared with single runs.
  - _Relies on:_ Each task run 4 times on Opus and 8 times on GLM; More than 90% of training data from software engineering benchmarks like SWE-bench _(as of 2026-12-06)_
- Intermediate activations from the cheaper open model, captured without generating a response, predicted the number of steps a task would need. This proved a strong difficulty signal for routing.
  - _Relies on:_ Only possible for open-weight GLM-5.3 Flash, not Opus 5.5 _(as of 2026-12-06)_
- The trained router added at most 429 ms of P95 latency. It cut cost by 72% with less than one point of quality loss on Baseten's benchmark.
  - _Relies on:_ 429 ms P95 router latency; 72% cheaper; <1 point reduction in output quality _(as of 2026-12-06)_
- Choosing a new session ID for a subagent should depend on how many turns it will run. Long-running subagents justify compaction and a fresh cache, while single-turn side prompts should keep the parent's session affinity header to reuse the cached prefix.
  - _Relies on:_ Session ID header in chat completions clients enables KV-aware routing _(as of 2026-12-06)_
- Let the model do its own context compaction rather than using deterministic or harness-driven summarization. Frontier models are trained on compaction in their RL environments.
- Agent-optimized kernels often don't speed up the model end to end. Durable gains come from workload profiling, correctness and end-to-end checks, kernel fusion, programmatic dependent launch (PDL) and host-loop minimization via graphs.
  - _Relies on:_ Integration targets: vLLM, SGLang, TensorRT-LLM; Demonstrated on image models Qwen Image and Flux.2 _(as of 2026-12-06)_

## Tools, models & APIs mentioned

- **Opus** 5.5 (model)
- **GLM Flash** 5.3 (model)
- **Claude Code** (product)
- **Codex** (product)
- **Qwen 3 Embedding** (model)
- **EmbeddingGemma** (model)
- **SWE-bench** (other)
- **DSpark** (other)
- **vLLM** (framework)
- **SGLang** (framework)
- **TensorRT-LLM** (framework)
- **Flux** 2 (model)
- **Qwen Image** (model)

## How this applies to AX / design systems

This barely touches UI directly, but it has two AX implications. In multi-turn agent UIs, a 'model picker' or auto-routing indicator should account for in-flight context, since easy follow-ups may stay on the expensive model to reuse cache. Long-running subagents warrant UI states for compaction and handoff, while short side tasks can stay inline. For a developer portal, the session-ID or affinity header and the guidance on when subagents should keep or rotate it are worth a doc page.

_Relevance 2/5: Mostly backend inference and routing economics for coding agents; only indirectly touches agentic UX through model selection, compaction and latency trade-offs._

## Best moments

- [5:24](https://www.youtube.com/watch?v=u-Gy1PQ4dYw&t=324s): Routing score as success probability minus per-task cost
- [7:30](https://www.youtube.com/watch?v=u-Gy1PQ4dYw&t=450s): Label vs selection noise and multi-run averaging
- [10:41](https://www.youtube.com/watch?v=u-Gy1PQ4dYw&t=641s): Using internal activations to predict task difficulty
- [12:22](https://www.youtube.com/watch?v=u-Gy1PQ4dYw&t=742s): Router latency (429ms P95) vs 72% cost saving
- [14:48](https://www.youtube.com/watch?v=u-Gy1PQ4dYw&t=888s): Subagent session affinity and when compaction pays off
