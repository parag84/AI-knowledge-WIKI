---
title: 'Autocomplete for Actions: System One from the UI to the DB — Scott Roberts,
  Workday'
channel: AI Engineer
url: https://www.youtube.com/watch?v=5hhlNHRVxB4
video_id: 5hhlNHRVxB4
published: '2026-11-28'
duration: '12:27'
topics:
- ux-for-ai
- agents
- rag
- infra-cost
- evals
relevance: 5
status: active
superseded_by: []
---

# Autocomplete for Actions: System One from the UI to the DB — Scott Roberts, Workday

[![Autocomplete for Actions: System One from the UI to the DB — Scott Roberts, Workday](../assets/thumbs/5hhlNHRVxB4.webp)](https://www.youtube.com/watch?v=5hhlNHRVxB4)

**AI Engineer** · 2026-11-28 · 12:27 · relevance 5/5 · [Watch on YouTube](https://www.youtube.com/watch?v=5hhlNHRVxB4)

## Summary

Scott Roberts, principal engineer at Workday, presents how Workday is experimenting with Jev, a fast and cheap "System One" decision/classification model, to replace slow LLM calls for simple decisions in agentic HR and finance workflows. He demos intent-driven "autocomplete for actions" in Workday's search, where Jev picks the right action card as the user types, and a recruiter use case where Jev runs as a SQL function inside DuckDB to score and filter resumes without embeddings or a vector database. The takeaway is that a fast probabilistic decision model can sit both at the UI layer, predicting what the user wants to do, and at the data layer as a cheap semantic filter, wherever an LLM would be too slow or too expensive.

## Key insights

- Move autocomplete from predicting the user's question to predicting their action. As the user types, a fast classifier picks an intent "card" (time off, payslip, book meeting, find person), and the UI renders it on a type-ahead cadence, so the user never has to wait for a full LLM turn.
  - _Relies on:_ Workday Sana demo uses Jev for intent prediction while the user types; Cards demoed: time off, payslip, book a meeting, find a person _(as of 2026-11-28)_
- Split intent UI into two steps. A central model picks the card (the "front door"), and the domain team that owns each card decides which follow-up questions progressively fill it in to complete the task.
- Before merging any new action card, run an eval that checks it doesn't collide with existing cards, and always include a fallback to plain chat when no card fits. Workday's initial experiment with seven cards plus a chat fallback reached 96% routing accuracy.
  - _Relies on:_ 7 cards plus a just-chat fallback; 96% accuracy in initial experiments _(as of 2026-11-28)_
- Jev-style decision models are cheap and fast enough to call in a loop on every keystroke. Workday cites about $20 per million judgments and roughly 20 ms per query.
  - _Relies on:_ ~$20 per million judgments; ~20 milliseconds per judgment (fish example) _(as of 2026-11-28)_
- Replace the embed, vector DB, retrieve and rerank pipeline with a model call exposed as a SQL function. A DuckDB SELECT scores each resume's probability of matching natural-language criteria and orders by that score; it scanned 117 records in 2.3 s of wall time.
  - _Relies on:_ DuckDB function calling Jev; 117 records in 2.3 seconds wall time; Qwen reranker noted as structurally similar _(as of 2026-11-28)_
- Unlike traditional classifiers, the zero-shot decision model needed no golden dataset or retraining. Adding context to the query shifts the probability, for example "is a fish a pet" (about 50/50) versus "a fish on my plate" (clearly not). It also resisted lexical traps: ML resumes containing "pipeline" scored very low for plumbing.

## Tools, models & APIs mentioned

- **Jev** (model)
- **Workday Sana** (product)
- **DuckDB** (framework)
- **Qwen reranker** (model)

## How this applies to AX / design systems

This is a ready-made pattern for intent-driven design: a search/command bar that streams a predicted action card, such as a time-off form or payslip viewer, while the user types, with chat as the fallback. In a Lit component library, that suggests an action-card slot API with a progressive-fill contract that domain teams implement, plus clear states for predicted, confirmed and fallback-to-chat. For developer portals, the same approach could route queries in docs search straight to an "API key", "try endpoint" or "quickstart" card instead of a results list. Governance can mirror Workday's collision eval, where a new card can't merge until routing accuracy is checked against existing cards.

_Relevance 5/5: Intent-to-action cards rendered while the user types are a concrete intent-driven agentic UX pattern that Parag could prototype in AI component libraries and portals right away._

## Best moments

- [4:48](https://www.youtube.com/watch?v=5hhlNHRVxB4&t=288s): Framing shift: autocomplete should predict the action, not the question
- [5:18](https://www.youtube.com/watch?v=5hhlNHRVxB4&t=318s): Live demo of action cards appearing as the user types (time off, payslip, meeting, find person)
- [6:50](https://www.youtube.com/watch?v=5hhlNHRVxB4&t=410s): How it works under the hood: card selection plus domain-owned progressive fill, with cost per million judgments
- [7:52](https://www.youtube.com/watch?v=5hhlNHRVxB4&t=472s): Card collision eval and the 96% accuracy result
- [9:55](https://www.youtube.com/watch?v=5hhlNHRVxB4&t=595s): DuckDB SQL demo scoring resumes, including the adversarial 'plumbing' query
