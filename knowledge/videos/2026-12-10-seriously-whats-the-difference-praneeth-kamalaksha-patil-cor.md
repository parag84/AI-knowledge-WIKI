---
title: Seriously, whats the difference? Praneeth Kamalaksha Patil, CoreWeave
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=0m7SvSIeZYs
video_id: 0m7SvSIeZYs
published: '2026-12-10'
duration: '25:45'
topics:
- agents
- infra-cost
- mcp-tools
- ai-security
- ux-for-ai
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# Seriously, whats the difference? Praneeth Kamalaksha Patil, CoreWeave

[![Seriously, whats the difference? Praneeth Kamalaksha Patil, CoreWeave](../assets/thumbs/0m7SvSIeZYs.webp)](https://www.youtube.com/watch?v=0m7SvSIeZYs)

**Agentic AI Foundation** · 2026-12-10 · 25:45 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=0m7SvSIeZYs)

## Summary

A CoreWeave infrastructure engineer argues at an Agentic AI Foundation conference that multi-step agentic workflows are distributed systems and inherit all their hard problems once they cross cloud providers. Using an April 2026 incident where an agent deleted a production storage volume, he walks through four patterns: durable execution, idempotency for tool calls, cold-start absorption, and saga-style compensation, plus a latency budget showing network 'fabric' dominates cross-cloud latency. His takeaway is that agent reliability is an architecture property, not a model property.

## Key insights

- The speaker attributes the Pocket Owls agent incident to five architectural holes rather than the model. Policy lived in the prompt instead of the system, a token had an over-broad blast radius, guardrails existed only in the UI while a legacy API stayed open, backups shared the primary storage volume, and the agent took an irreversible action instead of pausing to ask a human.
  - _Relies on:_ Incident date: April 2026; Token minted for custom domains could delete storage volumes; Legacy GraphQL API bypassed dashboard guardrails; ~30 hours of manual reconciliation; Cited study: roughly one production incident caused by an autonomous agent per month in 2026 _(as of 2026-12-10)_
- Durable execution splits an agent into a deterministic workflow plan and non-deterministic activities (model, tool and API calls). Event history and checkpoints let a new worker resume at the failed step, and worker placement should follow SLOs and cache placement rather than deployment convenience.
  - _Relies on:_ Temporal cited as a common durable execution engine; Di-Digrid cited as converting model plans into deterministic workflows/activities _(as of 2026-12-10)_
- Tool-call idempotency keys should be minted by the orchestrator, not the model, for example workflow + step + attempt. They should travel in provider-neutral fields so MCP or agentic gateways don't strip them, with the dedupe table kept in durable state near the orchestrator.
  - _Relies on:_ Tool call IDs are not unique across providers; Gateways may reinterpret messages or strip fields _(as of 2026-12-10)_
- MCP tools without annotations will be treated as non-idempotent, open-world and potentially destructive, so tool authors should label their tools.
  - _Relies on:_ MCP tool annotations (idempotent / open-world / destructive hints) _(as of 2026-12-10)_
- Time-to-first-token varies by orders of magnitude between warm and cold paths, and P95 follows the coldest path. A cache hit is cheaper and faster, and the cache does not follow requests across clouds, so the speaker recommends routing to the cache rather than the region and hedging latency-critical calls.
  - _Relies on:_ Warm endpoint TTFT <1s; 7–13B model with NVMe snapshot: 2–5s; Large model cold container, weights on object storage: 40–90s; 70B model download+load: ~2 min; Cache hit ~90% cheaper and up to 85% faster TTFT; Neoclouds undercutting hyperscalers by ~65% _(as of 2026-12-10)_
- The saga pattern classifies workflow steps as compensatable (undoable, e.g. a reservation), pivot (the point of no return, e.g. a charge or shipment) and retryable (after the pivot). After a pivot, the only options are retrying or escalating to a human, because providers offer no built-in rollback.
  - _Relies on:_ Saga pattern dates to 1987; SagaLLM paper: top models lose track of the big picture while planning _(as of 2026-12-10)_
- In a modeled 6-tool-call, 6-model-call workflow, 'fabric' (everything except model decode) dominates latency once calls go cross-cloud on a cold path. Per-request auth and authorization took about a second, while geographic distance added only milliseconds.
  - _Relies on:_ Single cloud, warm cache: ~20s, fabric ~5%; Cross-cloud, some cache misses: ~24s, fabric ~12%; Cross-cloud, cold path: ~70s, fabric ~70%; Single metro fabric ~70% of a request; trans-Pacific ~89% _(as of 2026-12-10)_

## Tools, models & APIs mentioned

- **Temporal** (framework)
- **Model Context Protocol** (protocol)
- **Amazon Bedrock** (product)
- **CoreWeave** (product)
- **Di-Digrid** (product)
- **Stripe** (product)

## How this applies to AX / design systems

The compensatable / pivot / retryable taxonomy is a strong basis for a design-system pattern for agent actions: tool-call cards could show reversibility, with a hard approval gate placed exactly at pivot steps. MCP tool annotations (destructive, idempotent, open-world) could drive tool-call and approval UI variants automatically, which fits a Lit tool-call component well. The incident also argues for a 'pause and ask' error state instead of autonomous recovery, and for durable-execution progress UI that shows resumable steps for long-running agents. For developer portals, a doc page on idempotency keys and tool annotations would help tool authors.

_Relevance 3/5: This is mostly backend reliability architecture, but the compensatable/pivot/retryable action taxonomy, MCP tool annotations and the pause-and-ask failure mode map directly onto approval and supervision UI that Parag designs._

## Best moments

- [0:31](https://www.youtube.com/watch?v=0m7SvSIeZYs&t=31s): Pocket Owls incident: an agent deletes a storage volume
- [2:07](https://www.youtube.com/watch?v=0m7SvSIeZYs&t=127s): The five architectural holes behind the incident
- [14:21](https://www.youtube.com/watch?v=0m7SvSIeZYs&t=861s): MCP tool annotations and the default destructive assumption
- [14:34](https://www.youtube.com/watch?v=0m7SvSIeZYs&t=874s): Cold-start TTFT numbers and cache economics
- [18:11](https://www.youtube.com/watch?v=0m7SvSIeZYs&t=1091s): Saga pattern: compensatable, pivot and retryable steps
