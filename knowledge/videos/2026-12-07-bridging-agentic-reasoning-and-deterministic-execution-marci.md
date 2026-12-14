---
title: Bridging Agentic Reasoning and Deterministic Execution - Marcio Klepacz, ComparaCAR
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=UZsgAXhuc6Y
video_id: UZsgAXhuc6Y
published: '2026-12-07'
duration: '25:12'
topics:
- agents
- mcp-tools
- coding-agents
- ux-for-ai
- infra-cost
- ai-security
relevance: 4
status: active
superseded_by: []
---

# Bridging Agentic Reasoning and Deterministic Execution - Marcio Klepacz, ComparaCAR

[![Bridging Agentic Reasoning and Deterministic Execution - Marcio Klepacz, ComparaCAR](../assets/thumbs/UZsgAXhuc6Y.webp)](https://www.youtube.com/watch?v=UZsgAXhuc6Y)

**Agentic AI Foundation** · 2026-12-07 · 25:12 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=UZsgAXhuc6Y)

## Summary

A conference talk from ComparaCAR's Marcio Klepacz arguing that agents should author deterministic DAG workflows rather than repeatedly reasoning through the same fixed sequence of tool calls. He demos Claude Code, loaded with a DAG-authoring skill, a validation CLI and an MCP connection to the Gust orchestrator, writing a car-offer scraping DAG with a human approval gate, then parallelizing it with map-over and scheduling it daily. The takeaway: use agents to explore, plan and debug, use DAGs for the repeatable part, and bridge the two with skills, CLIs and MCP so you spend tokens once and gain auditability, retries and run IDs.

## Key insights

- Don't let an agent re-reason known procedures like deployment every time. Have it write a script or DAG once, then execute that deterministically, which saves tokens and avoids random failures.
  - _Relies on:_ Speaker cites Vercel saying 60% of its deployments are made through agents _(as of 2026-12-07)_
- Bridge agents and orchestrators with three layers. A skill holds the DAG-authoring instructions, a CLI validates that the DAG compiles and has no cycles, and MCP handles triggering runs, reading statuses and logs, and restarting failed runs.
  - _Relies on:_ Demo uses Claude Code with a DAG-writing skill and MCP connection to the Gust orchestrator _(as of 2026-12-07)_
- The agent can insert a human approval gate into the generated DAG. The run waits for sign-off and records who approved it ("approved by Marcio"), and the gate is removed once the workflow is trusted and scheduled.
- DAG orchestrators give per-run IDs, task isolation (a failed lint or pytest stops downstream build), retry policies, timeouts and a graph view. These are the auditability properties that ad-hoc agent execution lacks.
- Store secrets as orchestrator runtime secrets instead of passing them through the agent, so keys like an OpenRouter key aren't leaked into agent context.
  - _Relies on:_ Demo shows an OpenRouter key stored as a runtime secret in Gust _(as of 2026-12-07)_
- LLMs can still live inside deterministic DAGs as decision tasks, for example a model replacing a human approval with a yes/no check. You can also expose predefined actions such as fetch and extract via MCP, so the agent composes actions instead of rewriting code.

## Tools, models & APIs mentioned

- **Claude Code** (product)
- **Gust** (product)
- **Apache Airflow** (framework)
- **Dagster** (framework)
- **Model Context Protocol** (protocol)
- **Agent Skills** (other)
- **Vercel** (product)
- **OpenRouter** (api)

## How this applies to AX / design systems

This is a concrete AX pattern worth reusing: the agent produces an inspectable plan artifact (a graph), the person approves it at a gate, and execution then becomes deterministic with run history. That maps directly to approval and plan-review components in an AI component library, for example a Lit web component showing a DAG preview, an approval-gate card with an approver stamp, and a run timeline keyed by run ID. For developer portals, a doc page on "agent-authored workflows" could pair a skill file, a validation CLI and MCP endpoints for trigger, status and logs as the reference integration. A small experiment is worth trying: prototype the "promote this agent action to a reusable workflow" affordance that the talk's closing question implies.

_Relevance 4/5: The pattern of an agent authoring an inspectable artifact with approval gates, run IDs and graph views is a strong AX model for delegation and supervision, though the talk itself is engineering-focused._

## Best moments

- [2:32](https://www.youtube.com/watch?v=UZsgAXhuc6Y&t=152s): Argument for when agentic reasoning helps versus when steps are already known
- [7:47](https://www.youtube.com/watch?v=UZsgAXhuc6Y&t=467s): Architecture: skills author, CLI validates, MCP triggers and inspects
- [12:01](https://www.youtube.com/watch?v=UZsgAXhuc6Y&t=721s): Demo: Claude writes the DAG and inserts a human approval gate
- [14:34](https://www.youtube.com/watch?v=UZsgAXhuc6Y&t=874s): Map-over parallelization, then removing the gate and scheduling daily
- [17:43](https://www.youtube.com/watch?v=UZsgAXhuc6Y&t=1063s): Runtime secrets, LLM decision tasks inside DAGs, conditional execution
