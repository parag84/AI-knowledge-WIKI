---
title: How to Ship Millions of Lines of Agent-Written Code — Jarred Sumner, Anthropic
channel: AI Engineer
url: https://www.youtube.com/watch?v=TvsF67C2F54
video_id: TvsF67C2F54
published: '2026-11-24'
duration: '22:30'
topics:
- coding-agents
- agents
- evals
- infra-cost
- agent-memory
- ux-for-ai
- ai-security
relevance: 3
status: active
superseded_by: []
---

# How to Ship Millions of Lines of Agent-Written Code — Jarred Sumner, Anthropic

[![How to Ship Millions of Lines of Agent-Written Code — Jarred Sumner, Anthropic](../assets/thumbs/TvsF67C2F54.webp)](https://www.youtube.com/watch?v=TvsF67C2F54)

**AI Engineer** · 2026-11-24 · 22:30 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=TvsF67C2F54)

## Summary

Jarred Sumner, creator of Bun and now at Anthropic, explains how he shipped a multi-million-line, agent-written ahead-of-time compiler for Bun, the JavaScript runtime behind Claude Code. He argues that the verification strategy (pre-existing test suites, differential testing across JIT/AOT/untyped builds, fuzzing and hourly scorecards) should dictate the build approach, and walks through five rewrites in about a month, including one run with 140 parallel agents. The main takeaway is that large agent projects are only trustworthy when the tests predate the project and are re-measured constantly, and that humans must keep pushing agents toward ambitious changes rather than tiny increments.

## Key insights

- Choose the build approach by how you will verify it, not the other way round. The team did not rewrite Claude Code in Rust because its tests are written in TypeScript and would have to be ported, and rewritten tests can't be trusted. Bun's Zig-to-Rust rewrite worked because its language-independent TypeScript tests could run against both implementations.
  - _Relies on:_ Bun's tests are written in TypeScript; Bun was rewritten from Zig to Rust over the summer; Claude Code's test suite is TypeScript _(as of 2026-11-24)_
- Lean on test suites that predate the project so the agent can't have tampered with them. For the AOT compiler that meant Bun's own suite, WebKit's tests, test262, Claude Code's tests, and Bun's test runner running in AOT mode.
  - _Relies on:_ Test sources: Bun test suite, WebKit tests, test262, Claude Code tests; Bun's test runner can run in AOT mode _(as of 2026-11-24)_
- Differential testing makes compiler-like problems a good fit for agents. Run the JIT build, the AOT build and a types-stripped build, and require identical behaviour. Then have Claude generate code generators and use a V8 fuzzer extended to TypeScript types to probe many patterns, while also checking that the tests actually catch bugs.
  - _Relies on:_ Fuzzer: V8's JS engine fuzzer (transcribed as 'V8 Zilly'), extended for TypeScript types; TypeScript types treated as predictions, not trusted _(as of 2026-11-24)_
- Split large agent work into two phases. First, a bulk write phase where many agents generate code in parallel and you run only one build. Then a fix phase using long-lived subagents that keep the relevant code in context. The third rewrite used 140 agents at once.
  - _Relies on:_ 140 agents ran simultaneously on the third compiler version; With recent models he relies on long-lived subagents rather than Claude Code workflows _(as of 2026-11-24)_
- Agent output needs human quality review even when the metrics look good. One version gave 2x faster startup and 3x less memory but was 'slop', for example assuming any property named archive meant Bun.archive was in use. Agents also over-produced docs, around 1,500 markdown files, and talked themselves out of ideas with optimistic or pessimistic self-measurement.
  - _Relies on:_ The earlier version produced 2x faster startup and 3x less memory but was rejected; The fourth version took 50s to compile Claude Code; the fifth builds in under 20s; One version was about 900,000 lines of code _(as of 2026-11-24)_
- Supervising many agents relies on an hourly Slack scorecard comparing prioritised metrics against the previous version, plus repeated nudges. The human's job is mostly 'continue', leading questions such as asking why something is taking so long, and pushing for ambition, because otherwise models settle for 0.1% gains instead of 10%.
  - _Relies on:_ An hourly scorecard was posted to Slack showing previous versus current metrics _(as of 2026-11-24)_
- The resulting AOT compiler makes Claude Code use about 4x less memory and start about 2x faster. It beats the JIT on most JetStream 3 benchmarks, but not on eval-heavy code like UglifyJS. It also bans assignments to Object.prototype to block prototype pollution, and it can be tried today via bun upgrade --canary and bun compile.
  - _Relies on:_ About 4x less memory and 2x faster startup for Claude Code; Outperforms JavaScriptCore's JIT and Node.js/V8 on most JetStream 3 benchmarks; Single-threaded Bun-compiled TypeScript 7 is faster than the TypeScript Go port; Command: bun upgrade --canary, then bun compile _(as of 2026-11-24)_

## Tools, models & APIs mentioned

- **Bun** (product)
- **Claude Code** (product)
- **JavaScriptCore / WebKit** (framework)
- **Bun Check** (product)
- **test262** (other)
- **V8 fuzzer** (other)
- **JetStream** 3 (other)
- **TypeScript** 7 (other)
- **Node.js** (product)
- **Slack** (product)

## How this applies to AX / design systems

The supervision pattern of an hourly scorecard comparing previous and current metrics is a concrete AX component worth prototyping: a 'fleet status' card for multi-agent runs with delta indicators and a drill-down. His 'what you do all day' list (continue, leading questions, 'try harder') suggests first-class steering affordances in agent UIs rather than free-text-only chat. For a Lit component library, the principle that tests must predate agent work maps to locking visual-regression and accessibility suites before letting agents refactor components. Treating rewrites as cheaper than refactors, before you ship, could also inform how agents regenerate design-token pipelines.

_Relevance 3/5: This is a strong case study in supervising large fleets of coding agents, which gives useful background for AX thinking, but it is about compilers and runtimes rather than UX, design systems or portals._

## Best moments

- [2:07](https://www.youtube.com/watch?v=TvsF67C2F54&t=127s): How you test decides the whole approach
- [4:03](https://www.youtube.com/watch?v=TvsF67C2F54&t=243s): Why they didn't rewrite Claude Code in Rust: tests can't be trusted once ported
- [8:20](https://www.youtube.com/watch?v=TvsF67C2F54&t=500s): Three-way differential testing across JIT, AOT and untyped builds, plus fuzzing
- [11:26](https://www.youtube.com/watch?v=TvsF67C2F54&t=686s): Agent-written slop example and the 1,500 markdown files problem
- [19:18](https://www.youtube.com/watch?v=TvsF67C2F54&t=1158s): What the human actually does all day while agents write code
