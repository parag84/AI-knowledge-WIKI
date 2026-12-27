---
title: Your KV Cache Can Spot Attacks on Your AI Agents - Ari Azarafrooz, Intrinsec
  AI
channel: AI Engineer
url: https://www.youtube.com/watch?v=1NWnSwCB4NM
video_id: 1NWnSwCB4NM
published: '2026-11-09'
duration: '7:12'
topics:
- ai-security
- infra-cost
- agents
- evals
relevance: 2
status: active
superseded_by: []
---

# Your KV Cache Can Spot Attacks on Your AI Agents - Ari Azarafrooz, Intrinsec AI

[![Your KV Cache Can Spot Attacks on Your AI Agents - Ari Azarafrooz, Intrinsec AI](../assets/thumbs/1NWnSwCB4NM.webp)](https://www.youtube.com/watch?v=1NWnSwCB4NM)

**AI Engineer** · 2026-11-09 · 7:12 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=1NWnSwCB4NM)

## Summary

A short AI Engineer talk by Ari Azarafrooz of Intrinsec AI proposing the KV cache produced by inference engines as a security signal for AI agents. He argues for learning a baseline of normal KV pages, flagging anomalous pages and optionally classifying them, and shows a voice-agent demo detecting a hidden spoken instruction and a text-agent benchmark where most top alerts were meaningful. The takeaway is that KV-first anomaly detection complements edge guardrails and judge models, but production faces model churn and very large KV data to move in real time.

## Key insights

- Guarding agents only at the edge, with judge models on inputs and outputs or a classifier per failure type, leaves blind spots. Whatever slips past those guardrails still becomes computation recorded in the KV cache, so that cache can serve as a complementary signal.
  - _Relies on:_ Failure classes listed: prompt injection, jailbreaks, broken tool calls, sensitive tool calls, sensitive data exposure, hidden backdoors, drift _(as of 2026-11-09)_
- The recipe has three steps. First, learn a baseline of typical KV pages from your inference traffic. Second, flag pages that are rare against that baseline. Third, classify and explain those anomalies. Because the data stays in place, this also works when you cannot read prompts and responses for privacy reasons.
- There are two integration points. One is in-engine detection (vLLM, SGLang) for real-time alerts that can feed into later tool-call policies. The other is offline threat discovery that reads stored KV pages from a cache layer such as LMCache. KV-aware routers like llm-d and NVIDIA Dynamo make inference effectively stateful.
  - _Relies on:_ vLLM; SGLang; LMCache; llm-d; NVIDIA Dynamo _(as of 2026-11-09)_
- In a voice-agent case study, simple anomaly detection over 16-token KV pages caught a clip containing a hidden spoken instruction and pinpointed which page was anomalous. A model trained on KV-page features also surfaced PII-type tags such as home address and travel destination, even though it was not trained on audio.
  - _Relies on:_ Model stated as 'Gemini 404B' (likely mis-transcribed); Baseline of 72 ordinary clips spoken in four voices; 16-token pages _(as of 2026-11-09)_
- On a text agent served live with vLLM and LMCache and evaluated on an agent benchmark from Hugging Face covering eight agent failure types, about 7–8 of the top 10 anomaly alerts were meaningful.
  - _Relies on:_ Model stated as 'client 314 billion' (unclear, likely a ~314B model); Benchmark stated as 'AT bench' on Hugging Face; 8 agent failure types, including injected tool descriptions and misinformation; 7–8 of top 10 alerts meaningful _(as of 2026-11-09)_
- Two production challenges remain. First, each model, fine-tune or router-selected specialist writes KV in its own coordinates, so you need either a baseline per model or a shared representation space. Second, KV is large, roughly 40 MB for a 256-token chunk, so moving it for real-time analysis is slow even with compression and streaming such as CacheGen.
  - _Relies on:_ ~40 MB of KV for a 256-token chunk on a ~340B model (as stated); CacheGen _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **vLLM** (framework)
- **SGLang** (framework)
- **LMCache** (framework)
- **llm-d** (framework)
- **NVIDIA Dynamo** (framework)
- **CacheGen** (other)
- **Gemini** (model)
- **Hugging Face** (product)

## How this applies to AX / design systems

This barely applies to design-system or portal work directly. One indirect hook: KV-anomaly alerts that are 'page-localized' and tagged (for example 'location data' or 'hidden instruction') could feed a security-flag state on tool-call approval components, showing why an agent action was held for review. That could be worth a note in AX trust and approval UI patterns.

_Relevance 2/5: This is infrastructure-level agent security for teams running their own inference stacks, so it bears only indirectly on Parag's UX, design-system and portal work._

## Best moments

- [0:31](https://www.youtube.com/watch?v=1NWnSwCB4NM&t=31s): Why edge guardrails (judge models, per-case classifiers) leave blind spots
- [2:04](https://www.youtube.com/watch?v=1NWnSwCB4NM&t=124s): The three-step baseline / anomaly / classify recipe
- [3:46](https://www.youtube.com/watch?v=1NWnSwCB4NM&t=226s): Voice-agent demo detecting a hidden spoken instruction
- [5:11](https://www.youtube.com/watch?v=1NWnSwCB4NM&t=311s): Text-agent results on the benchmark: 7–8 of top 10 alerts meaningful
- [6:13](https://www.youtube.com/watch?v=1NWnSwCB4NM&t=373s): Production challenges: model churn and KV size
