---
title: Judgement Is the Last Job — Ishaan Dey, Google DeepMind
channel: AI Engineer
url: https://www.youtube.com/watch?v=JNcLmpm7Gds
video_id: JNcLmpm7Gds
published: '2026-12-05'
duration: '13:58'
topics:
- ux-for-ai
- agents
- coding-agents
- startups-product
- mcp-tools
relevance: 4
status: active
superseded_by: []
---

# Judgement Is the Last Job — Ishaan Dey, Google DeepMind

[![Judgement Is the Last Job — Ishaan Dey, Google DeepMind](../assets/thumbs/JNcLmpm7Gds.webp)](https://www.youtube.com/watch?v=JNcLmpm7Gds)

**AI Engineer** · 2026-12-05 · 13:58 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=JNcLmpm7Gds)

## Summary

A short AI Engineer conference talk by Ishaan Dey of Google DeepMind on product lessons from designing and shipping Google Antigravity, an agent-based tool for developers and knowledge workers. He argues for three principles: scale with model intelligence, rebuild foundations when stronger models make old assumptions obsolete (e.g. turn-based queued prompts), and create a platform for ambition through extensibility, illustrated by agent swarms starting as a plugin. The main takeaway is that when building is nearly free, human judgment about what 'better' means, shown in a simplified agent manager interface, is the remaining differentiator.

## Key insights

- Turn-based queuing of instructions made sense for weaker models; with smarter long-running agents, a better pattern is to hand the agent user intent immediately and let it decide whether to orchestrate workers or defer the task.
  - _Relies on:_ Google Antigravity previously used a structured turn-based format with queued instructions _(as of 2026-12-05)_
- Antigravity redesigned its agent manager to show only the latest thing the agent is doing, summarized semantically, instead of a wall of text and tool calls, so users carry less cognitive load and can multitask across agents.
  - _Relies on:_ The agent manager at Antigravity's launch roughly a year earlier showed detailed per-step output _(as of 2026-12-05)_
- The naive 'make it better' move for an agent UI is adding detail to every step and knobs for everything. Dey argues teams should define what 'better' means at each iteration rather than accept the agent's first output.
- Agent swarms in Antigravity began as a user-built plugin through the extensibility system before being folded into the core product, so extensibility doubles as product discovery.
  - _Relies on:_ Agent swarms are available to try in Google Antigravity; Antigravity has a plugin/extensibility system; Google's science team builds science plugins _(as of 2026-12-05)_
- Antigravity's product feedback loop relies on shipping internally to over 100,000 Google employees, close to frontier model research.
  - _Relies on:_ Antigravity ships internally to over 100,000 people at Google _(as of 2026-12-05)_
- Earlier multi-agent 'teamwork' systems were prescriptive because models needed the structure. As models improved, constraints were relaxed, so orchestration scaffolding should be revisited with each model generation.

## Tools, models & APIs mentioned

- **Google Antigravity** (product)

## How this applies to AX / design systems

The agent manager redesign is a direct pattern for AI component libraries: a 'current activity' status component that summarizes semantically and hides raw tool-call logs behind progressive disclosure. Intent-first input, rather than a queue of instructions, suggests composer components that accept a goal and display the agent's chosen plan. Treating plugins as a discovery channel argues for designing extension points and governance in a developer portal, plus a regular audit of design-system patterns that encode outdated model limitations.

_Relevance 4/5: It offers concrete AX lessons on agent manager interface simplification, intent-first delegation over queued turns, and extensibility, all directly relevant to Parag's agentic UX work, but it is light on specifics._

## Best moments

- [5:01](https://www.youtube.com/watch?v=JNcLmpm7Gds&t=301s): Moving from turn-based queued instructions to giving the agent intent immediately
- [8:07](https://www.youtube.com/watch?v=JNcLmpm7Gds&t=487s): Extensibility examples: personal dashboards, team tools, science plugins
- [8:43](https://www.youtube.com/watch?v=JNcLmpm7Gds&t=523s): Agent swarms started as a plugin
- [10:08](https://www.youtube.com/watch?v=JNcLmpm7Gds&t=608s): Agent manager interface rethink: simplifying and showing semantic status instead of a wall of tool calls
