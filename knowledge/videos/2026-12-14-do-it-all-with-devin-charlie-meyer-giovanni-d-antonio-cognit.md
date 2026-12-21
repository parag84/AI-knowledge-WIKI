---
title: Do it All with Devin — Charlie Meyer & Giovanni D'Antonio, Cognition
channel: AI Engineer
url: https://www.youtube.com/watch?v=G5HSZdJKzCQ
video_id: G5HSZdJKzCQ
published: '2026-12-14'
duration: '45:45'
topics:
- agents
- ux-for-ai
- agent-memory
- coding-agents
- evals
- ai-security
- model-releases
- infra-cost
relevance: 4
status: active
superseded_by: []
---

# Do it All with Devin — Charlie Meyer & Giovanni D'Antonio, Cognition

[![Do it All with Devin — Charlie Meyer & Giovanni D'Antonio, Cognition](../assets/thumbs/G5HSZdJKzCQ.webp)](https://www.youtube.com/watch?v=G5HSZdJKzCQ)

**AI Engineer** · 2026-12-14 · 45:45 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=G5HSZdJKzCQ)

## Summary

A two-part AI Engineer talk from Cognition: Charlie Meyer demos running a persistent personal Devin agent in a public Slack channel, and Giovanni D'Antonio explains the research behind their fast, cheap SWE 2 Flash model. Charlie argues that a Slack-resident agent with persistent memory, delegated identity and learned input-to-outcome mappings removes the engineer as a 'meat proxy' for triage, PR review, vulnerability fixes and status relaying, while Giovanni covers mid-training on proprietary data, why inference speed matters for collaborative agent UX, closed cyber-capable weights and the difficulty of verifiers. The main takeaway is that agent value comes from shared context, explicit delegation rules and visible status signals in the place where teams already work, backed by fast models and heavy human review in evals.

## Key insights

- Run a single persistent 'extension of yourself' agent in a public Slack channel where every message spawns an agent session sharing a persistent file store, so any thread since channel creation can be recalled instantly.
  - _Relies on:_ Auto-triage automation on the Slack channel kicks off a Devin session per message; Persistent file store shared by all spawned agents; Channel history since June retained _(as of 2026-12-14)_
- Agents act with a personal access token / service user scoped to the owner's permissions, making delegation governable: it can reference the owner's DMs but nothing the owner can't see.
  - _Relies on:_ Devin uses a service user or personal access token acting as the user _(as of 2026-12-14)_
- Define an explicit mapping from inputs (bug report, question, feature ask, vulnerability) to desired outcomes once, plus trust thresholds, e.g. a vulnerability may go all the way to a merged PR without asking; this takes the human out of the 'meat proxy' relay loop.
  - _Relies on:_ Agent auto-merged a version bump for a Node RCE even though they were not vulnerable _(as of 2026-12-14)_
- Lightweight status signalling via Slack reactions (a construction emoji while work is in progress, a check mark when done) lets humans read agent state at a glance without opening threads.
- A nightly 'memory and dreaming' pass consolidates and links memories so the store doesn't bloat, and named user shortcuts like 'scrutinous review' trigger saved multi-subagent workflows (two independent reviews by different models, then dedupe).
  - _Relies on:_ Sub-agents with 'Opus 55' and 'Astra' used for independent reviews _(as of 2026-12-14)_
- SWE 2 Flash was built by mid-training (extended pre-training) then post-training Thinking Machines' Inkling Small on proprietary data, reaching performance comparable to SWE 2 at ~1/10 the size and at least 3x faster inference, because waiting for tokens is a terrible collaborative experience.
  - _Relies on:_ Inkling Small: 276B parameters, sparse; SWE 2 Flash ~1/10 size of SWE 2; At least 3x faster than SWE 2; Shipped in about two weeks; Demo on Terminal Bench 4 _(as of 2026-12-14)_
- Verifiers are the bottleneck for evals; Cognition relies heavily on human grading and attention to detail, and cites Anthropic's 'grafting' approach of localizing reward hacking in weights that are switched off in prod.
  - _Relies on:_ Anthropic public blog post on grafting reward hacking _(as of 2026-12-14)_

## Tools, models & APIs mentioned

- **Devin** (product)
- **Slack** (product)
- **SWE 2 Flash** (model)
- **SWE 2** (model)
- **Inkling Small** (model)
- **Claude Opus** 55 (as stated) (model)
- **Astra** (model)
- **Sentry** (product)
- **Notion** (product)
- **Pylon** (product)
- **Sanity** (product)
- **Strix** (other)
- **Terminal Bench** 4 (other)

## How this applies to AX / design systems

Charlie's setup is a ready-made AX pattern library: agent status reactions (WIP/done), explicit delegation trust levels (e.g. 'may auto-merge security bumps'), delegated identity scoped to the owner, and named saved workflows like 'scrutinous review'. Parag could prototype these as components in an AI component library—an agent status badge, a delegation-policy editor, and an agent-attribution chip showing which human an agent speaks for in multi-agent threads. The live-preview-in-thread collaboration for non-technical teammates also suggests a developer-portal experiment where docs readers request a running preview from an agent. The model-speed argument supports prioritizing streaming and latency states in chat components.

_Relevance 4/5: The Slack-based delegation patterns (status emoji, delegated identity, trust thresholds to auto-merge, multiplayer threads, agent-to-agent handoffs) are concrete AX patterns Parag can mine, though the talk isn't about design systems or portals directly._

## Best moments

- [3:53](https://www.youtube.com/watch?v=G5HSZdJKzCQ&t=233s): Persistent top-level agent with memory across the whole Slack channel history
- [4:22](https://www.youtube.com/watch?v=G5HSZdJKzCQ&t=262s): Mapping inputs to outcomes and leaving the 'meat proxy' loop
- [10:31](https://www.youtube.com/watch?v=G5HSZdJKzCQ&t=631s): Saved 'scrutinous review' workflow with dual sub-agents and dedupe
- [14:06](https://www.youtube.com/watch?v=G5HSZdJKzCQ&t=846s): Vulnerability auto-remediation and status emoji conventions
- [20:20](https://www.youtube.com/watch?v=G5HSZdJKzCQ&t=1220s): How memory and delegated access tokens actually work
