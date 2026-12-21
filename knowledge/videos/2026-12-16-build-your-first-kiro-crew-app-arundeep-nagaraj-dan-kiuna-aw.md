---
title: Build Your First Kiro Crew App — Arundeep Nagaraj & Dan Kiuna, AWS
channel: AI Engineer
url: https://www.youtube.com/watch?v=5jxA7FRxFso
video_id: 5jxA7FRxFso
published: '2026-12-16'
duration: '37:19'
topics:
- ux-for-ai
- agents
- coding-agents
- mcp-tools
- startups-product
- ai-security
relevance: 4
status: active
superseded_by: []
---

# Build Your First Kiro Crew App — Arundeep Nagaraj & Dan Kiuna, AWS

[![Build Your First Kiro Crew App — Arundeep Nagaraj & Dan Kiuna, AWS](../assets/thumbs/5jxA7FRxFso.webp)](https://www.youtube.com/watch?v=5jxA7FRxFso)

**AI Engineer** · 2026-12-16 · 37:19 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=5jxA7FRxFso)

## Summary

An AWS Kiro customer-success workshop recorded at AI Engineer Code Summit showing how to build a Kiro Crew app, a custom UI bundle on top of the Kiro CLI agent harness. The presenters argue chat is the wrong interface for many kinds of agent work and build a 'Backlog Factory' Kanban board that triages mock GitHub issues, adds a bug-reproducer agent, then runs a fixer/reviewer sub-agent loop that produces diffs for a human merge decision. The takeaway is that the shape of the work (list, queue, board, pipeline) should determine the agent's interface, and that such apps can be packaged with a manifest and shared via GitHub.

## Key insights

- Chat is a poor interface for supervising many concurrent agent tasks because users have to keep asking the agent whether work is done. Match the UI to the work: a list for laundry-list tasks, a queue for tickets, a board for multi-stage work, a pipeline for sequential steps.
  - _Relies on:_ Kiro Crew calls these custom interfaces 'apps' _(as of 2026-12-16)_
- A Kiro Crew app goes beyond an agent plugin (skills + MCP servers). It also bundles cron jobs, memory, calls to the harness API, and a UI bundle that renders a custom interface.
  - _Relies on:_ Kiro Crew harness built on Kiro CLI; UI is React/JavaScript/HTML with a Python or JavaScript backend; Kiro Crew open-sourced August 2026, ~5K GitHub stars _(as of 2026-12-16)_
- Kiro's own repo receives about 195 issues a day. A label-driven 'software factory' routes each one: bugs go through reproduce, fix and merge, while feature requests go through triage using 'five whys' and principles. Issues escalate to a 'needs triage/needs human' state only when a human is required.
  - _Relies on:_ ~195 issues per day on the Kiro Crew repo _(as of 2026-12-16)_
- The Backlog Factory board surfaces a 'Needs you' column where the human agrees, rejects or parks each issue before re-running. Bug cards show the real CLI command and failing output from a reproducer agent so the decision is grounded in evidence.
  - _Relies on:_ Sample CLI app named 'jot'; About 100 mocked issues; demo showed 21 in 'needs you' _(as of 2026-12-16)_
- Fixer and reviewer sub-agents run in parallel in a loop until they reach a green state, then post a diff to a 'Ready to merge' column. The agent never merges on its own; the human gives the final approval, though auto-merge on passing checks is offered as an optional extension.
  - _Relies on:_ Sub-agents: backlog factory, reproducer, fixer, reviewer; Sub-agents can sit in a queued state under memory pressure _(as of 2026-12-16)_
- Apps are installed from a local path through Discover > database icon > install from path. A trust prompt must be accepted before the app can be enabled. Apps are shared by pushing to GitHub with a manifest that Crew can generate.
  - _Relies on:_ Repo: kirodotdev-labs/sample-kiro-crew-app-workshop; App name: Backlog Factory Workshop _(as of 2026-12-16)_
- The workshop itself is delivered as a Crew app: a guided checklist UI that launches pre-prompted 'guide chat' sessions to build the second app conversationally, including the slide deck, which was an HTML file made with Crew.

## Tools, models & APIs mentioned

- **Kiro Crew** (product)
- **Kiro CLI** (product)
- **Kiro** (product)
- **MCP** (protocol)
- **jot** (other)
- **GitHub** (product)
- **React** (framework)

## How this applies to AX / design systems

The 'work shape → interface' mapping (list, queue, board, pipeline) is a strong basis for an AX pattern-library page and for AI component primitives. Examples: an agent task card with status lanes, a 'needs you' approval column (agree/reject/park), an evidence block showing the reproduction command and output, a diff-review card, and a queued/running sub-agent indicator. Prototype a Lit web-component Kanban for agent supervision, with each card exposing its reason and evidence and a human merge gate as the default. For developer portals, the install-from-path flow with a trust prompt and a manifest is worth studying when documenting extensible agent apps.

_Relevance 4/5: It directly argues for task-shaped agent interfaces (boards, queues, pipelines) with human approval gates, a core agentic UX pattern Parag designs for, though it is mostly a hands-on product workshop._

## Best moments

- [2:38](https://www.youtube.com/watch?v=5jxA7FRxFso&t=158s): Argument that chat is the wrong interface, plus list/queue/board/pipeline mapping
- [5:07](https://www.youtube.com/watch?v=5jxA7FRxFso&t=307s): What a Crew app is versus a plugin: cron, memory, harness API, UI bundle
- [6:11](https://www.youtube.com/watch?v=5jxA7FRxFso&t=371s): Kiro's own 195-issues-a-day software factory and label lifecycle
- [19:54](https://www.youtube.com/watch?v=5jxA7FRxFso&t=1194s): Demo of the triage board and the 'needs you' agree/reject/park controls
- [26:46](https://www.youtube.com/watch?v=5jxA7FRxFso&t=1606s): Ready-to-merge diffs, parallel fixer sub-agents, and human final approval
