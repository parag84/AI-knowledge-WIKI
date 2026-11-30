---
title: Stop Paying LLM Prices for Yes-or-No Answers — Chinmay Goyal, Glean
channel: AI Engineer
url: https://www.youtube.com/watch?v=K5_ST-kMrvY
video_id: K5_ST-kMrvY
published: '2026-11-27'
duration: '16:05'
topics:
- agents
- evals
- infra-cost
- ux-for-ai
- ai-security
- startups-product
relevance: 3
status: active
superseded_by: []
---

# Stop Paying LLM Prices for Yes-or-No Answers — Chinmay Goyal, Glean

[![Stop Paying LLM Prices for Yes-or-No Answers — Chinmay Goyal, Glean](../assets/thumbs/K5_ST-kMrvY.webp)](https://www.youtube.com/watch?v=K5_ST-kMrvY)

**AI Engineer** · 2026-11-27 · 16:05 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=K5_ST-kMrvY)

## Summary

A talk by Chinmay Goyal, a software engineer on Glean Assistant, on moving bounded AI decisions (classification, routing, ranking, citation checks, security screening) from general-purpose LLMs to Jev, a decision model from TypeSafe. He walks through Glean's eval and rollout process, then reports results for each use case: about 8x lower routing latency, follow-up suggestions delivered on time in 99.2% of cases with zero invalid outputs, consistent citation judging, and security-classifier recall rising from 31.5% to 90.2%. The takeaway is a simple rule: if the output can be listed in advance, use a decision model rather than generation, and fine-tune only when labels are stable and volume is high.

## Key insights

- For expert routing, replacing a general-purpose LLM router with the Jev decision model gave higher precision at about 8x lower latency. Glean judged this worth the added infrastructure complexity, despite its preference for simple systems.
  - _Relies on:_ Jev decision model; ~8x latency reduction in expert routing; tested with N experts _(as of 2026-11-27)_
- Follow-up suggestion ranking has a 1.5–2 second budget. Jev met that budget in 99.2% of cases versus about 90% for a general LLM, and produced zero invalid outputs, while the LLM failed guardrails in about 10% of cases (for example, answering in the wrong language).
  - _Relies on:_ time limit 1.5–2s; 99.2% on-time with Jev vs ~90% with general LLM; 0 invalid outputs with Jev; ~90% valid with general LLM _(as of 2026-11-27)_
- Because a decision model returns a probability for each option rather than just a label, Glean runs self-learning systems that tune thresholds for each customer deployment based on that customer's usage.
  - _Relies on:_ per-option probabilities; per-customer auto-tuned thresholds; Glean is single-tenant _(as of 2026-11-27)_
- In LLM-as-judge citation checks (does the cited document support the claim?), Jev was nearly deterministic: only 1 run differed across about 28–30 cases. This removes the need for repeated runs and makes eval iteration about 5–6x faster.
  - _Relies on:_ ~28-30 test cases, 1 inconsistent run; claimed 5-6x developer speedup; compared against Luna _(as of 2026-11-27)_
- Swapping a self-hosted security classifier (on T4 GPUs, deployed per tenant) for Jev in the recall-heavy first phase of input/output screening raised recall from 31.5% to 90.2%. It also cut resource and engineering costs by more than 50%.
  - _Relies on:_ recall 31.5% -> 90.2%; >50% savings; T4 GPUs; 2-3 engineers previously maintaining classifiers _(as of 2026-11-27)_
- Decision rule: if the output cannot be listed in advance, use a generative LLM. If it can, use a decision model. Fine-tune only when labels are stable and volume is high, because taxonomy changes otherwise force retraining, whereas Jev adapts through prompt changes.
  - _Relies on:_ Jev ~90% of fine-tuned Llama quality; Jev nearly doubles base Llama quality on query classification _(as of 2026-11-27)_
- Glean's rollout process for any AI change: a golden eval set for every intelligent surface, a soak of about two weeks with roughly 1,500 internal employees and active feedback, then A/B testing with customers.
  - _Relies on:_ ~1500 Glean employees; multi-week internal soak; golden eval sets _(as of 2026-11-27)_

## Tools, models & APIs mentioned

- **Jev** (model)
- **Llama** (model)
- **Glean Assistant** (product)
- **Luna** (model)
- **NVIDIA T4** (other)

## How this applies to AX / design systems

For AI component libraries, the follow-up suggestion chips and citation components should assume a fast, strict-schema decision step behind them. A component spec can define the latency budget (for example, under 2 seconds) and fallback states for when suggestions miss that budget. Per-option probabilities could drive confidence-aware UI, such as showing or hiding suggestions or flagging weakly supported citations, with thresholds exposed as design tokens or config. For AX, the 'can the output be listed in advance?' rule is a useful framing when designing approval and routing UI that uses enumerable choices instead of free text.

_Relevance 3/5: The talk is mostly about backend infrastructure, but its latency and validity results for follow-up suggestions and its citation-grounding checks bear directly on chat and citation UX patterns Parag designs._

## Best moments

- [0:32](https://www.youtube.com/watch?v=K5_ST-kMrvY&t=32s): Framing: most AI product steps are bounded decisions, not generation
- [6:42](https://www.youtube.com/watch?v=K5_ST-kMrvY&t=402s): Follow-up suggestion ranker under its 1.5–2s latency budget
- [8:53](https://www.youtube.com/watch?v=K5_ST-kMrvY&t=533s): Using per-option probabilities to self-tune thresholds for each customer
- [10:26](https://www.youtube.com/watch?v=K5_ST-kMrvY&t=626s): Consistency of the citation-support judge in evals
- [14:35](https://www.youtube.com/watch?v=K5_ST-kMrvY&t=875s): Decision rule for when to use a decision model
