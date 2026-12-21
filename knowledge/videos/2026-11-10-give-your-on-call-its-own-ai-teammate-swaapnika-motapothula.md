---
title: Give Your On-Call Its Own AI Teammate - Swaapnika Motapothula, Chinmay Gandhi
  & Vlad Tsvang, Meta
channel: AI Engineer
url: https://www.youtube.com/watch?v=_NBx2NNOuA4
video_id: _NBx2NNOuA4
published: '2026-11-10'
duration: '15:41'
topics:
- agents
- ux-for-ai
- agent-memory
- coding-agents
- evals
- infra-cost
- mcp-tools
relevance: 4
status: active
superseded_by: []
---

# Give Your On-Call Its Own AI Teammate - Swaapnika Motapothula, Chinmay Gandhi & Vlad Tsvang, Meta

[![Give Your On-Call Its Own AI Teammate - Swaapnika Motapothula, Chinmay Gandhi & Vlad Tsvang, Meta](../assets/thumbs/_NBx2NNOuA4.webp)](https://www.youtube.com/watch?v=_NBx2NNOuA4)

**AI Engineer** · 2026-11-10 · 15:41 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=_NBx2NNOuA4)

## Summary

Meta engineers Chinmay Gandhi, Swaapnika Motapothula and Vlad Tsvang present an AI on-call teammate that runs one agent per rotation with shared context, its own identity, persistent team memory and human approval gates. They walk through an autonomy ladder (investigate, draft fixes for approval, autonomously clear low-criticality work), automation loops for triage, self-repair and shift handoff, and a decision-queue plus chat-digest UX. The takeaway is that the on-call job shifts from investigating to approving decisions backed by evidence, with autonomy earned per action based on mistake cost and detectability, though time savings are not yet rigorously measured.

## Key insights

- Structure agent autonomy as an onboarding ladder: L1 investigates and changes nothing, L2 drafts fixes that need human approval, L3 clears lower-criticality work on its own while high-criticality work stays human-owned.
  - _Relies on:_ Three levels: investigate, act with approval, autonomous on lower criticality; Next rung planned: earning medium criticality autonomy with evidence _(as of 2026-11-10)_
- Promote an action up the ladder only when mistakes are cheap, caught by tests/CI/review, and the agent already has a track record on that exact action. That is why closing a noisy alert can be autonomous while a production mitigation still waits for a human.
- Replace per-item supervision with a decision queue. In their example 23 items came in, 18 were handled, 2 were in progress and only 3 needed a human. Each queued item states what it needs and has a 'run this' call-to-action button.
  - _Relies on:_ Example: 23 incoming, 3 need you, 18 handled, 2 in progress; Daily digest posted at 9:00 a.m. to team chat _(as of 2026-11-10)_
- Deliver agent output where people already are. A chat digest summarizes handled items rather than listing them, gives one-tap approvals such as a quota bump from a phone, and lets users reply in the thread to get evidence, breakdowns and a drafted rollback they can approve inline.
- Team-owned memory carries corrections across shifts with provenance. A rule Sam taught on Monday is reused for Jordan three days later, and the agent says where the fix came from. Entries are retrieved semantically, scored on whether they actually helped, and promoted or retired automatically.
  - _Relies on:_ Memory retrieval is semantic; Corrections reopen the item and become memory _(as of 2026-11-10)_
- Treat unattended automation as something that fails quietly. A scheduled loop finds stuck or failed runs, retries and repairs broken schedules, and pages a human only if it cannot fix the problem itself. Every run is logged so anyone can inspect the trajectory or resume the conversation.
- Keep the core agent generic, a model using tools in a loop, and put the expertise in per-team config. Teams bring their own agents, skills, runbooks and memory, so adding a rotation becomes setup rather than a new project. A planned next step lets teams write skills from chat without code.
  - _Relies on:_ About three quarters of new code at Meta is written with AI (speaker claim) _(as of 2026-11-10)_

## How this applies to AX / design systems

The autonomy ladder can become a design-system primitive: a per-action trust-level badge and approval component (investigate / propose / auto-handled) with consistent states across products. The '3 need you' decision queue and the digest summary are reusable AX patterns worth prototyping as Lit components. Useful pieces include a decision card with evidence, a hypothesis, a 30-second verify step and a run-this CTA. Memory-provenance UI, such as citing that a fix came from Sam's correction and offering a 'that was wrong' reopen affordance, is a concrete pattern for citation and feedback components in an AI component library.

_Relevance 4/5: A concrete production case of supervising and trusting agents (autonomy ladder, decision queue, one-tap approvals, memory provenance) that maps directly onto AX patterns Parag designs, though the domain is SRE rather than design systems or portals._

## Best moments

- [1:35](https://www.youtube.com/watch?v=_NBx2NNOuA4&t=95s): Side-by-side contrast of a reactive assistant (human as glue) versus a proactive teammate
- [4:42](https://www.youtube.com/watch?v=_NBx2NNOuA4&t=282s): Autonomy ladder explained through the new-hire onboarding analogy
- [7:19](https://www.youtube.com/watch?v=_NBx2NNOuA4&t=439s): Decision queue UI: 23 items in, only 3 need a human
- [8:19](https://www.youtube.com/watch?v=_NBx2NNOuA4&t=499s): Chat digest and in-thread evidence, follow-up and approval flow
- [11:58](https://www.youtube.com/watch?v=_NBx2NNOuA4&t=718s): Team memory with provenance across shifts, plus promoting and retiring entries
