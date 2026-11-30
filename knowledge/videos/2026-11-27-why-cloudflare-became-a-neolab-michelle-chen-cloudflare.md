---
title: Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare
channel: AI Engineer
url: https://www.youtube.com/watch?v=cYcYfM9Mvwo
video_id: cYcYfM9Mvwo
published: '2026-11-27'
duration: '20:06'
topics:
- agents
- infra-cost
- model-releases
- mcp-tools
- startups-product
- ux-for-ai
relevance: 3
status: active
superseded_by: []
---

# Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare

[![Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare](../assets/thumbs/cYcYfM9Mvwo.webp)](https://www.youtube.com/watch?v=cYcYfM9Mvwo)

**AI Engineer** · 2026-11-27 · 20:06 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=cYcYfM9Mvwo)

## Summary

Michelle Chen, group PM for Workers AI at Cloudflare, tells how Cloudflare went from CDN to edge compute, storage, GPU inference and finally training its own 'System 1' decision and extraction models. The core argument is that small single-forward-pass models (Clef for decisions, Cleric for structured extraction) should take routine work off large autoregressive LLMs, illustrated with a CI-failure triage demo comparing an LLM-only agent to a System 1 + LLM pipeline. The takeaway is that pairing fast System 1 models with an LLM gave the same answer about 2x faster, 72% cheaper and with 94% fewer tokens, and that teams should react quickly when the paradigm shifts.

## Key insights

- Cloudflare's original Workers AI bet was that models would shrink and network latency would dominate. Models instead grew from about 7B to around 3T parameters, so Cloudflare pivoted to serverless hosting of large open models.
  - _Relies on:_ Workers AI launched 2023 with GPUs on Cloudflare's distributed network; Kimi hosted from March 2026, followed by GLM and DeepSeek; 7B parameters described as frontier scale in 2023 vs ~3T parameter models later _(as of 2026-11-27)_
- System 1 models do a single forward pass to produce a decision or output instead of generating tokens autoregressively, so they are much faster and cheaper. They are meant to work alongside LLMs rather than replace them.
  - _Relies on:_ System 1 paradigm introduced when TypeSafe launched Jev in September 2026; Jev is closed source _(as of 2026-11-27)_
- Cloudflare built Clef, a decision model, in response to Jev: it started experimenting 3 days after Jev launched and trained the model over 48 hours in a weekend. It then shipped four models in three weeks, including Cleric.
  - _Relies on:_ Jev launched September 15, 2026; Cloudflare's first experiment September 18, 2026; Clef trained in 48 hours; Four models shipped in three weeks _(as of 2026-11-27)_
- Clef lets agents make routine decisions programmatically without minutes of LLM reasoning or waiting on a human in the loop. That shifts which decisions need human approval in agents that run around the clock.
  - _Relies on:_ Clef is a Cloudflare System 1 decision model; a 'Clef Flash' variant exists for speed _(as of 2026-11-27)_
- Cleric is an extraction model that turns unstructured input into typed JSON an agent can act on. It can extract, compute, estimate and forecast values from text or images such as emails, tweets, Slack messages, logs and support tickets.
  - _Relies on:_ Cleric accepts text and image input; Cleric released as early preview with a fuller launch upcoming _(as of 2026-11-27)_
- In the CI triage demo, a hybrid pipeline used Clef Flash to prune 40 tools down to 10 and Cleric to extract the PR number and the exact error from the logs, with one final LLM call. Compared with five LLM round-trips on GLM 5.3, it ran in 9.2s vs 17.2s and was 72% cheaper with about 94% fewer tokens, reaching the same answer.
  - _Relies on:_ GLM 5.3 baseline with 40 tools, five back-and-forth calls; 9.2s vs 17.2s (pre-recorded run); 72% cheaper, ~94% fewer tokens; Live run: about 40,000 vs 1,800 LLM tokens; Agent hosted on a Durable Object _(as of 2026-11-27)_

## Tools, models & APIs mentioned

- **Workers AI** (product)
- **Cloudflare Workers** (product)
- **Durable Objects** (product)
- **AI Gateway** (product)
- **AI Search** (product)
- **R2** (product)
- **D1** (product)
- **Workers KV** (product)
- **Clef** (model)
- **Clef Flash** (model)
- **Cleric** early preview (model)
- **Jev** (model)
- **GLM** 5.3 (model)
- **Kimi** (model)
- **DeepSeek** (model)

## How this applies to AX / design systems

Hybrid System 1 + LLM pipelines mean an agent's run timeline has two kinds of step: instant deterministic decisions or extractions, and slower LLM generation. A tool-call or trace component should show these differently, much like the waterfall chart in the demo, so users can see why something was fast or slow. Because Clef shifts approval logic away from humans, approval UI patterns need a way to show which decisions a model made automatically and what threshold it used. Cleric's typed-JSON extraction could also drive intent-driven forms, where a user's free-text request pre-fills structured fields that the user then confirms.

_Relevance 3/5: Useful background on a hybrid System 1/LLM agent architecture that changes agent speed and autonomy, but it's an infra/model talk with little direct design-system or UI guidance._

## Best moments

- [4:53](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=293s): The original small-model hypothesis and why it turned out wrong
- [8:14](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=494s): Definition of System 1 models versus autoregressive LLMs
- [11:51](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=711s): Cleric's extraction to typed JSON and how it chains with Clef and an LLM
- [14:29](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=869s): CI triage demo setup: pruning 40 tools and extracting from the logs
- [16:33](https://www.youtube.com/watch?v=cYcYfM9Mvwo&t=993s): Waterfall chart results: 2x faster, 72% cheaper, 94% fewer tokens
