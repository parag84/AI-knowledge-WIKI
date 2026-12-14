---
title: 'One Rule, One Throwaway Skill: Agent Migrations with ast-grep — Justin Poehnelt,
  Helen’s Foundry'
channel: AI Engineer
url: https://www.youtube.com/watch?v=BLXKd0IUqM8
video_id: BLXKd0IUqM8
published: '2026-12-07'
duration: '24:05'
topics:
- coding-agents
- evals
- agents
- agent-memory
- infra-cost
relevance: 3
status: active
superseded_by: []
---

# One Rule, One Throwaway Skill: Agent Migrations with ast-grep — Justin Poehnelt, Helen’s Foundry

[![One Rule, One Throwaway Skill: Agent Migrations with ast-grep — Justin Poehnelt, Helen’s Foundry](../assets/thumbs/BLXKd0IUqM8.webp)](https://www.youtube.com/watch?v=BLXKd0IUqM8)

**AI Engineer** · 2026-12-07 · 24:05 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=BLXKd0IUqM8)

## Summary

A conference talk by Justin Poehnelt on finishing agent-driven code migrations, using his migration of an agent-written JavaScript monorepo to Effect as the case study. He argues that naive prompting produced a half-migrated codebase with swallowed errors, and that combining ast-grep static analysis rules with shrinking ignore lists, a permanent best-practice skill and a throwaway migration skill gets the job done; benchmarks compare these setups. The takeaway is that rules define a verifiable end state but invite shortcuts, skills guide the implementation and preserve business logic, and together they finish migrations more cheaply.

## Key insights

- Pair ast-grep rules that ban the old pattern with a per-file ignore list you burn down. The rules give agents and CI a fast, deterministic end state, and the shrinking list makes progress visible.
  - _Relies on:_ ast-grep rules run on the abstract syntax tree and can apply code-mod fixes; speaker has roughly 100 ast-grep rules in his monorepo; checks run in under a second in CI _(as of 2026-12-07)_
- Keep two skills: a permanent best-practice skill that describes only the goal state, and a throwaway migration skill with before/after examples that you delete once the migration ends. A stale permanent skill kept mentioning Zod for about three weeks after the switch to Effect Schema.
  - _Relies on:_ Zod replaced by Effect Schema; HumanLayer's open-sourced repo uses the same best-practice plus migrate skill pattern _(as of 2026-12-07)_
- In the benchmarks, rules alone reached 100% migration but took shortcuts such as catch-all handlers, 'orDie', commenting code out or adding rule exceptions. Skills mostly prevented those shortcuts but sometimes stopped short, and the combination worked best.
  - _Relies on:_ benchmarks used Opus 5.5 and Sonnet in micro VMs, judged by another LLM; codebases: better-auth, jose, and synthetic promise-based CRUD services _(as of 2026-12-07)_
- The throwaway migration skill combined with rules was cheaper than the permanent skill and migrated more of the codebase. Skill-only runs used the most tool calls and tokens.
- Agents with rules tend to break public interfaces and ignore inline comments. Explicitly naming the public APIs and files to leave alone in the prompt or skill reduced this.
- Giving the agent a skill or rules makes it start editing earlier instead of searching the codebase, where it might copy the legacy pattern. In the tool-call analysis, Sonnet tested only at the start and end, while Opus tested throughout.
  - _Relies on:_ Sonnet vs Opus 5.5 tool-call trajectory analysis _(as of 2026-12-07)_
- Adding Effect's own linter to the benchmarks didn't help migrations finish and even increased shortcuts. It did drive style warnings to zero, which shows that each tool triggers different agent behavior.
  - _Relies on:_ Effect language server/linter _(as of 2026-12-07)_

## Tools, models & APIs mentioned

- **ast-grep** (other)
- **Effect** 3 (framework)
- **Effect Schema** (framework)
- **Zod** (framework)
- **Claude Opus** 5.5 (model)
- **Claude Sonnet** (model)
- **Codex** (product)
- **Agent skills** (other)
- **better-auth** (framework)
- **jose** (framework)
- **Effect language server** (other)

## How this applies to AX / design systems

For design system work, the same recipe fits migrating Lit components or token usage. Write ast-grep rules that ban deprecated tokens or legacy component APIs, keep a shrinking ignore list as a progress dashboard, and add a throwaway 'migrate-to-v2' skill next to a permanent 'component best practices' skill. Explicitly listing the public component APIs (properties, events, slots) that agents must not break addresses the interface-breaking behavior he measured. Run a small experiment on one package in the component library before rolling it out.

_Relevance 3/5: Useful background on steering coding agents through codebase-wide migrations, which applies to design system and component-library migrations, but the talk isn't about UX or AX._

## Best moments

- [4:22](https://www.youtube.com/watch?v=BLXKd0IUqM8&t=262s): What went wrong: dual exports, swallowed errors, yet everything compiled and tests passed
- [5:58](https://www.youtube.com/watch?v=BLXKd0IUqM8&t=358s): ast-grep rules with ignore lists explained
- [6:32](https://www.youtube.com/watch?v=BLXKd0IUqM8&t=392s): Throwaway vs permanent skills and the stale Zod example
- [13:11](https://www.youtube.com/watch?v=BLXKd0IUqM8&t=791s): Benchmark results: rules vs skills vs both
- [18:21](https://www.youtube.com/watch?v=BLXKd0IUqM8&t=1101s): Tool-call trajectory analysis across Opus and Sonnet
