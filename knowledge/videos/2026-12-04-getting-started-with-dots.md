---
title: Getting started with dots
channel: OpenAI
url: https://www.youtube.com/watch?v=HyOg_PdrvGg
video_id: HyOg_PdrvGg
published: '2026-12-04'
duration: '5:16'
topics:
- agents
- ux-for-ai
- mcp-tools
- model-releases
- ai-security
relevance: 4
status: active
superseded_by: []
---

# Getting started with dots

[![Getting started with dots](../assets/thumbs/HyOg_PdrvGg.webp)](https://www.youtube.com/watch?v=HyOg_PdrvGg)

**OpenAI** · 2026-12-04 · 5:16 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=HyOg_PdrvGg)

## Summary

An OpenAI walkthrough introducing Dots, personal proactive assistants inside ChatGPT that keep working in the background between chats. It demos personalizing a Dot, connecting email and calendar with per-app approval rules, handing off long-running tasks (shoe replacement, apartment move, maintenance scheduling), proactive check-ins, voice calls, and purchases via ChatGPT wallet. The takeaway is that consumer agent UX is shifting from turn-based chat to delegated, long-running, proactive agents governed by permissions and approval gates.

## Key insights

- Dots break from turn-based chat in two ways: you hand off a task that runs over days or weeks, and the Dot reaches out on its own when something relevant changes, such as a price drop or a new product release.
  - _Relies on:_ Dots are part of ChatGPT; Tasks can run for days or weeks; Dot uses its own computer to browse the web in the background _(as of 2026-12-04)_
- Delegation is governed by per-app connection plus approval rules. Users review what the Dot can access before connecting an account, can change connections anytime, and can require confirmation before specific actions such as sending a drafted email.
  - _Relies on:_ Connectable apps shown: email and calendar; Approvals are configurable per connected app _(as of 2026-12-04)_
- Proactive check-ins are framed as actionable proposals rather than plain notifications. Examples include a drafted partial-refund email after a price drop, and suggested free calendar slots with an offer to draft a reply to a building manager.
- The Dot can complete purchases on supported sites if the user has added a card to ChatGPT wallet, which extends agent autonomy into payments.
  - _Relies on:_ ChatGPT wallet; Purchases only on supported sites _(as of 2026-12-04)_
- Users can also call their Dot by voice. In the demo it sent an email and created a 'tentative' calendar hold, saying it would update the event once maintenance confirmed. This is a pattern for showing provisional agent actions.
  - _Relies on:_ Voice calling to Dot; Tentative calendar event created by agent _(as of 2026-12-04)_
- Users can personalize a Dot's name and avatar (for example a crown accessory) to build a sense of ownership. The Dot is reachable on ChatGPT web, desktop and mobile, and in the US, Canada and Mexico via iMessage or RCS.
  - _Relies on:_ Available on web, desktop, mobile; iMessage/RCS access in U.S., Canada, Mexico _(as of 2026-12-04)_

## Tools, models & APIs mentioned

- **ChatGPT Dots** (product)
- **ChatGPT** (product)
- **ChatGPT wallet** (product)
- **iMessage** (product)
- **RCS** (protocol)

## How this applies to AX / design systems

Use Dots as a benchmark for an AX pattern library. Candidate components include a connector-permission review sheet, a per-app approval policy editor ('always ask before sending'), and a proactive check-in card that pairs a finding with a drafted action. The 'tentative' calendar hold suggests a provisional-action state token and badge for agent-created artifacts that are awaiting confirmation. In a developer portal, this framing could inform docs on long-running tasks and approval hooks for agent builders.

_Relevance 4/5: A concrete shipped reference for proactive, long-running agent delegation with connector permissions and approval rules, which maps directly onto Parag's AX patterns for supervision and trust._

## Best moments

- [0:30](https://www.youtube.com/watch?v=HyOg_PdrvGg&t=30s): Defines the two core differentiators: long-running handoff and proactive outreach
- [1:31](https://www.youtube.com/watch?v=HyOg_PdrvGg&t=91s): Setup: personalization, connecting apps, and configuring approvals
- [2:34](https://www.youtube.com/watch?v=HyOg_PdrvGg&t=154s): Proactive follow-up after weeks plus a wallet purchase
- [3:35](https://www.youtube.com/watch?v=HyOg_PdrvGg&t=215s): Proactive reminder with suggested calendar slots and a drafted reply
- [4:07](https://www.youtube.com/watch?v=HyOg_PdrvGg&t=247s): Voice call delegation and tentative calendar hold
