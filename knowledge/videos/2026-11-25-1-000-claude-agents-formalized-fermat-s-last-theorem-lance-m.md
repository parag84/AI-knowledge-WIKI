---
title: 1,000 Claude Agents Formalized Fermat's Last Theorem — Lance Martin, Anthropic
channel: AI Engineer
url: https://www.youtube.com/watch?v=wrfbI5eyLAI
video_id: wrfbI5eyLAI
published: '2026-11-25'
duration: '18:43'
topics:
- agents
- agent-memory
- rag
- ai-security
- evals
relevance: 3
status: active
superseded_by: []
---

# 1,000 Claude Agents Formalized Fermat's Last Theorem — Lance Martin, Anthropic

[![1,000 Claude Agents Formalized Fermat's Last Theorem — Lance Martin, Anthropic](../assets/thumbs/wrfbI5eyLAI.webp)](https://www.youtube.com/watch?v=wrfbI5eyLAI)

**AI Engineer** · 2026-11-25 · 18:43 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=wrfbI5eyLAI)

## Summary

Lance Martin of Anthropic tells two stories about Claude's frontier capabilities: a 1,000-agent team formalizing Fermat's Last Theorem in Lean, and advances in agent memory including "dreaming". The multi-agent run used only per-agent sandboxes, Git and a SQL database, with the lead agent inventing its own coordination tables and agents reassigning themselves over about 30 hours, while the memory work shows stronger models write more salient memories and that offline dreaming over transcripts fixes poisoned memories and builds better wikis. The takeaway is that capable models need less domain scaffolding, and splitting memory into in-session writes plus offline consolidation yields more coherent long-term knowledge.

## Key insights

- A team of 1,000 Claude agents (1 lead, 999 helpers) formalized Fermat's Last Theorem in Lean over about 30 hours using only Git and a SQL database, with no domain-specific harness and no human steering on the solution.
  - _Relies on:_ 1,000 agents: 1 lead + 999 helpers; ~30 hour run; Primitives: Git and SQL database only; Prior September result used ~12 agents plus the domain harness and researcher support; Proof has 60 statements; Announced with Fable 5 launch _(as of 2026-11-25)_
- About 5 minutes into the run, the lead agent created its own coordination tables, unprompted: announcements, role assignments, notes per subtask, and a 'landed' table for merged Lean code. Agents then reallocated themselves across the 60 statements as work progressed.
  - _Relies on:_ Tables: announce, assign, notes, land; Created ~5 minutes into the run _(as of 2026-11-25)_
- Safety for the 1,000-agent run relied on containment rather than task scaffolding. Each agent had its own sandbox with restricted network access, real-time monitoring of every tool call for escapes, and offline review of all agent runs every 10 minutes.
  - _Relies on:_ Per-agent sandbox with restricted network; Real-time tool-call monitoring; Offline monitoring every 10 minutes _(as of 2026-11-25)_
- On CL Bench (40 sequential database questions with fresh sessions and a memory directory, no special memory prompting), Sonnet 4.6 gained little from memory because it did not reliably write to or read from it. Sonnet 5 and Opus models benefited progressively more.
  - _Relies on:_ CL Bench: open-source continual learning benchmark; 40 questions, fresh session each; Sonnet 4.6 shows little memory benefit; Opus 5.5 mentioned at the top end _(as of 2026-11-25)_
- In Pokémon gameplay, Claude 3.7 Sonnet wrote an indiscriminate, bloated memory directory. Fable 5 wrote a much tighter set of strategic insights and progressed further, which suggests memory quality tracks the model's sense of what is salient.
  - _Relies on:_ Claude 3.7 Sonnet vs Fable 5 memory directories _(as of 2026-11-25)_
- Dreaming, an offline reflection pass over transcripts and notes, fixed a poisoned memory (a wrong landmark location) that had trapped Claude in a regression loop in Pokémon. It also filled placeholder gaps and created an index in Claude-built wikis.
- On 25 questions over the anonymized corpus of Stainless, the company Anthropic acquired, raw semantic search scored about 53%. A Claude-built wiki improved as more dreaming tokens were spent, and wiki plus search together beat search alone.
  - _Relies on:_ Stainless acquired in May; 25 questions; Raw search baseline ~53% _(as of 2026-11-25)_

## Tools, models & APIs mentioned

- **Claude Fable** 5 (model)
- **Claude Sonnet** 4.6 (model)
- **Claude Sonnet** 5 (model)
- **Claude Opus** 5.5 (model)
- **Claude Sonnet** 3.7 (model)
- **Lean** (framework)
- **Git** (other)
- **CL Bench** (other)
- **Stainless** (product)

## How this applies to AX / design systems

The lead agent's self-made announce, assign, notes and land tables map directly onto a multi-agent supervision dashboard: a global announcements feed, a worker-assignment view, a task tree with in-progress and done states, and a 'landed' changelog, all worth prototyping as AX components. Dreaming suggests a 'memory review' pattern, where users can inspect, correct or approve consolidated memories and see what was promoted into injected context, which could become a governed component in an AI component library. For developer portals, the result that a Claude-built wiki plus search beat raw search argues for testing agent-maintained, periodically consolidated documentation indexes.

_Relevance 3/5: Useful background on multi-agent coordination and memory patterns that inform how AX surfaces supervision, progress and agent memory, but it is research-focused with no direct UI or design-system guidance._

## Best moments

- [3:18](https://www.youtube.com/watch?v=wrfbI5eyLAI&t=198s): Harness setup: per-agent sandboxes, Git and SQL only, and safety monitoring.
- [3:49](https://www.youtube.com/watch?v=wrfbI5eyLAI&t=229s): Lead agent invents its own coordination tables, with a read/write visualization.
- [5:23](https://www.youtube.com/watch?v=wrfbI5eyLAI&t=323s): Task tree and agents reallocating themselves over the run.
- [11:05](https://www.youtube.com/watch?v=wrfbI5eyLAI&t=665s): Pokémon memory directories compared: Claude 3.7 Sonnet vs Fable 5.
- [15:41](https://www.youtube.com/watch?v=wrfbI5eyLAI&t=941s): Building a company wiki with dreaming compute vs raw search.
