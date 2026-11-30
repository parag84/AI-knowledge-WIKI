---
title: How to expose hidden bugs in your vibe coded app
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=a8RaOENF34M
video_id: a8RaOENF34M
published: '2026-11-24'
duration: '22:12'
topics:
- coding-agents
- agent-memory
- ux-for-ai
- agents
relevance: 3
status: active
superseded_by: []
---

# How to expose hidden bugs in your vibe coded app

[![How to expose hidden bugs in your vibe coded app](../assets/thumbs/a8RaOENF34M.webp)](https://www.youtube.com/watch?v=a8RaOENF34M)

**Google Cloud Tech** · 2026-11-24 · 22:12 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=a8RaOENF34M)

## Summary

A Google Cloud Tech 'Build It!' episode in which Devin Chasanoff demonstrates a 'post-build interrogation' method in Google Antigravity for a vibe-coded smart personal trainer app with a local database synced to Firebase. Instead of reading code, he prompts Gemini to act as a non-verbose tutor explaining the architecture conceptually, then challenges contradictions in its answers until hidden assumptions surface, including a local-vs-cloud 'who wins' conflict and an offline workout-completion edge case. The takeaway is to capture findings in two persistent artifacts (a how-our-app-works doc and an agent-readable issues list, optionally linked to per-issue plans) so fixes can be handed to a fresh agent session without polluting the current context.

## Key insights

- After a spec-driven build, prompt the agent to act as a friendly tutor that explains the system conceptually in small steps, with no code and no verbosity, so a non-developer can build a system-architect mental model. Treat this as a deliberate way to surface the assumptions the agent made to fill gaps in the spec.
  - _Relies on:_ Prompt constraints: assume little to no coding knowledge, no code or implementation detail, break into small steps, not overly verbose; Google Antigravity lets you tag a prior conversation as context _(as of 2026-11-24)_
- Challenge the agent when its explanations contradict each other. Here that exposed the difference between a 'transaction ledger' (pending outbox) pattern and the 'snapshot' diff-sync pattern the app actually uses, and made the model's later answers more accurate.
  - _Relies on:_ Two sync patterns discussed: transaction ledger and snapshot; Initial generic answer described a 'pending outbox' _(as of 2026-11-24)_
- Ask 'if local and cloud disagree, who wins?' explicitly. In this app, active plan and chat are local-first with the local DB as source of truth, while history archives treat Firestore as source of truth, which created an offline edge case when a workout is completed without connectivity.
  - _Relies on:_ Cloud database: Firestore; Offline workout completion shows complete locally but is missing from cloud History until a sync retry _(as of 2026-11-24)_
- Don't fix issues mid-interrogation, because it breaks flow and pollutes the agent's context. Instead have the agent create two artifacts: a doc of how this app works, limited to what was directly discussed, and an issues list detailed enough for another agent to understand and fix each issue.
  - _Relies on:_ Artifacts in Antigravity are files/documents; Data flow doc covered architecture, sync model, data flow, error handling, database structure _(as of 2026-11-24)_
- For complex issues, combine planning mode with the issues list by generating a dedicated plan from the collaborative solution discussion and linking it from the issue. This keeps a fresh agent session from losing the extra context.
  - _Relies on:_ Planning mode in Google Antigravity _(as of 2026-11-24)_

## Tools, models & APIs mentioned

- **Google Antigravity** (product)
- **Gemini** (model)
- **Firebase** (product)
- **Firestore** (product)
- **grill me** (other)

## How this applies to AX / design systems

The interrogation-plus-artifacts loop is a concrete AX pattern worth designing for: a 'tutor/explain mode' toggle, a contradiction flag, and a persistent 'how this works' doc plus an agent-readable issue list, shown as side-panel artifacts in an AI component library. For developer portals, the agent-handoff issue format (enough detail for another agent to fix it) suggests a doc template designed for both humans and agents. An experiment: prototype an 'assumptions surfaced' component that lists decisions the agent made beyond the spec, so users can approve or challenge each one.

_Relevance 3/5: Useful workflow pattern for supervising and auditing agent-built work and handing off context between agent sessions, which informs AX thinking, though it is not about designing AX, design systems or portals directly._

## Best moments

- [2:35](https://www.youtube.com/watch?v=a8RaOENF34M&t=155s): Reads the full tutor prompt and explains why each constraint matters
- [9:21](https://www.youtube.com/watch?v=a8RaOENF34M&t=561s): Challenging the agent's contradictory ledger vs sync explanation
- [11:59](https://www.youtube.com/watch?v=a8RaOENF34M&t=719s): 'Who wins' local vs cloud conflict and source-of-truth split
- [15:14](https://www.youtube.com/watch?v=a8RaOENF34M&t=914s): Why not fix in-session: flow state and context pollution
- [16:16](https://www.youtube.com/watch?v=a8RaOENF34M&t=976s): Prompt for the two artifacts: how-it-works doc and agent-readable issues list
