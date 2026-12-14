---
title: 'What Your AI Doesn''t Know: The Latest Trends in Agent Searches — Jeffrey
  Pinner, Exa'
channel: AI Engineer
url: https://www.youtube.com/watch?v=4P4T9fvAsmA
video_id: 4P4T9fvAsmA
published: '2026-12-10'
duration: '11:52'
topics:
- rag
- agents
- evals
- mcp-tools
- infra-cost
- model-releases
- agent-memory
- startups-product
relevance: 3
status: active
superseded_by: []
---

# What Your AI Doesn't Know: The Latest Trends in Agent Searches — Jeffrey Pinner, Exa

[![What Your AI Doesn't Know: The Latest Trends in Agent Searches — Jeffrey Pinner, Exa](../assets/thumbs/4P4T9fvAsmA.webp)](https://www.youtube.com/watch?v=4P4T9fvAsmA)

**AI Engineer** · 2026-12-10 · 11:52 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=4P4T9fvAsmA)

## Summary

Exa CTO Jeffrey Pinner explains why agents need a dedicated search/knowledge layer rather than relying on parametric memory or keyword web search. Using Exa's ATLAS benchmark (find entities matching conditions, enrich them, score rows only if fully correct), he shows closed-book agents score about 9%, keyword search about 28%, and Exa's semantic retrieval plus partnered data and extracted excerpts about 56%. The takeaway is that agent performance can be improved substantially by extending the harness with semantic, token-dense, cited knowledge access rather than waiting for better reasoning models.

## Key insights

- Frontier models are typically 4 to 8 months out of date: 2-5 months from training cutoff to launch plus a few months until the next model. Tasks that touch changing libraries, APIs, prices or regulations therefore need live retrieval.
  - _Relies on:_ 2–5 months from training cutoff to launch; 4–8 months staleness overall _(as of 2026-12-10)_
- Training data covers a tiny slice of available knowledge. The largest models are trained on about 50T tokens, against about 510T tokens of indexed web and about 3,100T including the deep web.
  - _Relies on:_ ~50 trillion tokens largest model training sets; ~510 trillion tokens indexed web; ~3,100 trillion tokens total web incl. deep web _(as of 2026-12-10)_
- Agents query very differently from humans. Exa's mean agent query is about 12 words and 10% are 17+ words, carrying constraints such as dates, versions and places, while humans type about 3 words. Keyword ranking handles these constrained queries poorly, which is why Exa embeds both pages and queries in one vector space.
  - _Relies on:_ Human Google queries ~3 words (up from ~2 six years ago); Exa mean query ~12 words; ~10% of Exa queries ≥17 words _(as of 2026-12-10)_
- On Exa's ATLAS benchmark, which only counts fully correct rows, agents scored about 9% with parametric memory only, about 28% with keyword search, and about 56% with semantic retrieval plus partnered and knowledge-graph data. Exa says the semantic setup also cut cost by about 28%.
  - _Relies on:_ ATLAS benchmark by Exa; closed-book ~9%; keyword search ~28%; Exa semantic + extended knowledge ~56%; ~28% cost reduction _(as of 2026-12-10)_
- Return query-specific excerpts rather than whole pages. Processing raw pages costs roughly 16x more tokens than a targeted excerpt: the Nobel lithium-ion example needs about 500 characters versus thousands for the full Wikipedia page. Pinner estimates that 10 searches reading 5 pages each at about 16K of HTML per page comes to roughly 860K tokens.
  - _Relies on:_ ~16x token overhead for raw pages; ~500 char excerpt for citation/grounding; ~860,000 tokens for 10 searches x 5 pages x ~16K HTML _(as of 2026-12-10)_
- Agent search demand is growing fast. Exa went from about 12.5M requests a month two years ago to over 1.3B in October, roughly 100x. It indexes up to about 1M pages a second with about 3 minutes of crawl-to-index latency.
  - _Relies on:_ 12.5M requests/month two years ago; ~1.3B requests in October; up to ~1M pages/sec; ~3 min crawl-to-index latency; ChatGPT ~1/5 of Google search volume per OpenAI; agents ~half of web traffic _(as of 2026-12-10)_

## Tools, models & APIs mentioned

- **Exa** (api)
- **ATLAS benchmark** (other)
- **ChatGPT** (product)
- **Google Search** (product)

## How this applies to AX / design systems

Exa returns short excerpts of about 500 characters per answer. That argues for a citation/source component in an AI component library that shows the excerpt inline and links to the full page as secondary, instead of only showing link chips. The long, constraint-heavy agent queries could also be shown in a 'searched for…' tool-call disclosure, letting users check which conditions the agent applied. For developer portals, ATLAS's all-or-nothing row scoring is a good model for testing whether a docs search or MCP endpoint gives agents complete, current API answers.

_Relevance 3/5: Useful background on agent search and citation excerpts that feed AI components like citations and source UI, but it's a retrieval-infra talk with no direct UX or design-system guidance._

## Best moments

- [1:44](https://www.youtube.com/watch?v=4P4T9fvAsmA&t=104s): Why models are always 4–8 months stale
- [3:47](https://www.youtube.com/watch?v=4P4T9fvAsmA&t=227s): How the ATLAS benchmark is constructed and scored
- [5:21](https://www.youtube.com/watch?v=4P4T9fvAsmA&t=321s): Human vs agent query length stats and keyword search failure example
- [9:29](https://www.youtube.com/watch?v=4P4T9fvAsmA&t=569s): Extracting excerpts instead of pages; 16x token argument
- [10:31](https://www.youtube.com/watch?v=4P4T9fvAsmA&t=631s): Benchmark results: 9% → 28% → 56% and cost reduction
