---
title: Your Automation Is Overthinking It — Chibi Vikram & Kevin Bernstein, UiPath
channel: AI Engineer
url: https://www.youtube.com/watch?v=L7hEflQAQeg
video_id: L7hEflQAQeg
published: '2026-12-02'
duration: '15:43'
topics:
- agents
- evals
- rag
- infra-cost
- ux-for-ai
relevance: 3
status: active
superseded_by: []
---

# Your Automation Is Overthinking It — Chibi Vikram & Kevin Bernstein, UiPath

[![Your Automation Is Overthinking It — Chibi Vikram & Kevin Bernstein, UiPath](../assets/thumbs/L7hEflQAQeg.webp)](https://www.youtube.com/watch?v=L7hEflQAQeg)

**AI Engineer** · 2026-12-02 · 15:43 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=L7hEflQAQeg)

## Summary

A UiPath conference talk by Chibi Vikram and Kevin Bernstein on mixing deterministic workflows, fast cheap 'System 1' decisions (via a model/API they call Jev) and deeper 'System 2' agent reasoning inside UiPath Maestro Flow. They demo a live account-fraud investigation, then show how an overnight eval-driven hill-climbing harness discovered a 'tournament' reranking strategy and an LLM-then-Jev email classification loop. The takeaway is to concentrate expensive LLM reasoning only at the decision points that need it and let eval-driven search find architectures that squeeze more out of cheap fast calls.

## Key insights

- UiPath frames 'agentic process orchestration' as deterministic control flow with explicit cognitive decision points where an LLM picks the branch, rather than handing the whole task to one tool-wielding agent.
  - _Relies on:_ UiPath Maestro Flow; UiPath serves more than 10,000 organizations _(as of 2026-12-02)_
- In the fraud demo, a fast model scored 60 recent transactions individually in fractions of a second, asked 'is there enough information?', and only when the answer was no spun up a slower System 2 agent that called a bank API before re-asking the fast model.
  - _Relies on:_ 60 transactions analysed; $48,000 flagged transaction; final grade 4.97 on a 1-5 scale _(as of 2026-12-02)_
- Customers replacing typical LLM calls with Jev in workflows report about 50x speed and 7.1x lower cost versus a traditional LLM, per the speakers.
  - _Relies on:_ ~50x faster; 7.1x cheaper _(as of 2026-12-02)_
- An eval-driven hill-climbing harness, given existing reranking eval sets, a target LLM score and three Jev APIs, ran 14 hours overnight and raised the score from 0.866 (naive call) to 0.889 by discovering new call strategies.
  - _Relies on:_ 14-hour hill-climbing session; naive score 0.866; best score 0.889; three Jev APIs _(as of 2026-12-02)_
- 'Tournament reranking' groups chunks into cohorts that compete pairwise via thousands of cheap fast calls, promoting winners round by round; it stayed under one second total and gave about 15x speed in their RAG pipeline.
  - _Relies on:_ thousands of Jev calls per rerank; under 1 second latency; ~15x speed _(as of 2026-12-02)_
- For email mining, an LLM proposes ~15 candidate categories, the fast model classifies millions of emails, the LLM refines under/overfilled buckets, and the loop repeats; afterward the LLM is removed entirely and only the cheap classifier routes new emails in near real time.
  - _Relies on:_ ~15 initial categories; millions of support emails; replaces fine-tuning that took hours to days _(as of 2026-12-02)_

## Tools, models & APIs mentioned

- **UiPath Maestro Flow** (product)
- **Jev** (model)
- **Astra** (other)

## How this applies to AX / design systems

The System 1/System 2 handoff suggests an AX pattern: the UI should visibly show when a fast check escalates to a deeper investigating agent, with separate logs a human reviewer can inspect before freezing an account. A component library could include an 'escalation step' and 'evidence sufficiency' indicator within a workflow-run timeline. The demo's 'point your coding agent at the portal' onboarding is a small cue for developer-portal design targeting agents as readers.

_Relevance 3/5: Useful background on hybrid deterministic/agentic orchestration and System 1 vs System 2 handoffs that shape how agent workflows and their supervision UI are designed, but it is not about UX, design systems or portals directly._

## Best moments

- [1:04](https://www.youtube.com/watch?v=L7hEflQAQeg&t=64s): Framing slide: traditional software vs just-in-time agents vs agentic process orchestration.
- [4:36](https://www.youtube.com/watch?v=L7hEflQAQeg&t=276s): Fraud demo: fast per-transaction scoring then escalation to System 2 agent.
- [13:01](https://www.youtube.com/watch?v=L7hEflQAQeg&t=781s): LLM-to-cheap-classifier distillation loop for email routing.
- [14:10](https://www.youtube.com/watch?v=L7hEflQAQeg&t=850s): Hill-climbing harness running 14 hours to discover reranking strategies.
