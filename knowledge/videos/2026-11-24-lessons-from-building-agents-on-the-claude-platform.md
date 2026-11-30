---
title: Lessons from building agents on the Claude Platform
channel: Claude
url: https://www.youtube.com/watch?v=8Aoq6mJeAXI
video_id: 8Aoq6mJeAXI
published: '2026-11-24'
duration: '16:29'
topics:
- agents
- agent-memory
- infra-cost
- mcp-tools
- ux-for-ai
- evals
- ai-security
- startups-product
relevance: 4
status: active
superseded_by: []
---

# Lessons from building agents on the Claude Platform

[![Lessons from building agents on the Claude Platform](../assets/thumbs/8Aoq6mJeAXI.webp)](https://www.youtube.com/watch?v=8Aoq6mJeAXI)

**Claude** · 2026-11-24 · 16:29 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=8Aoq6mJeAXI)

## Summary

A conversation between Anthropic's Claude Managed Agents PM Jess Yan, engineer Michael Cohen and Claude Platform's Lance Martin on why and how they built Claude Managed Agents after building similar infrastructure internally three times. They cover primitives that fall out of model capability (sandbox, skills, MCP with credential isolation), cost via multi-model delegation, Flows (dynamic workflows where Claude writes the multi-agent harness at runtime), the brains/hands decoupling of harness from ephemeral sandboxes, and dreaming as offline memory consolidation. The main takeaway is that agent harnesses should be composable, checkpointed primitives the model can reshape itself, and that agent memory needs both a runtime encoding step and a separate consolidation step with versioning and audit trails.

## Key insights

- Agent memory written greedily in the hot path becomes incoherent; Managed Agents pairs runtime encoding to a file store with an offline 'dreaming' process that reads prior session logs alongside the memory store to deconflict and correct entries.
  - _Relies on:_ Dreaming is a research preview; Dream API supports consolidation; Memory written via Managed Agents file store _(as of 2026-11-24)_
- In Claude Plays Pokémon experiments, an incorrect memory about a location got locked in and caused Claude to repeatedly fall into a trap; with dreaming enabled the memory was consistently fixed and gameplay progressed past that point. Dreaming ran on a cron schedule after a set number of rounds.
  - _Relies on:_ Experiment: long-horizon Pokémon gameplay on Claude Managed Agents; Dreaming triggered on schedule via cron _(as of 2026-11-24)_
- Memory versioning and a proper audit trail were built in from launch, which made dreaming easy to add as a 'triggered evolution' of memory; designers of memory UIs should expose versions and diffs rather than a flat store.
- Flows lets Claude write code at runtime that stitches a multi-agent harness with branching, loops and parallel map-reduce, and can choose models for subagents; combined with outcomes, the harness itself becomes something Claude tunes in a loop until an objective is met.
  - _Relies on:_ Flows / dynamic workflows are in beta; Outcomes primitive: run in a loop until an outcome is satisfied; Future plan: users define and submit their own workflows _(as of 2026-11-24)_
- The first architecture put the harness inside the sandbox container, which was slow and unreliable for hours-long sessions; the 'brains and hands' split runs the harness separately and treats sandboxes as cattle restored cheaply from checkpoints.
  - _Relies on:_ Containers are ephemeral and not meant for long-lived sessions; Sandboxes restored from checkpoints after crash or idle _(as of 2026-11-24)_
- Cost control pattern: develop with the top model, then at scale use the most capable model as coordinator delegating to cheaper baseline models, with budgeting and prompt caching as built-in platform primitives.
  - _Relies on:_ Prompt caching built into Managed Agents; Budgeting described as direction for built-in primitives _(as of 2026-11-24)_
- A legal startup gave Managed Agents to all employees and non-developers built personal 'chief of staff' agents within hours; the speakers argue poor enterprise AI adoption often stems from deploying the wrong interfaces.

## Tools, models & APIs mentioned

- **Claude Managed Agents** beta (product)
- **Flows (dynamic workflows)** beta (product)
- **Dream API** research preview (api)
- **Messages API** (api)
- **Claude Code** (product)
- **Claude Agent SDK** (sdk)
- **Model Context Protocol** (protocol)
- **Skills** (other)

## How this applies to AX / design systems

The memory versioning/audit trail plus dreaming suggests a 'memory inspector' component: a versioned memory list with diffs showing what consolidation changed and why, linked to source session logs, so users can trust and correct what an agent remembers. Flows implies a workflow visualization component that renders a runtime-generated agent graph (branches, loops, parallel fan-out, per-node model choice) for supervision and cost transparency. For developer portals, the primitives framing (sandbox, skills, MCP, outcomes, memory, dreaming) is a good structure for concept docs and a 'pick your primitives' onboarding page. The non-developer adoption story argues for intent-first agent creation templates rather than code-first setup.

_Relevance 4/5: Memory versioning/audit trails, runtime-generated multi-agent workflows and non-developer agent adoption map directly onto AX supervision and trust UI patterns worth prototyping, though the content is platform-architecture focused rather than design-focused._

## Best moments

- [2:02](https://www.youtube.com/watch?v=8Aoq6mJeAXI&t=122s): How primitives (sandbox, skills, secure MCP credentials) fall out of model capabilities
- [5:14](https://www.youtube.com/watch?v=8Aoq6mJeAXI&t=314s): Flows: Claude writing the multi-agent harness at runtime with branching and parallelism
- [8:22](https://www.youtube.com/watch?v=8Aoq6mJeAXI&t=502s): Brains/hands split and why harness-in-container failed
- [11:31](https://www.youtube.com/watch?v=8Aoq6mJeAXI&t=691s): Legal startup where non-developers built personal agents; interface-driven adoption
- [13:02](https://www.youtube.com/watch?v=8Aoq6mJeAXI&t=782s): Memory encoding vs dreaming consolidation and the Pokémon incorrect-memory example
