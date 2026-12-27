---
title: Can AI Agents Beat Wall Street at Predicting Earnings? - Ashwin Paranjape,
  Samaya AI
channel: AI Engineer
url: https://www.youtube.com/watch?v=SE6POOEjh4I
video_id: SE6POOEjh4I
published: '2026-11-09'
duration: '15:21'
topics:
- evals
- agents
- rag
- mcp-tools
- model-releases
relevance: 2
status: active
superseded_by: []
---

# Can AI Agents Beat Wall Street at Predicting Earnings? - Ashwin Paranjape, Samaya AI

[![Can AI Agents Beat Wall Street at Predicting Earnings? - Ashwin Paranjape, Samaya AI](../assets/thumbs/SE6POOEjh4I.webp)](https://www.youtube.com/watch?v=SE6POOEjh4I)

**AI Engineer** · 2026-11-09 · 15:21 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=SE6POOEjh4I)

## Summary

Ashwin Paranjape of Samaya AI presents an evaluation of frontier-model financial agents on earnings prediction, framed as a more tractable alternative to noisy stock prediction. He describes a point-in-time environment built on Samaya's production harness, with an auth-token-enforced gate that blocks future data, and reports results across 450+ earnings prints where the newest models (GPT-6 Astra, Opus 5.5, Fable 5.1) beat bias-corrected analyst consensus. The main takeaway is that live data access matters more than model choice or parametric knowledge, expert guidance increases research depth, and agents miss mainly when they find evidence but lack the conviction to act on it.

## Key insights

- Earnings prediction makes a better agent eval task than stock prediction. It has quantitative ground truth, an expert human baseline (consensus) and qualitative ground truth from the earnings call explaining each surprise, whereas stock moves are too noisy to tell whether the reasoning was right.
  - _Relies on:_ Metrics include revenue, gross margin, operating income, EPS and guidance; Consensus estimate is pooled from published sell-side analyst estimates _(as of 2026-11-09)_
- To prevent future-data leakage, the eval harness uses a programmatic point-in-time gate enforced through an authentication token, and all retrieval and structured-data tools are modified to respect it. Web search can't be gated cleanly, so it is approximated with additional timestamped news streams.
  - _Relies on:_ Predictions made e.g. 7 days / five sessions before earnings; Built on Samaya's production harness with company documents, prices, consensus and news _(as of 2026-11-09)_
- The latest frontier models now beat bias-corrected consensus on normalized prediction error. GPT-6 Astra is significantly better on revenue, and Astra, Opus 5.5 and Fable 5.1 are statistically tied on the surprise-correlation metric.
  - _Relies on:_ 450+ earnings prints from July onward; 7 frontier models tested; Consensus error 1.5x historical volatility; bias-corrected consensus 1.18x; Fable 5.1 knowledge cutoff June 2026 _(as of 2026-11-09)_
- Live data access is the single most important factor. Parametric-only predictions were poor even for data within the training window, and data that was 11 weeks stale cost 12-15 points, a gap similar to the difference between Sonnet and Fable 5.1.
  - _Relies on:_ Stale data = 11 weeks before earnings call; 12-15 point drop _(as of 2026-11-09)_
- Agents win when they gather obscure, timely evidence and adjust away from consensus. In the MACOM case, a UK wafer supplier's data was traced through to the P&L. They miss when they find the evidence but don't act on it, as in Ross Stores, where the agent left a peer's tariff refund out of its gross-margin prediction.
- Expert guidance in the harness led models to spend more tokens and minutes on research and improved Astra's error. When consensus was hidden, including redacting it from extracted documents, the best models reconstructed it with no significant loss, while older models depended on it.
  - _Relies on:_ GPT-6 Astra showed no significant difference with vs without consensus _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **GPT-6 Astra** (model)
- **Claude Opus** 5.5 (model)
- **Fable** 5.1 (model)
- **Claude Sonnet** (model)
- **Samaya AI financial agent harness** (product)
- **Frontier Finance benchmark** (other)

## How this applies to AX / design systems

Direct applicability is limited, but two patterns carry over to agentic UX. The 'evidence found but not acted on' failure suggests surfacing the evidence an agent considered and discarded in its output, for example a 'considered but excluded' citation section in the research or citation component. The point-in-time gate is also a useful reference for documenting data-freshness and access scope on a developer-portal page about agent tools.

_Relevance 2/5: This is a domain-specific finance agent evaluation, so it is mostly background on eval and harness design rather than something that changes AX or design-system work directly._

## Best moments

- [2:39](https://www.youtube.com/watch?v=SE6POOEjh4I&t=159s): Why stock prediction is a poor eval target and earnings prediction a better one
- [4:42](https://www.youtube.com/watch?v=SE6POOEjh4I&t=282s): Environment and point-in-time gate design, including the auth-token enforcement
- [6:46](https://www.youtube.com/watch?v=SE6POOEjh4I&t=406s): Headline results versus consensus across the frontier models
- [9:35](https://www.youtube.com/watch?v=SE6POOEjh4I&t=575s): Concrete win (MACOM) and miss (Ross Stores) case studies
- [11:33](https://www.youtube.com/watch?v=SE6POOEjh4I&t=693s): Live vs stale vs parametric data comparison
