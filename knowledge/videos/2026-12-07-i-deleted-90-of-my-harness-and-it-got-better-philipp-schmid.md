---
title: I deleted 90% of my harness (And It Got Better) — Philipp Schmid, Google DeepMind
channel: AI Engineer
url: https://www.youtube.com/watch?v=AnUH-wLTizU
video_id: AnUH-wLTizU
published: '2026-12-07'
duration: '16:00'
topics:
- agents
- coding-agents
- evals
- mcp-tools
- infra-cost
- model-releases
- agent-memory
- ai-security
relevance: 3
status: active
superseded_by: []
---

# I deleted 90% of my harness (And It Got Better) — Philipp Schmid, Google DeepMind

[![I deleted 90% of my harness (And It Got Better) — Philipp Schmid, Google DeepMind](../assets/thumbs/AnUH-wLTizU.webp)](https://www.youtube.com/watch?v=AnUH-wLTizU)

**AI Engineer** · 2026-12-07 · 16:00 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=AnUH-wLTizU)

## Summary

Philipp Schmid of Google DeepMind presents an experiment rebuilding a coding agent harness around a single Bash tool and compares four harnesses across roughly 350 coding, knowledge work and terminal tasks. He shows that accuracy scores look nearly identical across harnesses, but tokens and dollars per task differ substantially, and stronger models like Gemini 4 Carbon chain more commands per Bash call, often writing one inline Python script instead of many structured edit calls. The takeaway is to measure token efficiency alongside accuracy, retest and strip your harness with every new model, and watch Code Mode plus MCP structured outputs as the next step.

## Key insights

- Accuracy alone fails to differentiate agent harnesses: across ~350 tasks, four harnesses scored roughly identically, but the Bash plus view-media harness was almost 2x cheaper per task, with fewer tokens and a higher cache hit rate.
  - _Relies on:_ ~350 task personal eval set (coding, knowledge work, terminal); Gemini 4 Argon used; 4 harnesses: bash only, bash + view media, two structured-tool harnesses; each task run once; bash+media ~2x cheaper per task _(as of 2026-12-07)_
- Dedicated file tools (read/edit) can take ~10 turns and ~10x more tokens than a single inline Bash script for the same repository change, because models tend to make one edit per turn.
  - _Relies on:_ ~10 turns vs ~2 turns; ~10x token difference _(as of 2026-12-07)_
- Stronger models benefit more from a Bash-only harness because they chain more commands per call: Gemini 4 Carbon averaged 2.2–3.7 commands per Bash call versus 1.3–1.8 for Gemini 3.5 Flash, yielding up to 3x fewer tokens.
  - _Relies on:_ Gemini 4 Carbon 2.2–3.7 commands/Bash call; Gemini 3.5 Flash 1.3–1.8 commands/Bash call; up to 3x fewer tokens _(as of 2026-12-07)_
- A single Bash tool can replace sub-agent, planning and memory tools: the agent invokes itself via CLI, tracks work in the file system, and long-running commands auto-background after a timeout and return a log file handle.
  - _Relies on:_ Bash tool params: command, description (for user display), async timeout in milliseconds _(as of 2026-12-07)_
- Bash-only harnesses still need a dedicated view-media tool, because catting an image returns binary that fills context and the model cannot see it.
  - _Relies on:_ view media tool added alongside bash _(as of 2026-12-07)_
- Schmid expects a shift toward Code Mode, where models write TypeScript or Python against MCP servers with structured outputs, because a typed abstraction layer is easier to audit and secure than raw Bash calls.
  - _Relies on:_ MCP servers now support returning structured outputs _(as of 2026-12-07)_

## Tools, models & APIs mentioned

- **Gemini 4 Carbon** 4 (model)
- **Gemini 4 Argon** 4 (model)
- **Gemini 3.5 Flash** 3.5 (model)
- **Gemini Decision one** 1 (model)
- **Gemini Decisions API** (api)
- **Pi harness** (framework)
- **Antigravity** (product)
- **AI Studio** (product)
- **Model Context Protocol** (protocol)
- **Code Mode** (other)
- **Bash** (other)

## How this applies to AX / design systems

If agents increasingly act through one Bash or code-mode tool, tool-call UI components can no longer rely on discrete, typed actions like 'edit file'. They need to render a human-readable description, a collapsible script body and streaming background logs. That makes the Bash tool's 'description' parameter a useful pattern for a design system's tool-call card spec, alongside approval UI for opaque scripts. Developer portal docs and evaluation dashboards should also show tokens and dollars per task next to accuracy.

_Relevance 3/5: Useful background on how agent harnesses and tool surfaces are shifting toward Bash/code mode, which affects how tool-call UI and activity displays should be designed, but it is mainly an engineering and evals talk._

## Best moments

- [2:07](https://www.youtube.com/watch?v=AnUH-wLTizU&t=127s): Path A vs Path B: dedicated file tools vs a single Bash script, ~10x token difference
- [4:10](https://www.youtube.com/watch?v=AnUH-wLTizU&t=250s): Design of the single Bash tool, including the description param for user display and async backgrounding
- [8:00](https://www.youtube.com/watch?v=AnUH-wLTizU&t=480s): Harness comparison table: equal scores but ~2x cost difference
- [11:08](https://www.youtube.com/watch?v=AnUH-wLTizU&t=668s): Commands-per-Bash-call numbers for Carbon vs Flash
- [13:58](https://www.youtube.com/watch?v=AnUH-wLTizU&t=838s): Code Mode, MCP structured outputs and security auditability
