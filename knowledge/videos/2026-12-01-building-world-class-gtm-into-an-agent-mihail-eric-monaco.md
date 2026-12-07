---
title: Building World-Class GTM into an Agent — Mihail Eric, Monaco
channel: AI Engineer
url: https://www.youtube.com/watch?v=TI9MiZJnFSg
video_id: TI9MiZJnFSg
published: '2026-12-01'
duration: '29:14'
topics:
- agents
- agent-memory
- evals
- mcp-tools
- startups-product
- ai-security
- ux-for-ai
relevance: 3
status: active
superseded_by: []
---

# Building World-Class GTM into an Agent — Mihail Eric, Monaco

[![Building World-Class GTM into an Agent — Mihail Eric, Monaco](../assets/thumbs/TI9MiZJnFSg.webp)](https://www.youtube.com/watch?v=TI9MiZJnFSg)

**AI Engineer** · 2026-12-01 · 29:14 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=TI9MiZJnFSg)

## Summary

Mihail Eric, head of AI at Monaco, presents how the company encodes world-class go-to-market expertise into a vertical AI agent harness for sales. He walks through a layered architecture of domain data, sandboxed agent workspaces with a custom MCP, user and org memory updated via 'reflections', opinionated plus customer-built workflows, and expert-grounded evals, illustrated by re-engagement and lookalike agents. The takeaway is that vertical AI defensibility comes from capturing domain judgment, which requires shared tooling, dogfooding and embedding domain experts directly in the product org.

## Key insights

- Monaco structures a vertical AI harness as layered primitives: world model/data access, an agent workspace (execution environment), memory/persistence, domain workflows, with evaluations as a through-line across all layers.
- Agent workspaces use short-lived file systems attached to micro VMs, with agent outputs persisted to long-term stores, and a custom MCP exposes the proprietary data model plus dynamically added third-party connectors.
  - _Relies on:_ Monaco data: ~30 million company records and ~500 million people records; custom MCP integrates bespoke third-party ticketing/documentation tools _(as of 2026-12-01)_
- 'Reflections' is a two-step memory process: platform events (e.g., a meeting converted, a deal closed) trigger agents that read context and write candidate reflections, which are periodically ranked and promoted into shared user- or org-level memory.
  - _Relies on:_ memory seeded from email transcripts, user preferences, onboarding calls and ICP definitions _(as of 2026-12-01)_
- Offer two workflow modes: opinionated built-in agents optimized to the harness, plus a bring-your-own-workflow agent builder so customers encode niche expertise (e.g., call-transcript scoring delivered as coaching via Slack).
  - _Relies on:_ Monaco has a team of about 100 people _(as of 2026-12-01)_
- In vertical AI, 'agent correctness is always contextual': eval criteria for 100+ agent tasks are defined by internal subject matter experts, and traces are treated as gold and opened to non-technical staff.
  - _Relies on:_ over 100 agent tasks across the sales life cycle; tracing via Braintrust and Judgment Labs _(as of 2026-12-01)_
- Domain-encoded agents produced measurable gains: the re-engagement agent reaches 30%+ reply rates on cold-gone warm leads (~10x a typical cold start), and the lookalike agent gets ~5.8% reply rate versus 2–3% for best-case cold outbound.
  - _Relies on:_ re-engagement: 30%+ reply rate; lookalike: ~5.8% vs 2-3% cold outbound; customers anecdotally closed $15M deals _(as of 2026-12-01)_
- To bridge experts and engineers, Monaco shares the same MCP, Slack bot and skills between agents and humans, dogfoods its own product, and embeds its best salesperson as head of agent deployment, with salespeople getting equal vote on what to build.

## Tools, models & APIs mentioned

- **Model Context Protocol (custom MCP)** (protocol)
- **Braintrust** (product)
- **Judgment Labs** (product)
- **Slack** (product)
- **Claude Code** (product)
- **ChatGPT** (product)
- **Monaco** (product)

## How this applies to AX / design systems

The reflections pattern suggests an AX component for surfacing candidate memories to users ('Monaco learned X about your org — keep?') before promotion, which would make agent memory transparent and governable. The dual-mode workflow idea (opinionated agents plus an agent builder) maps to how a developer portal could present prebuilt agent templates alongside a custom builder. Sharing traces with non-technical experts hints at a trace-viewer component in an AI component library aimed at domain reviewers rather than engineers.

_Relevance 3/5: Useful background on vertical agent architecture, memory and expert-informed evals, but it is a sales-domain talk with little direct UX, design-system or developer-portal content._

## Best moments

- [6:56](https://www.youtube.com/watch?v=TI9MiZJnFSg&t=416s): Generic vertical AI harness architecture diagram
- [10:31](https://www.youtube.com/watch?v=TI9MiZJnFSg&t=631s): Agent sandbox with micro VMs and custom MCP
- [12:06](https://www.youtube.com/watch?v=TI9MiZJnFSg&t=726s): Memory system and reflections explained
- [15:38](https://www.youtube.com/watch?v=TI9MiZJnFSg&t=938s): Expert-grounded evals and 'correctness is contextual'
- [25:27](https://www.youtube.com/watch?v=TI9MiZJnFSg&t=1527s): Q&A detail on how reflections are triggered, ranked and promoted
