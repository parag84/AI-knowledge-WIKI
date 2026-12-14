---
title: Ship More as a Team of One with Kiro Crew — Doug Clauson, Kiro
channel: AI Engineer
url: https://www.youtube.com/watch?v=dhlpFrzDyoU
video_id: dhlpFrzDyoU
published: '2026-12-11'
duration: '18:38'
topics:
- coding-agents
- agents
- evals
- ux-for-ai
- ai-security
- startups-product
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# Ship More as a Team of One with Kiro Crew — Doug Clauson, Kiro

[![Ship More as a Team of One with Kiro Crew — Doug Clauson, Kiro](../assets/thumbs/dhlpFrzDyoU.webp)](https://www.youtube.com/watch?v=dhlpFrzDyoU)

**AI Engineer** · 2026-12-11 · 18:38 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=dhlpFrzDyoU)

## Summary

A conference talk by Doug Clauson, a product manager on Amazon's Kiro team, about how the open-source Kiro Crew team scaled from one agent session per developer to 50+ concurrent sessions. He walks through five phases (single session, parallel sessions, memory and schedules on remote machines, assembly-line pipelines, and an orchestrator agent called Ultra Mode), then covers lessons on testing, triaged multi-reviewer gates, subtracting code, and post-merge release and security gates. The main takeaway is that AI gains come from redesigning the process so humans stop being the feedback loop, and from owning the review record rather than reading the code.

## Key insights

- Bolting AI onto an existing process and shrinking only code generation yielded about 1.1–1.2x gains at Amazon. Teams that changed how they worked saw a median 4.5x productivity improvement, measured against their own historical baseline.
  - _Relies on:_ Initial gains 10–20% (1.1x–1.2x); June study in Amazon Stores division; Median 4.5x normalized development velocity; some teams exceeded 10x; Many teams went slower before going faster _(as of 2026-12-11)_
- Sessions per developer plateau at each stage of supervision. One or two sessions caps at 2–3 because the human is the feedback loop. Memory plus schedules on always-on remote machines reaches 10–20. Assembly-line pipelines reach 20–40. An orchestrator agent supervising other agents reaches 50+.
  - _Relies on:_ Stage 3: implicit memory of conventions plus schedules; schedules only help if the machine is on, hence remote; Pipelines stall on non-standard work and need human unblocking; Ultra Mode is in developer preview behind a feature flag _(as of 2026-12-11)_
- Endless agent review loops were broken by triaging comments into blocking issues (e.g. build breaks) and non-blocking ones (e.g. variable names). Non-blocking issues are deferred rather than fixed before merge.
- The merge gate is a fast structural check followed by six reviewers, each casting a single green/red vote. They are two code reviewers on different model families, a design-shape review, a first-principles review, a UX review that checks whether users can act on error messages, and a security review. Any red vote routes the PR to a 'prepare PR' skill that tries to resolve the issues.
  - _Relies on:_ Six reviewers; Code reviewers use Anthropic and OpenAI or open-weight models to avoid model gaps; prepare PR skill lives in the open-source repo _(as of 2026-12-11)_
- The team no longer reviews code. Humans own the 'review record': whether the process ran as expected and produced the desired results. When it didn't, they fix the review process rather than the code.
  - _Relies on:_ About 20% of team time spent on testing _(as of 2026-12-11)_
- A dedicated agent role removes code to counter over-engineering. The same subtract-first principle is applied to the roadmap, because saying yes is now cheap and can erode product shape.
- Merging is not the last check. A release gate agent downloads, installs and runs the repo and exercises core flows. Security runs continuously: hourly against security guidance, daily AppSec review, and an always-on pen-test agent.
  - _Relies on:_ Hourly security guidance check, daily AppSec review, always-on pen test agent _(as of 2026-12-11)_

## Tools, models & APIs mentioned

- **Kiro** (product)
- **Kiro Crew** (product)
- **Ultra Mode** developer preview (other)
- **Kiro CLI** (product)
- **MeshClaw** (product)
- **OpenClaw** (product)

## How this applies to AX / design systems

The five-phase sessions-per-person model is a useful frame for AX supervision UI, with a different interface needed at each stage. Single-session chat suits phase 1, schedule and memory management suits phase 3, and an orchestrator dashboard that surfaces stuck or blocked agents suits phase 5. The 'review record' idea suggests a component pattern: a per-task panel showing each reviewer's green/red vote, which model it ran on, and blocking versus non-blocking findings, replacing raw diff review. A UX-review agent that checks error messages against published guidance could be piloted against design-system content guidelines in the developer portal.

_Relevance 3/5: This is useful background on multi-agent supervision and review-gate patterns that inform AX design for delegation and oversight, though it is aimed at engineering process rather than UI or design systems._

## Best moments

- [1:16](https://www.youtube.com/watch?v=dhlpFrzDyoU&t=76s): Amazon study: median 4.5x gain from changing process
- [6:59](https://www.youtube.com/watch?v=dhlpFrzDyoU&t=419s): Five phases of scaling sessions per developer
- [10:02](https://www.youtube.com/watch?v=dhlpFrzDyoU&t=602s): Ultra Mode orchestrator taking over the human supervision role
- [13:06](https://www.youtube.com/watch?v=dhlpFrzDyoU&t=786s): Blocking/non-blocking triage and six-reviewer gate including UX review
- [14:41](https://www.youtube.com/watch?v=dhlpFrzDyoU&t=881s): Owning the review record instead of code; teaching agents to subtract
