---
title: How to get the most out of Claude Duet
channel: Claude
url: https://www.youtube.com/watch?v=GdhaI9s6Unc
video_id: GdhaI9s6Unc
published: '2026-12-12'
duration: '3:10'
topics:
- agents
- ux-for-ai
- agent-memory
- startups-product
- ai-security
- mcp-tools
relevance: 5
status: active
superseded_by: []
---

# How to get the most out of Claude Duet

[![How to get the most out of Claude Duet](../assets/thumbs/GdhaI9s6Unc.webp)](https://www.youtube.com/watch?v=GdhaI9s6Unc)

**Claude** · 2026-12-12 · 3:10 · relevance 5/5 · [Watch on YouTube](https://www.youtube.com/watch?v=GdhaI9s6Unc)

## Summary

A short Anthropic walkthrough of Claude Duet, a proactive agent app now out of research preview, shown through the five messages it sent the Claude YouTube channel lead in one workday. It demos a filtered morning brief, a calendar/email mismatch caught with a drafted note held for approval, a voice-note task executed on a cloud computer and returned as an editable artifact, a flagged deadline change plus a saved preference, and an unrequested meeting-prep brief. The main takeaway is to hand the agent standing goals rather than one-off tasks, while it asks for approval before consequential actions.

## Key insights

- Claude Duet inverts the assistant model: the agent messages the user first, for example a morning brief that surfaces only two high-priority items from dozens of messages and calendar changes and leaves out the rest.
  - _Relies on:_ Claude Duet out of research preview; Example: 5 agent-initiated messages in one workday _(as of 2026-12-12)_
- The approval policy is scoped to irreversible or consequential verbs. The agent asks before it 'sends, pays, signs, or deletes' anything, so drafts wait for a one-tap Approve.
  - _Relies on:_ Approval required for send, pay, sign, delete actions; Approve action in-app _(as of 2026-12-12)_
- Long tasks run asynchronously on the agent's own cloud computer, so the user can put the phone away. Results come back in a 'Make' tab as editable artifacts, such as a slide deck built from last month's template in Drive.
  - _Relies on:_ Runs on its own computer in the cloud; Make tab for finished artifacts; Google Drive template used as input _(as of 2026-12-12)_
- Users can tell the agent what to notify them about and how often, and the agent saves these as notes. Giving reasons along with the rule, such as 'tell me what else it affects', gives it more context for future decisions.
  - _Relies on:_ Saved notes/preferences tune notification behavior _(as of 2026-12-12)_
- The recommended delegation pattern is a standing goal instead of a single task. A task finishes once, while a goal is ongoing. For example, 'Make sure I never walk into a meeting unprepared' produced an unrequested one-page meeting brief built from emails and shared docs.
- Onboarding carries over existing Claude account memory, skills and connected apps. To get past a blank start, it suggests the prompt 'What could you take on for me this week?'
  - _Relies on:_ Available on iOS, Android, Mac, web at claude.ai/duet; 150+ countries; EEA, UK, Switzerland pending; Memory, skills, connected apps shared with Claude account _(as of 2026-12-12)_

## Tools, models & APIs mentioned

- **Claude Duet** (product)
- **Claude app** (product)
- **Google Drive** (product)

## How this applies to AX / design systems

Use Duet's patterns as a reference set for an AX component library: a prioritized brief or digest card, a drafted-action card with Approve gated on send/pay/sign/delete verbs, an async task-status message, and an artifact handoff view. Prototype a 'goal' delegation component that is distinct from a one-off task input, with a visible record of standing goals and saved notification preferences the user can edit, including the 'why' field. In design system docs, codify an action-risk taxonomy that maps verbs to approval requirements so every agent surface applies it consistently.

_Relevance 5/5: It is a concrete reference product for agentic UX patterns Parag designs: agent-initiated messaging, approval gates, goal delegation, preference memory and artifact handoff._

## Best moments

- [0:00](https://www.youtube.com/watch?v=GdhaI9s6Unc&t=0s): Framing of proactive agent and the filtered morning brief
- [0:31](https://www.youtube.com/watch?v=GdhaI9s6Unc&t=31s): Mismatch catch and the approval-before-send/pay/sign/delete policy
- [1:02](https://www.youtube.com/watch?v=GdhaI9s6Unc&t=62s): Voice-note delegation, cloud computer execution, artifact returned in Make tab
- [1:32](https://www.youtube.com/watch?v=GdhaI9s6Unc&t=92s): Teaching notification preferences with reasons, saved as notes
- [2:04](https://www.youtube.com/watch?v=GdhaI9s6Unc&t=124s): Goal vs task pro tip with examples
