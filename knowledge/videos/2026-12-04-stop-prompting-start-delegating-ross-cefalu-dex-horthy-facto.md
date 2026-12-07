---
title: Stop Prompting, Start Delegating — Ross Cefalu & Dex Horthy, Factory
channel: AI Engineer
url: https://www.youtube.com/watch?v=OU0iA4Xo3Xw
video_id: OU0iA4Xo3Xw
published: '2026-12-04'
duration: '1:01:25'
topics:
- agents
- coding-agents
- ux-for-ai
- agent-memory
- infra-cost
- mcp-tools
relevance: 4
status: active
superseded_by: []
---

# Stop Prompting, Start Delegating — Ross Cefalu & Dex Horthy, Factory

[![Stop Prompting, Start Delegating — Ross Cefalu & Dex Horthy, Factory](../assets/thumbs/OU0iA4Xo3Xw.webp)](https://www.youtube.com/watch?v=OU0iA4Xo3Xw)

**AI Engineer** · 2026-12-04 · 1:01:25 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=OU0iA4Xo3Xw)

## Summary

A workshop talk from Factory where Ross Cefalu and Dex Horthy introduce Workstreams, a product for delegating long-running projects to an orchestrator agent that manages worker agents, shared files, cloud machines and automations. They demo a two-week-old workstream with RPI docs, PR slots and auto-merge, plus a PR review UI with walkthroughs, semantic diffs and validation videos, and discuss turning review feedback into skills and lint rules. The main takeaway is that delegation at scale moves the bottleneck to human review and steering, so the interface has to raise the level of understanding (product change, architecture, semantic diff, visual evidence) and let humans pick how involved they want to be.

## Key insights

- Workstreams model delegation as a single chat with an orchestrator, framed as an engineering manager that only delegates and never does the work. Its tools are create agent, ask status, receive message, interrupt agent and create automation, so it stays always available without interrupting running work.
  - _Relies on:_ Factory Workstreams; Factory coding agent: Droid; predecessor product: Missions (launched January); orchestrator tools are representative, not exact _(as of 2026-12-04)_
- The product lets users choose their level of involvement. Some users jump into each agent's session ('founder mode'), while Dex talks to the orchestrator about 80% of the time and goes direct to an agent only for interview-style 'grill me' sessions.
  - _Relies on:_ Dex: ~80% of interaction with orchestrator _(as of 2026-12-04)_
- A shared file system acts as a collaborative source of truth across humans, the orchestrator and agents, holding plans, specs, handoffs and learned preferences. Ross asks agents to keep a structured human-readable space separate from their own looser agent-to-agent notes.
  - _Relies on:_ Ross keeps a per-teammate folder of review preferences and common mistakes _(as of 2026-12-04)_
- The first Workstreams version had no built-in PR review and produced many unmerged draft PRs. The review UI now layers a product-change walkthrough, a code-architecture view, a semantic diff grouped logically rather than alphanumerically, and for UI changes a validation video of the running app.
  - _Relies on:_ workstreams can produce ~100 PRs/day; a teammate sent Ross 37 PRs in one morning _(as of 2026-12-04)_
- Automations, triggered by cron or webhooks (e.g. PR review requesting changes), can be created by the human or proposed by the orchestrator when it spots repeated workflows, subject to approval. Dex caps the workstream at two open PRs at a time to avoid overloading CI review bots.
  - _Relies on:_ example: every weekday at 9:00 summarize open to-dos; automation pings every 15 minutes in demo _(as of 2026-12-04)_
- Repeated human review comments should be turned into skills or Oxlint rules via a periodic automation, creating a self-improving loop. Factory bans useEffect through a lint rule because agents can easily write around it.
  - _Relies on:_ Oxlint (Rust-based linter for TypeScript); Factory open-source Oxlint rules repo; Factory has no useEffect hooks in its codebase _(as of 2026-12-04)_
- Cloud sandboxes scale better than git worktrees beyond roughly 30 to 50 parallel agents. Worktrees hit port conflicts, memory exhaustion and noisy performance measurements, while each sandbox agent gets a pre-baked template image with the repo checked out.
  - _Relies on:_ k3d used for local Kubernetes testing; 100,000 lines of Go to TypeScript migration running ~1 week; compute options: BYOM, ephemeral cloud sandboxes, local _(as of 2026-12-04)_

## Tools, models & APIs mentioned

- **Factory Workstreams** (product)
- **Droid** (product)
- **Factory Missions** (product)
- **humanlayer/skills (RPI skill)** (other)
- **Oxlint** (other)
- **Linear** (product)
- **k3d** (other)
- **git worktrees** (other)
- **MCP** (protocol)

## How this applies to AX / design systems

The orchestrator-plus-agents layout is a reference pattern for AX components. Parag could model a 'delegate' chat panel, per-agent session drawers, an involvement-level setting and an approval prompt for agent-suggested automations. The PR walkthrough (product change, architecture, semantic diff, validation video) suggests a reusable 'agent work review' component family for an AI component library, and a developer-portal pattern for summarizing agent output. The static-HTML PRD commenting trick (comments stored in localStorage, then copied back to the agent) is a cheap experiment for human-to-agent feedback on docs.

_Relevance 4/5: It is a concrete product case study of agentic UX patterns for delegation, orchestrator chat, steering, involvement levels and PR review walkthroughs, which maps directly onto AX and AI component design even though it is aimed at engineering workflows._

## Best moments

- [1:44](https://www.youtube.com/watch?v=OU0iA4Xo3Xw&t=104s): Framing: orchestrator as engineering manager you converse with, humans still steer
- [10:00](https://www.youtube.com/watch?v=OU0iA4Xo3Xw&t=600s): Choosing how involved you want to be; less prescriptive goals give better results
- [16:47](https://www.youtube.com/watch?v=OU0iA4Xo3Xw&t=1007s): Why the shared folder exists: keeping coherence on subjective goals
- [37:27](https://www.youtube.com/watch?v=OU0iA4Xo3Xw&t=2247s): Steering agents directly vs via orchestrator, 80% rule, agent messaging
- [39:27](https://www.youtube.com/watch?v=OU0iA4Xo3Xw&t=2367s): PR walkthrough UI: product changes, architecture, semantic diff, validation video
