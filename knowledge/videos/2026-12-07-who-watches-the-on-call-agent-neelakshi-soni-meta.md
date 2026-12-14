---
title: Who Watches the On-Call Agent? - Neelakshi Soni, Meta
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=ovEpyYxKJPg
video_id: ovEpyYxKJPg
published: '2026-12-07'
duration: '23:23'
topics:
- agents
- evals
- infra-cost
- agent-memory
- ux-for-ai
relevance: 3
status: active
superseded_by: []
---

# Who Watches the On-Call Agent? - Neelakshi Soni, Meta

[![Who Watches the On-Call Agent? - Neelakshi Soni, Meta](../assets/thumbs/ovEpyYxKJPg.webp)](https://www.youtube.com/watch?v=ovEpyYxKJPg)

**Agentic AI Foundation** · 2026-12-07 · 23:23 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=ovEpyYxKJPg)

## Summary

A conference talk from Meta's Neelakshi Soni on building an AI on-call agent that investigates alerts and, critically, on making that agent observable and evaluable. She walks through the agent's ingredients (memory from past incident docs, tool access, playbooks), a parallel sub-agent design, and an observability stack of metrics, logs, traces and evaluation, illustrated with a database-timeout incident example. The main takeaway is that completing an investigation is not the same as completing a correct one, so agents need trace IDs tying every model and tool call together plus correctness evals (LLM judge or human feedback) across every prompt, tool or model change.

## Key insights

- An on-call agent's output should connect a symptom, a recent change and a plausible failure mechanism with evidence, not just name a failing component, so the engineer can review rather than redo the investigation.
  - _Relies on:_ Example: payment API latency, DB connection pool full, timeout reduced from 5s to 1s causing retries _(as of 2026-12-07)_
- Agent observability needs four parts: metrics, logs, traces and evaluation, with evaluation being the new pillar that judges whether the answer was actually correct rather than plausible.
- Trace each run as a parent span with child spans for fetching metrics, checking deployments, model calls and posting results, recording prompt version, model, latency and tokens per step to locate slow or wrong steps.
  - _Relies on:_ OpenTelemetry suggested as SDK; Example: metrics call under 0.5s vs root-cause synthesis over 2s; Example run burning 400K tokens _(as of 2026-12-07)_
- Tie agent telemetry together with common identifiers (trace ID, incident ID, timestamp) so you can drill from an aggregate accuracy drop down to individual affected traces after a prompt, tool or model change.
  - _Relies on:_ Architecture: agent -> SDK -> ingestion layer (validate, batch) -> trace store -> dashboard _(as of 2026-12-07)_
- The speaker found weekly human feedback from the on-call engineer the most trustworthy correctness signal, with a generic LLM judge and test datasets as alternatives; no other accuracy signal was used.
  - _Relies on:_ Generic (not fine-tuned) LLM used as judge; Feedback collected at weekly on-call handoff _(as of 2026-12-07)_
- Agent memory is fed from past incident docs and weekly knowledge-sharing sessions, and specialized sub-agents (codebase, capacity, infrastructure) can run in parallel instead of sequentially.
  - _Relies on:_ Agent performs roughly 10-12 defined playbook steps per investigation; Investigation takes around 10-15 minutes _(as of 2026-12-07)_

## Tools, models & APIs mentioned

- **OpenTelemetry** (framework)

## How this applies to AX / design systems

The parent/child span model maps directly onto an agent run-timeline component (collapsible steps with latency, tokens and inputs/outputs) for an AI component library. The 'evidence + suggested next step' result format suggests an incident-summary card pattern with checklisted playbook steps and per-claim evidence links. The human feedback loop argues for a lightweight correct/incorrect rating control attached to agent conclusions, feeding evals.

_Relevance 3/5: Mostly backend/SRE-focused, but the evidence-first output, trace trees and human feedback loop are patterns Parag could translate into agent supervision and trust UI._

## Best moments

- [5:50](https://www.youtube.com/watch?v=ovEpyYxKJPg&t=350s): Why observability for agents: 400K tokens, wrong root cause, slow runs
- [7:20](https://www.youtube.com/watch?v=ovEpyYxKJPg&t=440s): Worked DB timeout example showing evidence-linked reasoning
- [9:25](https://www.youtube.com/watch?v=ovEpyYxKJPg&t=565s): Parent/child trace structure and per-step latency
- [12:30](https://www.youtube.com/watch?v=ovEpyYxKJPg&t=750s): End-to-end architecture: SDK, ingestion, trace store, dashboard
- [13:36](https://www.youtube.com/watch?v=ovEpyYxKJPg&t=816s): Five takeaways, including correctness vs completion
