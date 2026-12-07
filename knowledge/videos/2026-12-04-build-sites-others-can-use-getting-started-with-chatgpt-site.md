---
title: Build Sites others can use | Getting Started with ChatGPT Sites · Ep. 2
channel: OpenAI
url: https://www.youtube.com/watch?v=la8wDFOcAbM
video_id: la8wDFOcAbM
published: '2026-12-04'
duration: '3:27'
topics:
- startups-product
- ux-for-ai
- ai-security
- infra-cost
relevance: 3
status: active
superseded_by: []
---

# Build Sites others can use | Getting Started with ChatGPT Sites · Ep. 2

[![Build Sites others can use | Getting Started with ChatGPT Sites · Ep. 2](../assets/thumbs/la8wDFOcAbM.webp)](https://www.youtube.com/watch?v=la8wDFOcAbM)

**OpenAI** · 2026-12-04 · 3:27 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=la8wDFOcAbM)

## Summary

A short OpenAI tutorial (episode 2 of Getting Started with ChatGPT Sites) showing how to build Sites that other people can use, not just the creator. Gabriel demos a real-time two-player game, a family meal planner with a shared shopping list, and a design-request intake form with a team dashboard, then explains the built-in database, file storage, Sign in with ChatGPT, analytics, custom URLs and secrets. The takeaway is that ChatGPT Sites now bundles persistence, identity and plan-dependent sharing controls (private/public with allowlists or passcodes on personal plans, viewer/editor roles on Business and Enterprise) so non-developers can ship multi-user apps.

## Key insights

- ChatGPT Sites include a built-in database, described as a set of spreadsheets for structured data, plus file storage, and the creator can inspect that data from the ChatGPT Sites tab. Multi-user state therefore needs no external backend, and the demo shows changes syncing across devices and sessions, sometimes in real time.
  - _Relies on:_ ChatGPT Sites provides a database and file storage; Database is inspectable via the ChatGPT Sites tab; Demo: two-player game synced across incognito sessions; shopping list synced phone to laptop _(as of 2026-12-04)_
- Sign in with ChatGPT gives a Site the user's identity and email when available. Creators can use it to prefill forms or to gate access by checking the email against an allowlist, as the family meal planner does.
  - _Relies on:_ Sign in with ChatGPT button returns the user's name and email when available; Email allowlisting is implemented as a rule on a public Site _(as of 2026-12-04)_
- On personal plans (Plus, Pro) a Site is either private or public. Public Sites can still be protected with app-level rules such as an email allowlist or a simple passcode stored as an environment variable or secret, and a changed secret takes effect after you redeploy.
  - _Relies on:_ Personal plans: Plus and Pro; Sharing options: private or public; Passcode stored as environment variable/secret in Sites tab; changing it requires redeploy _(as of 2026-12-04)_
- On Business and Enterprise plans, sharing works like other workplace tools. Specific workspace members can be granted viewer or editor roles on a Site.
  - _Relies on:_ Business and Enterprise plans support workspace members as viewers or editors _(as of 2026-12-04)_
- Creators get per-Site analytics and custom URLs, and the analytics show which pages people find most useful.
  - _Relies on:_ ChatGPT Sites offers analytics and custom URLs _(as of 2026-12-04)_

## Tools, models & APIs mentioned

- **ChatGPT Sites** (product)
- **Sign in with ChatGPT** (api)
- **ChatGPT Plus** (product)
- **ChatGPT Pro** (product)
- **ChatGPT Business** (product)
- **ChatGPT Enterprise** (product)

## How this applies to AX / design systems

The design-request intake form plus team dashboard is a quick prototype pattern Parag's design-system team could try for component requests or governance intake without engineering help. The sharing model is a useful reference for permission and sharing UI in AI-built artifacts: private versus public, allowlist or passcode, and viewer versus editor roles. For developer portals, Sign in with ChatGPT is an identity pattern worth noting for docs on 'who can use what you generated'.

_Relevance 3/5: Useful background on a prompt-to-app platform whose sharing, identity and permission patterns are close to his work, but it doesn't directly change AX or design-system work._

## Best moments

- [0:00](https://www.youtube.com/watch?v=la8wDFOcAbM&t=0s): Real-time multiplayer game synced between two browser sessions
- [0:40](https://www.youtube.com/watch?v=la8wDFOcAbM&t=40s): Design-request form feeding a consolidated team dashboard, a relevant use case for design teams
- [0:57](https://www.youtube.com/watch?v=la8wDFOcAbM&t=57s): Built-in database and file storage, including inspecting the data
- [1:31](https://www.youtube.com/watch?v=la8wDFOcAbM&t=91s): Sign in with ChatGPT used for identity and email-based access rules
- [2:37](https://www.youtube.com/watch?v=la8wDFOcAbM&t=157s): Passcode as a secret, plus workspace viewer and editor roles
