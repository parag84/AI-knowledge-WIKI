---
title: Every Correction You Give Your Agent Is Data - Brian Douglas, Paper Compute
channel: AI Engineer
url: https://www.youtube.com/watch?v=vg3JdjGuJwM
video_id: vg3JdjGuJwM
published: '2026-11-10'
duration: '12:48'
topics:
- coding-agents
- evals
- agent-memory
- ux-for-ai
- infra-cost
- agents
relevance: 3
status: active
superseded_by: []
---

# Every Correction You Give Your Agent Is Data - Brian Douglas, Paper Compute

[![Every Correction You Give Your Agent Is Data - Brian Douglas, Paper Compute](../assets/thumbs/vg3JdjGuJwM.webp)](https://www.youtube.com/watch?v=vg3JdjGuJwM)

**AI Engineer** · 2026-11-10 · 12:48 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=vg3JdjGuJwM)

## Summary

A short AI Engineer talk by Brian Douglas (Paper Compute) arguing that the corrections engineers give coding agents are valuable labeled data that usually disappears inside local harnesses. He demos capturing sessions with Tapes and Paper Console, labeling 'pushback' moments, and running a non-public Twin Review prototype that reviews a PR in the style of a teammate, post-trained on that teammate's pushback traces. The takeaway is to collect the traces you already generate, mine corrections that encode team conventions, and turn them into a testable skill first, with evals and fine-tuning as later steps.

## Key insights

- Moments where an expert pushes back on an agent are a high-signal label of knowledge the agent lacks, such as team API conventions or avoiding duplicate services, even when the code compiles. Tagging sessions with a 'pushback' label lets you find these moments later.
  - _Relies on:_ Paper Console supports session labels such as 'pushback'; Example: Rust code that compiles but violates team design decisions _(as of 2026-11-10)_
- Code review is moving from GitHub into local harnesses (Claude, Pi), so reviewer commentary no longer reaches the shared codebase unless session traces are captured centrally.
  - _Relies on:_ Team members review PRs on the command line with Claude or the Pi harness rather than commenting on GitHub _(as of 2026-11-10)_
- Useful session labels to collect go beyond pushback: apologies, 'golden' sessions worth emulating, and regressions, such as agents reinventing existing Go libraries or mock libraries.
  - _Relies on:_ Labels: pushback, apologies, golden sessions, regressions _(as of 2026-11-10)_
- Recommended progression: traces → skills → evals → post-training. Write a skill first, because it delivers most of the value today.
  - _Relies on:_ Tapes stores traces in a local Postgres database; Team had almost 80,000 sessions available to derive skills from; Paper Console is currently waitlisted _(as of 2026-11-10)_
- Supervised fine-tuning with quantized adapters ran on a Qwen 4B model on a single consumer GPU. DPO was impractical at small scale, by Brian's account needing roughly 70B+ models and rented NVIDIA hardware via Brev.
  - _Relies on:_ Qwen 4B model fine-tuned; Quantized on a 5090-class GPU; DPO attempted via NVIDIA Brev; Fireworks used for post-training; Speaker states DPO needs ~70B+ models _(as of 2026-11-10)_
- Parallel 'sweeper' agents in sandboxes can handle well-defined work such as docs, tests and cleanup at scale.
  - _Relies on:_ Sweeper Agent scaled to 10 locally; About 200 concurrent Daytona sandboxes _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **Tapes** (product)
- **Paper Console** (product)
- **Stereos** (product)
- **Sweeper Agent** (product)
- **Twin Review** (product)
- **Claude Code** (product)
- **Codex** (product)
- **Daytona** (product)
- **Greptile** (product)
- **Fireworks** (api)
- **NVIDIA Brev** (product)
- **Braintrust** (product)
- **Qwen** 4B (model)
- **OpenTelemetry** (framework)

## How this applies to AX / design systems

In AX, treat user corrections as a designed interaction rather than friction. Add an explicit 'pushback' or 'correct this' affordance to agent chat and approval components that captures the objection plus a reason tag (convention, duplication, wrong library). In a design system, this could become a Lit correction/feedback web component whose events log structured labels such as pushback, golden and regression to a trace store. For developer portals, mine design-system review pushback (token misuse, reinvented components) into a documented agent skill and an eval page that coding agents must pass.

_Relevance 3/5: Mainly a coding-agent data and fine-tuning talk, but the idea of labeling human pushback as a first-class signal is directly useful for designing correction and supervision UX in agentic products._

## Best moments

- [4:07](https://www.youtube.com/watch?v=vg3JdjGuJwM&t=247s): Paper Console demo showing labeled sessions and the 'pushback' label
- [4:55](https://www.youtube.com/watch?v=vg3JdjGuJwM&t=295s): Why expert pushback encodes knowledge the agent lacks despite compiling code
- [6:19](https://www.youtube.com/watch?v=vg3JdjGuJwM&t=379s): Twin Review run against PR 381, reviewing as the teammate would
- [7:04](https://www.youtube.com/watch?v=vg3JdjGuJwM&t=424s): Observation that review has moved into local harnesses, so commentary is lost
- [9:28](https://www.youtube.com/watch?v=vg3JdjGuJwM&t=568s): Recommended path: traces to skills to evals to post-training; write a skill first
