---
title: Why code is breaking production (Google Engineers Explain)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=do17HkyvGSc
video_id: do17HkyvGSc
published: '2026-11-10'
duration: '1:02:45'
topics:
- agents
- ux-for-ai
- ai-security
- coding-agents
- infra-cost
- evals
relevance: 3
status: active
superseded_by: []
---

# Why code is breaking production (Google Engineers Explain)

[![Why code is breaking production (Google Engineers Explain)](../assets/thumbs/do17HkyvGSc.webp)](https://www.youtube.com/watch?v=do17HkyvGSc)

**Google Cloud Tech** · 2026-11-10 · 1:02:45 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=do17HkyvGSc)

## Summary

A Google Cloud Tech podcast panel with the authors and editors of Google's Site Reliability Engineering book (2nd Edition), hosted by Niall Murphy, discussing how reliability practice changes in the AI era. They argue that SLOs and error budgets remain the shared language for 'intentional reliability', while AI-accelerated code generation compresses the SDLC, pushes SRE toward rolling forward instead of rolling back, and makes incident management, gradual agent adoption in production and junior-engineer training more critical. The main takeaway is that writing code got cheap but running code did not, so human judgment, machine-readable intent/specs and staged trust in production agents matter more, not less.

## Key insights

- Set a user-perspective SLO below 100% (e.g. 99.5%) and treat the gap as an error budget to spend on risky rollouts. When the budget is consumed, the team should slow feature velocity, because a 100% target drives burnout, heroics and runaway cost.
  - _Relies on:_ Example SLO cited: 99.5%; Example availability targets: 99.9% or 99.99% _(as of 2026-11-10)_
- Systems acquire implicit SLOs from their historical performance. Google uses intentional brief outages to flush out dependencies that rely on unpromised over-performance.
  - _Relies on:_ Technique described in both the 1st and 2nd editions of the SRE book _(as of 2026-11-10)_
- AI compresses SDLC stages so much that lessons from testing can no longer feed back into design. With production changing continuously, SRE may need to accept rolling forward to probably-good states instead of rolling back to known-good ones.
  - _Relies on:_ Chapter: 'SRE at the tipping point' with AI in SRE book 2nd Edition; Panel cites Google DORA report evidence that AI-assisted development produces more incidents _(as of 2026-11-10)_
- Agents in production should be adopted gradually. They start by assisting incident management and troubleshooting, then get more responsibility as confidence in their reliability grows. This is a staged-autonomy model for trust.
- AI can take roughly 90% of incident friction: log analysis, timeline aggregation, communications and keeping docs current. Humans are still needed for the causal and business understanding across many code submissions. The 'ironies of automation' leave them out of practice for the cases where automation fails.
  - _Relies on:_ Speaker estimate: AI handles ~90% of incident heavy lifting; rollback automation fails ~10% of the time _(as of 2026-11-10)_
- Granularity of intent is a core problem. A one-line prompt yields code containing many decisions the user never expressed. Machine-readable specs such as Open Spec can serve as a common language for invariants and business goals between dev and reliability teams.
  - _Relies on:_ Open Spec cited as an early example; Google exploring 'intent based development' _(as of 2026-11-10)_
- STAMP/STPA/CAST apply systems theory to reliability. STPA identifies unsafe control actions at design time, and CAST analyzes incidents retrospectively. Modal, a small startup, built a taxonomy from past incidents and applied missing controls across services.
  - _Relies on:_ STAMP = System-Theoretic Accident Model and Processes; STPA = System-Theoretic Process Analysis; CAST = Causal Analysis using Systems Theory; Modal talk by Jonathan cited _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **Site Reliability Engineering book** 2nd Edition (other)
- **Open Spec** (framework)
- **DORA report** (other)
- **STPA / STAMP / CAST** (framework)

## How this applies to AX / design systems

The staged-autonomy model for production agents maps to an AX pattern: an approval/autonomy dial component that escalates from 'suggest' to 'act with approval' to 'act and report' as trust grows, with visible track record. The 'granularity of intent' point argues for intent-capture and spec-preview UI that shows which implementation decisions the agent made on the user's behalf. Incident-comms guidance (one live status source instead of a 4,000-person bridge) could inform status/timeline components in developer portals. Beyond that, the content is mostly SRE background.

_Relevance 3/5: Mostly SRE and organizational content, but the ideas on gradually extending agent autonomy in production, intent/spec granularity and the irony of automation are useful background for designing agent supervision and trust UX._

## Best moments

- [7:47](https://www.youtube.com/watch?v=do17HkyvGSc&t=467s): Concise explanation of SLOs and error budgets from the user's perspective.
- [21:01](https://www.youtube.com/watch?v=do17HkyvGSc&t=1261s): AI compressing the SDLC and the shift from rolling back to rolling forward.
- [29:32](https://www.youtube.com/watch?v=do17HkyvGSc&t=1772s): Granularity of intent: a one-line prompt producing unexpressed decisions; agents in production adopted gradually.
- [44:25](https://www.youtube.com/watch?v=do17HkyvGSc&t=2665s): What AI can and can't do in incident response; the irony of automation.
- [53:20](https://www.youtube.com/watch?v=do17HkyvGSc&t=3200s): Junior engineer dilemma and loss of manual incident expertise.
