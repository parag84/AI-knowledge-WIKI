---
title: 'Earning Autonomy: From Missions to Workstreams — Luke Alvoeiro, Factory'
channel: AI Engineer
url: https://www.youtube.com/watch?v=PEkRWqhBbl4
video_id: PEkRWqhBbl4
published: '2026-12-12'
duration: '15:47'
topics:
- coding-agents
- agents
- ux-for-ai
- agent-memory
- infra-cost
- mcp-tools
- evals
- ai-security
- startups-product
relevance: 4
status: active
superseded_by: []
---

# Earning Autonomy: From Missions to Workstreams — Luke Alvoeiro, Factory

[![Earning Autonomy: From Missions to Workstreams — Luke Alvoeiro, Factory](../assets/thumbs/PEkRWqhBbl4.webp)](https://www.youtube.com/watch?v=PEkRWqhBbl4)

**AI Engineer** · 2026-12-12 · 15:47 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=PEkRWqhBbl4)

## Summary

Luke Alvoeiro, who leads Factory's core agent team, explains how Factory evolved from Missions (plan-upfront, long-running multi-agent coding) to Workstreams: standing goals served by agent teams with identity, sandbox environments and shared memory. He walks through the signal-to-spec-to-PR-to-validation loop, autonomy levels L1 to L4 that relax human checkpoints as work proves reliable, and platform validation with a risk judge. The main takeaway is that autonomy should be earned gradually and measured, using metrics like regret-free merge rate, rather than granted on day one.

## Key insights

- Missions failed for most work because its UX assumed everything could be planned up front and discouraged interruption, with no interactive surface once implementation started; Workstreams instead let users hand things over conversationally and have agents report back when finished, blocked, or when the plan changes.
  - _Relies on:_ Missions was a Factory flagship product as of April; Workstreams replaced Missions as the platform _(as of 2026-12-12)_
- Autonomy is modeled as discrete levels tied to pipeline stages: at L1 the workstream pauses for human review at spec, PR and merge; at L4 it auto-merges by default. The owner raises the level only after observing accurate specs and consistently high-quality merges.
  - _Relies on:_ Autonomy levels L1 through L4; L1 checkpoints: spec creation, PR, before merge; L4: auto-merge by default _(as of 2026-12-12)_
- Programmatic tool calling (code mode) has the model write one program that runs many tool calls and prints only relevant results, cutting a 150-ticket Linear move from ~30 inference requests and ~1M tokens to ~60k tokens.
  - _Relies on:_ 150 Linear tickets example; ~30 inference requests and ~1 million tokens normally; ~60k tokens with code mode _(as of 2026-12-12)_
- Rigid DAG-based agent orchestration was too expensive and didn't generalize; a model-driven orchestrator with short instructions (delegate first, assign areas of ownership) worked better.
- Validation uses a risk judge that gets the exact diff and a repo checkout but reads its policy from the mainline branch so a change cannot rewrite the rules it is judged by; weekly mining of acted-on review comments feeds review guidelines.
  - _Relies on:_ Every PR gets code review, security review, dedicated QA and live preview _(as of 2026-12-12)_
- Factory's bar for L4 is regret-free merge rate (merges never needing revert or follow-up fix), measured side by side for Droid-written and human-written PRs, analogous to admitting self-driving cars once they crash less than humans.
  - _Relies on:_ Metric: regret-free merge rate _(as of 2026-12-12)_
- In one October week Factory shipped ~800 PRs to dev, 99% written and 100% reviewed by Droid; 52% of shipped PRs come from workstreams, with a Slack bug-report workstream merging 53 PRs/week and a flaky-test workstream ~40.
  - _Relies on:_ ~800 PRs in one week in October; 99% Droid-written; 52% of PRs from workstreams; 53 PRs/week bug-report workstream; ~40 PRs/week flaky-test workstream _(as of 2026-12-12)_

## Tools, models & APIs mentioned

- **Factory Droid** (product)
- **Factory Workstreams** (product)
- **Factory Missions** (product)
- **Linear** (product)
- **Sentry** (product)
- **Slack** (product)
- **Kubernetes** (other)
- **Amazon EC2** (other)

## How this applies to AX / design systems

The L1–L4 autonomy dial is a concrete AX pattern: design an 'autonomy level' control component with per-stage checkpoints (spec, PR, merge) and evidence panels (merge quality, regret-free rate) that justify raising the level. The spec-review step before any code is a reusable approval-UI pattern for AI component libraries, as are agent status reports (finished, blocked, plan changed). Try prototyping a workstream dashboard showing signals, triage, and checkpoint state, and note the Missions lesson that 'don't interrupt' UX fails for most work.

_Relevance 4/5: The checkpoint-based autonomy dial, spec-review gates and interactive-vs-don't-interrupt lessons are directly applicable AX patterns for designing delegation and trust, though the content is coding-agent specific._

## Best moments

- [2:35](https://www.youtube.com/watch?v=PEkRWqhBbl4&t=155s): Why Missions' plan-upfront, no-interruption UX failed
- [4:38](https://www.youtube.com/watch?v=PEkRWqhBbl4&t=278s): Code mode example: 1M tokens down to 60k
- [9:24](https://www.youtube.com/watch?v=PEkRWqhBbl4&t=564s): Autonomy levels L1 to L4 and earning trust per checkpoint
- [11:29](https://www.youtube.com/watch?v=PEkRWqhBbl4&t=689s): Risk judge reading policy from mainline
- [12:30](https://www.youtube.com/watch?v=PEkRWqhBbl4&t=750s): Regret-free merge rate and self-driving car analogy
