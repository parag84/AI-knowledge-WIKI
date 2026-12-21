---
title: Migrating the Messages API from Python to Rust
channel: Claude
url: https://www.youtube.com/watch?v=fTWF6Z_CdyA
video_id: fTWF6Z_CdyA
published: '2026-12-16'
duration: '14:00'
topics:
- coding-agents
- agents
- ux-for-ai
- startups-product
- infra-cost
relevance: 3
status: active
superseded_by: []
---

# Migrating the Messages API from Python to Rust

[![Migrating the Messages API from Python to Rust](../assets/thumbs/fTWF6Z_CdyA.webp)](https://www.youtube.com/watch?v=fTWF6Z_CdyA)

**Claude** · 2026-12-16 · 14:00 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=fTWF6Z_CdyA)

## Summary

Two Claude Platform engineers at Anthropic discuss how they used Claude to migrate the Messages API service, the central choke point through which all tokens flow, from Python to Rust in about six months without users noticing. They describe moving from giving Claude small coding tasks to giving it goals with verifiable checks (behavioral parity between the two systems, with telemetry, logging and validation), and letting it run parallel loops, port new Python features automatically and build its own tooling. The takeaway is that the human role shifts from specifying how to do the work to stating intent, supplying tools and taste, and reviewing outputs, which makes full migrations and continuous 'hill-climbing' feasible.

## Key insights

- Claude was most effective when given a verifiable goal rather than step-by-step instructions. The goal was that the Python and Rust systems have identical behavior, backed by telemetry, logging and a validation method, and Claude then self-directed diff-hunting loops.
  - _Relies on:_ Messages API migrated from Python to Rust; Migration completed in roughly six months (also referred to as five months) _(as of 2026-12-16)_
- The engineers estimate a comparable in-place migration would traditionally need about 20 experienced engineers over roughly two years. This team had around 15 people, many part-time and without Rust experience, and it 'felt like 100'.
  - _Relies on:_ ~15 people on team, many part-time; Traditional estimate: ~20 engineers, ~2 years; Margin of error within a few percent _(as of 2026-12-16)_
- Autonomous agent loops produced review overload: engineers woke up to 20–30 PRs a day, which was too many to review individually. This forced them to rethink 'the shape' of their supervision instead of reviewing line by line.
  - _Relies on:_ 20–30 overnight changes per reviewer _(as of 2026-12-16)_
- Claude scaled itself when given a time constraint. When asked to redo the whole test strategy in a day instead of a week, it proposed spinning up more sandboxes and parallelizing the work.
- Claude watched for features added to the legacy Python code during the migration and ported them to Rust behind the scenes. This kept the two systems in sync without freezing development.
- After the migration, an agent owns the full performance workflow. It uses rich telemetry to find hotspots, proposes a change, lands it and observes the result, while humans ideally just approve the PR. The engineers frame this as Claude maintaining the 'floor' and raising the 'ceiling'.

## Tools, models & APIs mentioned

- **Claude** (model)
- **Claude Messages API** (api)
- **Rust** (other)
- **Python** (other)

## How this applies to AX / design systems

The shift from task prompting to intent prompting maps directly onto intent-driven AX: delegation UIs could capture a goal plus success criteria and verification sources, not step lists. The 20–30 PRs per morning problem argues for batched, summarized approval components, such as a review queue grouped by intent with confidence and diff-parity signals, rather than per-item approval dialogs. 'Agent proposes, lands, observes; human stamps' is a useful reference flow for designing approval and audit components in an AI component library. The engineers' remark that Claude will 'gleefully run in the wrong direction' supports designing lightweight redirect and steer controls for long-running agents.

_Relevance 3/5: This is a useful case study of goal-based delegation to a coding agent and the review-overload problem, which informs AX supervision patterns, but it has no direct design-system or developer-portal content._

## Best moments

- [5:22](https://www.youtube.com/watch?v=fTWF6Z_CdyA&t=322s): Reflects on how hard it was to keep the two systems in sync, including whether to migrate existing bugs or fix them.
- [6:20](https://www.youtube.com/watch?v=fTWF6Z_CdyA&t=380s): Describes waking up to 20–30 agent PRs and needing to rethink how they supervised the work.
- [7:22](https://www.youtube.com/watch?v=fTWF6Z_CdyA&t=442s): Explains the move to giving Claude verifiable goals, telemetry and validation tools.
- [9:28](https://www.youtube.com/watch?v=fTWF6Z_CdyA&t=568s): Describes the mental-model shift from telling Claude what to do to telling it what should exist, including the sandbox parallelization example.
- [12:05](https://www.youtube.com/watch?v=fTWF6Z_CdyA&t=725s): Frames hill-climbing as Claude maintaining the floor and raising the ceiling, with an agent owning the propose-land-observe loop.
