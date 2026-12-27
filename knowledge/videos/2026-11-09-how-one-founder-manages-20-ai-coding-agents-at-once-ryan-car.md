---
title: How One Founder Manages 20 AI Coding Agents at Once - Ryan Carson, Untangle
channel: AI Engineer
url: https://www.youtube.com/watch?v=BTtyguoPvBU
video_id: BTtyguoPvBU
published: '2026-11-09'
duration: '15:29'
topics:
- coding-agents
- agents
- ux-for-ai
- startups-product
- evals
relevance: 4
status: active
superseded_by: []
---

# How One Founder Manages 20 AI Coding Agents at Once - Ryan Carson, Untangle

[![How One Founder Manages 20 AI Coding Agents at Once - Ryan Carson, Untangle](../assets/thumbs/BTtyguoPvBU.webp)](https://www.youtube.com/watch?v=BTtyguoPvBU)

**AI Engineer** · 2026-11-09 · 15:29 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=BTtyguoPvBU)

## Summary

Ryan Carson, founder of Untangle (an AI paralegal for family law), describes how his team runs software development with cloud coding agents organised like a human org chart, and how they now hire engineers. A single 'engineering manager' session in Devin, mostly driven by voice, pulls one-PR tickets from Linear and supervises up to about 20–25 builder agents, with a 15-minute automation, capped three-loop reviews, QA child agents, a merge queue manager and a mandatory human watch of each feature's test video before shipping. The takeaway is that humans should supervise through a single manager agent plus deterministic automations and video evidence, and that hiring should judge candidates on recorded agent-operation work rather than conversations.

## Key insights

- Run one 'engineering manager' agent session that never writes code and is the human's only interface; it manages roughly 5–25 builder agents, and the human never enters builder sessions. The practical ceiling is set by the human's ability to understand what the manager is reporting, not by compute.
  - _Relies on:_ Devin sessions used as manager and builder agents; about 20 builders per manager, range 5 to ~25 _(as of 2026-11-09)_
- Don't trust the manager agent to check on builders by itself; use a deterministic scheduled automation that forces it to read every child session and push things along every 15 minutes (he tried 10 and settled on 15).
  - _Relies on:_ Devin automations feature; 15-minute check interval _(as of 2026-11-09)_
- Cap builder–reviewer loops at three; any important unfixed bugs after three rounds escalate to the manager agent, and from there to the human only if needed. This gives a tiered escalation path instead of constant human interruption.
  - _Relies on:_ max 3 review loops; Devin built-in review agents _(as of 2026-11-09)_
- The non-skippable human-in-the-loop gate is watching a recorded video of each UI feature in use, with green/red test results, after reading a summary of what the PR should do. Carson insists this be done on a laptop, not a phone, because the temptation to rubber-stamp is strong.
  - _Relies on:_ Devin 'test' feature builds test cases and records a video with pass/fail status _(as of 2026-11-09)_
- Voice is his primary channel to the manager agent because he absorbs audio better than reading, suggesting spoken status updates as a supervision modality for agent fleets.
- With many parallel agents, add a dedicated merge queue manager session to coordinate collisions such as database migration numbers, and let agent sessions message each other directly to unblock work; work is tracked as one ticket = one PR in Linear with dependency-aware pulling.
  - _Relies on:_ Linear as ticket board; GitHub merge queues; Devin inter-session messaging _(as of 2026-11-09)_
- Untangle hires by asking candidates for an unguided ~45-minute screen recording of shipping a feature with an agent on their own app, ranking videos with an agent, then giving the top five a paid 16-hour trial with a Devin seat, recorded via Loom, with no calls before the finalist stage to avoid bias.
  - _Relies on:_ ~45-minute free submission video; top 5 candidates; 16-hour paid fixed-fee trial; Loom for recording _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **Devin** (product)
- **Linear** (product)
- **GitHub merge queues** (product)
- **Loom** (product)
- **Cursor** (product)

## How this applies to AX / design systems

This is a ready-made reference model for AX supervision surfaces: a single 'manager' conversation, tiered escalation (builder → manager → human), and an explicit 'evidence ready for review' state with summary + video + pass/fail before a 'ship it' approval. In an AI component library, that suggests components like an agent-fleet status panel, an escalation/notification item, and an approval card that embeds recorded evidence and test results, possibly with a voice-briefing mode. It also argues for designing review flows that discourage rubber-stamping on small screens. For developer portals, documenting 'scheduled supervisor check' and 'capped review loop' patterns would be useful agent-orchestration guidance.

_Relevance 4/5: It is a concrete, in-production model of how a human supervises and trusts many agents (manager agent, voice interaction, escalation, video evidence as the approval gate), which maps directly onto AX patterns for delegation and supervision, though it is not about UI components themselves._

## Best moments

- [2:08](https://www.youtube.com/watch?v=BTtyguoPvBU&t=128s): Org chart with humans at top and a non-coding manager agent driven by voice
- [3:32](https://www.youtube.com/watch?v=BTtyguoPvBU&t=212s): One manager managing up to ~20–25 builders and why human comprehension is the bottleneck
- [4:12](https://www.youtube.com/watch?v=BTtyguoPvBU&t=252s): Why a deterministic 15-minute automation is required instead of trusting the agent
- [6:14](https://www.youtube.com/watch?v=BTtyguoPvBU&t=374s): Video-of-feature as the human approval gate and the temptation to skip it on a phone
- [9:55](https://www.youtube.com/watch?v=BTtyguoPvBU&t=595s): Merge queue manager to coordinate parallel agent PRs
