---
title: 'Ex-GitHub CEO: Better Git Collaboration | Thomas Dohmke, Entire'
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=7XXHDXxkvLg
video_id: 7XXHDXxkvLg
published: '2026-12-21'
duration: '10:32'
topics:
- coding-agents
- ux-for-ai
- agent-memory
- startups-product
- infra-cost
relevance: 4
status: active
superseded_by: []
---

# Ex-GitHub CEO: Better Git Collaboration | Thomas Dohmke, Entire

[![Ex-GitHub CEO: Better Git Collaboration | Thomas Dohmke, Entire](../assets/thumbs/7XXHDXxkvLg.webp)](https://www.youtube.com/watch?v=7XXHDXxkvLg)

**Agentic AI Foundation** · 2026-12-21 · 10:32 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=7XXHDXxkvLg)

## Summary

A 10-minute keynote by Thomas Dohmke (ex-GitHub CEO, now CEO of Entire) at an Agentic AI Foundation conference on why the git forge and pull-request workflow need to be rebuilt for agent-to-human and agent-to-agent collaboration. He argues that agent-generated PRs are growing in volume and size faster than humans can review them, that intent lives in agent session logs rather than diffs, and proposes storing session logs as Git objects linked to commits via 'checkpoints'. The takeaway is that preserving and surfacing intent (session transcripts) alongside code, plus decentralized forge infrastructure, is how teams regain trust in what they merge.

## Key insights

- Teams using coding agents produce roughly 5x more pull requests, and those PRs are larger, so the review queue grows in both count and size; human review becomes the bottleneck.
  - _Relies on:_ Pragmatic Engineer chart using Linear data: agent-using teams ~57 PRs/week vs ~10 for traditional teams; Cursor data shows pull requests getting much bigger _(as of 2026-12-21)_
- More AI changes are being accepted without human review ('Yolo merge') because a green CI and a diff don't reveal whether the change matches the original intent.
- Agent session logs (prompts, tool calls, rejected approaches, corrections) should be treated as valuable as the code, serving as review evidence that the diff matches intent rather than proof of correctness.
- Entire's model links a session log to a Git commit via a 'checkpoint' stored as Git objects, so teammates and future joiners can 'time travel' to see why code was written.
  - _Relies on:_ Session logs stored as Git objects; Checkpoint links session log (tool calls, model responses) to commit SHA and diff _(as of 2026-12-21)_
- The editor has become a fallback interface; terminal and app-based agents (Claude Code, Codex) are now the primary surfaces where development intent is expressed.
  - _Relies on:_ Cursor headline dated April 5, 2026 describing the editor as the fallback _(as of 2026-12-21)_
- Dohmke argues centralized forges can't scale with agent output and proposes decentralized, region-controllable forge infrastructure analogous to Git's distributed design.
  - _Relies on:_ GitHub chart from August 2026 showing PRs, commits and repos accelerating by an order of magnitude or more _(as of 2026-12-21)_

## Tools, models & APIs mentioned

- **Git** (other)
- **GitHub** (product)
- **Claude Code** (product)
- **Codex** (product)
- **Cursor** (product)
- **Entire** (product)
- **Linear** (product)
- **tmux** (other)

## How this applies to AX / design systems

The checkpoint concept—session log on one side, diff on the other, linked in the middle—is a direct layout pattern for an agent review/approval component: an 'intent pane' showing prompts, rejected approaches and corrections next to the change. In an AI component library this suggests a reusable 'provenance' or 'why this changed' Web Component that renders tool-call and model-response history tied to an artifact ID. For developer portals, consider surfacing agent session context on changelog or PR-style doc pages so readers can trace intent behind API changes.

_Relevance 4/5: The core idea—surfacing agent session logs as review evidence linked to diffs—is a concrete AX pattern for supervision and trust that Parag could prototype in review/approval UI, though the talk is light on interface detail._

## Best moments

- [0:31](https://www.youtube.com/watch?v=7XXHDXxkvLg&t=31s): Data on agent teams shipping ~57 PRs/week vs ~10 and growing PR size
- [1:31](https://www.youtube.com/watch?v=7XXHDXxkvLg&t=91s): AI changes accepted without review and the 'Yolo merge' trust problem
- [5:39](https://www.youtube.com/watch?v=7XXHDXxkvLg&t=339s): Argument that session logs are as valuable as code for intent
- [6:21](https://www.youtube.com/watch?v=7XXHDXxkvLg&t=381s): Diagram: session log, checkpoint, and git commit linked together
- [7:13](https://www.youtube.com/watch?v=7XXHDXxkvLg&t=433s): Agent-driven load on forges and case for decentralized infrastructure
