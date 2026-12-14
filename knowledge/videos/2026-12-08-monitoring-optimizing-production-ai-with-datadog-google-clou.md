---
title: Monitoring & Optimizing Production AI with Datadog & Google Cloud Vertex AI
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=vY26GE8UY0o
video_id: vY26GE8UY0o
published: '2026-12-08'
duration: '6:05'
topics:
- evals
- infra-cost
- agents
- ai-security
- agent-memory
- mcp-tools
- model-releases
relevance: 3
status: active
superseded_by: []
---

# Monitoring & Optimizing Production AI with Datadog & Google Cloud Vertex AI

[![Monitoring & Optimizing Production AI with Datadog & Google Cloud Vertex AI](../assets/thumbs/vY26GE8UY0o.webp)](https://www.youtube.com/watch?v=vY26GE8UY0o)

**Google Cloud Tech** · 2026-12-08 · 6:05 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=vY26GE8UY0o)

## Summary

A short Datadog partner demo on Google Cloud Tech showing how Datadog Agent Observability monitors a multi-agent customer bot (SwagBot) built with Google ADK and Gemini. It walks through an incident where Bits AI's autonomous investigation traced errors to a synthesizer prompt that exceeded the context window, then shows trace views, LLM-as-judge and security evaluations, and cost dashboards. The main takeaway is that per-step agent traces, continuous evals and experiments on production-derived datasets let teams fix incidents fast and choose models on data, here finding Gemini 2.5 Flash-Lite about 10x cheaper than Pro at high quality.

## Key insights

- An autonomous investigation agent can produce a hypothesis tree when an alert fires. In this demo it pinpointed a new synthesizer-agent prompt that exceeded the allowed context window, so the incident was fixed and redeployed within minutes.
  - _Relies on:_ Datadog Bits AI investigation; SwagBot multi-agent app on Gemini; root cause: synthesizer prompt too large for context window _(as of 2026-12-08)_
- Native Google ADK instrumentation traces each agent step automatically: planner, then orchestrator, then parallel specialist agents, then tool calls to Datastore. Every span shows the tool output, the Gemini call, token count, cost and latency.
  - _Relies on:_ Datadog integrates natively with Google ADK; specialist agents call Google Cloud Datastore tools _(as of 2026-12-08)_
- LLM-as-judge evaluations run on every production interaction to detect failure to answer, hallucinations and sentiment. Teams can use predefined Datadog templates or define custom evaluators.
  - _Relies on:_ Datadog LLM-as-judge templates plus custom evaluators; run on every production interaction _(as of 2026-12-08)_
- Security evaluations run in parallel with quality checks to flag prompt injection, toxic input and PII leakage on every request.
  - _Relies on:_ Datadog security evaluations: prompt injection, toxic input, PII leakage _(as of 2026-12-08)_
- Model swaps should be validated with experiments on datasets built from real production traffic, using a quality/cost/latency trade-off chart. Switching specialist agents to Gemini 2.5 Pro was slower and costlier, while Gemini 2.5 Flash-Lite was high quality, fast and about 10x cheaper.
  - _Relies on:_ Gemini 2.5 Flash-Lite vs Gemini 2.5 Pro; Flash-Lite ~10x cheaper; Datadog Experiments trade-off graphs _(as of 2026-12-08)_

## Tools, models & APIs mentioned

- **Datadog Agent Observability** (product)
- **Datadog Bits AI** (product)
- **Datadog Experiments** (product)
- **Google Agent Development Kit (ADK)** (framework)
- **Gemini Flash-Lite** 2.5 (model)
- **Gemini Pro** 2.5 (model)
- **Google Cloud Datastore** (product)
- **Gemini Enterprise agent platform** (product)

## How this applies to AX / design systems

The trace waterfall (planner, orchestrator, parallel specialists, tool calls with tokens, cost and latency) is a strong reference for an agent-run timeline or tool-call inspector component in an AI component library. Bits AI's hypothesis tree is a pattern for showing agent reasoning that people can supervise and trust in AX work. Per-interaction eval badges (quality, injection, sentiment) could inspire trust and status chips on agent responses. For developer portals, the quality/cost/latency trade-off chart suggests a model-comparison doc or playground page.

_Relevance 3/5: This is observability tooling Parag works next to, and its trace, eval and hypothesis-tree UIs are useful reference patterns for agent supervision and transparency, but it is a vendor demo for ops teams, not design guidance._

## Best moments

- [1:02](https://www.youtube.com/watch?v=vY26GE8UY0o&t=62s): Bits AI hypothesis tree points to the context-window root cause
- [2:08](https://www.youtube.com/watch?v=vY26GE8UY0o&t=128s): Overview dashboard: volume, errors, latency, cost by model and provider
- [3:13](https://www.youtube.com/watch?v=vY26GE8UY0o&t=193s): Full multi-agent trace via ADK, down to individual tool calls
- [4:16](https://www.youtube.com/watch?v=vY26GE8UY0o&t=256s): Pro vs Flash-Lite comparison using experiments and trade-off graphs
