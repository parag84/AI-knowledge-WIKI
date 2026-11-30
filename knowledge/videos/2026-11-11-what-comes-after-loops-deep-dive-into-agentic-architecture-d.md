---
title: 'What Comes After Loops?: Deep Dive Into Agentic Architecture | DevDay 2026'
channel: OpenAI
url: https://www.youtube.com/watch?v=nAubbmlhPfI
video_id: nAubbmlhPfI
published: '2026-11-11'
duration: '24:01'
topics:
- agents
- coding-agents
- agent-memory
- ux-for-ai
- infra-cost
- model-releases
relevance: 4
status: active
superseded_by: []
---

# What Comes After Loops?: Deep Dive Into Agentic Architecture | DevDay 2026

[![What Comes After Loops?: Deep Dive Into Agentic Architecture | DevDay 2026](../assets/thumbs/nAubbmlhPfI.webp)](https://www.youtube.com/watch?v=nAubbmlhPfI)

**OpenAI** · 2026-11-11 · 24:01 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=nAubbmlhPfI)

## Summary

An OpenAI DevDay 2026 talk tracing agent architecture from single tool-use loops in Codex to multi-agent and large-scale agent-team systems. The speakers explain how harness and model co-evolve (native compaction, the /goal outer loop, persistence trained into GPT 5.6, self-coordinating multi-agents in GPT-6) and share practical patterns like effort scaling, agent pairs, thread managers, department-lead lanes and compact work logs. The takeaway is to start with one agent that can check its own work, add agents only when the task decomposes, avoid the 'middle management tax', and expect best practices to expire quickly.

## Key insights

- Codex's harness is a Responses API-managed loop that passes tool definitions, executes tool calls in a sandbox and appends context. Compaction is called via the Responses API compact endpoint, and the model is trained to resume work from a compacted state.
  - _Relies on:_ Responses API; /compact endpoint in Responses API; Codex harness is open source _(as of 2026-11-11)_
- Codex's goal feature stores the objective outside the compactable context window and tracks its status. This lets the agent persist across turns and compaction events, and it can explicitly report a genuine blocker instead of stopping silently.
  - _Relies on:_ Codex goal feature introduced with GPT 5.5 _(as of 2026-11-11)_
- GPT 5.6 had persistence trained into the model, so it no longer needed external 'continue' loops such as Ralph loops. GPT-6 was trained to coordinate and spawn copies of itself, which in Codex is called Ultra.
  - _Relies on:_ GPT 5.6; GPT-6; Codex Ultra; Ralph loop popularized by Geoffrey Huntley _(as of 2026-11-11)_
- Start with a single agent that has a clear task and a way to check its work, and add subagents only when the work decomposes, such as one subagent per PR. Every added agent can sharply increase token use without making the work faster or better.
- Effort scaling uses a Coordinate skill. A mid-tier model (Sol Medium) does most of the work, escalates hard problems to Astra High and hands busy work to Luna High agents. This reduces model-choice anxiety, but it doesn't always lower cost.
  - _Relies on:_ Sol Medium; Astra High; Luna High; Coordinate skill _(as of 2026-11-11)_
- To survive repeated compaction and constant user steering, ask the agent to maintain a compact work log holding the overall goal, running work and how the latest steer relates to both. Adding rules for agent hierarchies causes stalls, which the speaker calls the 'middle management tax'.
- OpenAI's Navier-Stokes effort used agent teams that worked toward one goal, communicated across teams to avoid duplicated effort, and were re-steered when a promising result emerged. The run involved 10,000 agents, 2.7M messages and about 130B output tokens.
  - _Relies on:_ 10,000 agents; 2.7 million messages; ~130 billion output tokens; internal model plus Codex; 100+ longstanding math problems resolved _(as of 2026-11-11)_

## Tools, models & APIs mentioned

- **Codex** (product)
- **Responses API** (api)
- **GPT** 5.5 (model)
- **GPT** 5.6 (model)
- **GPT** 6 (model)
- **o3** (model)
- **ChatGPT** (product)
- **OpenClaw** (product)
- **Blender** (product)
- **Sol / Astra / Luna** (model)

## How this applies to AX / design systems

The goal-outside-context and 'I'm blocked' signals suggest AX components such as a persistent goal/status header and an explicit blocker or approval card in agent UIs. Codex's thread manager, where users open spawned chats and steer them, is a reference pattern for a multi-agent dashboard component with drill-down and steer controls. The compact work log could become a visible, editable 'agent brief' panel in an AI component library. Developer portal docs for the Responses API compact endpoint could illustrate when compaction happens, so users understand why an agent drifts.

_Relevance 4/5: It describes concrete delegation, steering, thread-management and persistence patterns that map onto AX design for supervising long-running and multi-agent work, though it is engineering-focused rather than UI-focused._

## Best moments

- [3:55](https://www.youtube.com/watch?v=nAubbmlhPfI&t=235s): Harness anatomy: instructions, tools, context, execution environment
- [8:35](https://www.youtube.com/watch?v=nAubbmlhPfI&t=515s): How the goal feature persists objectives outside context and reports blockers
- [12:56](https://www.youtube.com/watch?v=nAubbmlhPfI&t=776s): When to add subagents, and the token-cost warning
- [14:04](https://www.youtube.com/watch?v=nAubbmlhPfI&t=844s): Effort scaling with the Coordinate skill (Sol/Astra/Luna)
- [17:32](https://www.youtube.com/watch?v=nAubbmlhPfI&t=1052s): Middle management tax and the compact work log for steering
