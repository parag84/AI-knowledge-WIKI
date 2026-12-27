---
title: Your Self-Hosted LLM Needs to Say No - Harshul Jain & Parv Khatri, Audible
  & SAP
channel: AI Engineer
url: https://www.youtube.com/watch?v=ntVpbyDTYaQ
video_id: ntVpbyDTYaQ
published: '2026-11-09'
duration: '52:08'
topics:
- infra-cost
- agents
- coding-agents
- evals
relevance: 2
status: active
superseded_by: []
---

# Your Self-Hosted LLM Needs to Say No - Harshul Jain & Parv Khatri, Audible & SAP

[![Your Self-Hosted LLM Needs to Say No - Harshul Jain & Parv Khatri, Audible & SAP](../assets/thumbs/ntVpbyDTYaQ.webp)](https://www.youtube.com/watch?v=ntVpbyDTYaQ)

**AI Engineer** · 2026-11-09 · 52:08 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=ntVpbyDTYaQ)

## Summary

A talk by Harshul Jain (Audible) and Parv Khatri (SAP) on admission control for self-hosted LLM inference: deciding at the ingress, before a request consumes GPU KV-cache memory, whether to admit, defer or reject it. They argue that bursty coding-agent traffic (one task fanning out into ~40 calls in seconds) defeats gateway rate limits and fixed caps, then walk through signals, HTTP response semantics (200, 503 with Retry-After, 429, 529), a survey of research policies, and a benchmarking method built around 'goodput under admission'. The takeaway is to say no early with a cost-aware policy, handle each response code correctly on the agent side, and benchmark with agent-shaped traces past capacity using their open-source tool admit-perf.

## Key insights

- Admission control should sit at the ingress, in a proxy in front of the engine. That is the only placement that works with vLLM or SGLang as shipped, without maintaining a forked scheduler.
  - _Relies on:_ Three placement options: ingress, queue boundary inside the scheduler, during decode; Engines named: vLLM, SGLang, TensorRT _(as of 2026-11-09)_
- Use distinct responses for each outcome. 503 with Retry-After plus jitter means a short burst. 429 means this client or session is over its share, so the agent should cut its own concurrency. 529 means the whole pool is overloaded, so the agent should wait, switch provider or park the task rather than retry harder.
  - _Relies on:_ 529 is the overloaded code Anthropic uses; Without Retry-After, 40 calls can become 80 retries _(as of 2026-11-09)_
- Agent clients should start their timeout clock at the first streamed token rather than at send time, actually close the connection when giving up so KV cache is freed, and handle mid-stream failures. A 200 is a promise to start, not to finish.
- Admit whole agent sessions rather than single requests. Admitting half the calls of two 20-call tasks can use all capacity while completing neither, yet most published policies admit single requests.
  - _Relies on:_ Example: two agent tasks of 20 calls each, with room for about half _(as of 2026-11-09)_
- Score policies with 'goodput under admission': requests that met their SLO divided by all arriving requests, including rejected ones. Otherwise shedding 95% of traffic can look like 100% SLO attainment.
  - _Relies on:_ Recommended load sweep: 0.5x to 2x measured capacity; The talk lists seven disclosure items for admission results, including signal liveness and whether rejects count in the denominator _(as of 2026-11-09)_
- In their A10 test, a queue-depth policy allowing at most 2 waiting requests admitted 63% of requests and cut P95 TTFT from about 2.5s to about 1s. KV usage peaked at only 0.5%, so a KV-pressure policy would have admitted everything; the signal mattered more than the threshold.
  - _Relies on:_ Model: Qwen 2.5 0.5B on an A10 GPU; Engine capped at 4 concurrent sequences; Policies must declare their signal in admit-perf, which fails loudly at startup if the engine cannot report it _(as of 2026-11-09)_
- Research policies trade decision cost against thoroughness. A KV threshold policy runs in tens of microseconds, a dual gate under 100µs, QLM's optimizer takes about 5s per decision (too slow for 40 calls in 2s), and a deadline formal bound reportedly cut deadline misses from 99% to zero.
  - _Relies on:_ QLM reports 40–90% gains at about 5s per decision; Dual-gate paper reports about 4x SGLang throughput, tested offline; Threshold policy reports 10–25% improvement _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **vLLM** (framework)
- **SGLang** (framework)
- **TensorRT** (framework)
- **admit-perf** (framework)
- **agentship** (framework)
- **Qwen** 2.5 0.5B (model)
- **Claude Sonnet** 4.5 (model)
- **QLM** (other)

## How this applies to AX / design systems

This mostly doesn't apply to design systems or Lit work. The one concrete lift is for agent UI and developer portal docs: define distinct component states and copy for 'deferred, retrying in Ns', 'you're over your share' (429) and 'service overloaded' (529), plus a 'tell the user after N retries' pattern in long-running agent task views. A developer portal page explaining Retry-After, jitter and retry budgets for agent builders would also follow directly from part two.

_Relevance 2/5: This is mostly inference infrastructure, but the client-side error-handling semantics (defer, reject, retry budgets, telling the user) touch agent UX states that Parag might design._

## Best moments

- [22:36](https://www.youtube.com/watch?v=ntVpbyDTYaQ&t=1356s): Response semantics: 200 means a promise to start, timeout from first token, close connections when giving up
- [25:50](https://www.youtube.com/watch?v=ntVpbyDTYaQ&t=1550s): 429 vs 529, and how an agent should react to each, including telling the user
- [31:37](https://www.youtube.com/watch?v=ntVpbyDTYaQ&t=1897s): Per-session versus per-request admission for agent fan-out
- [40:32](https://www.youtube.com/watch?v=ntVpbyDTYaQ&t=2432s): Goodput under admission metric and the 95%-shedding trap
- [48:00](https://www.youtube.com/watch?v=ntVpbyDTYaQ&t=2880s): Real GPU results, and why the signal choice mattered more than the threshold
