---
title: Fix unpredictable AI agent responses (no code)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=PZcC-7r2RIg
video_id: PZcC-7r2RIg
published: '2026-12-09'
duration: '7:09'
topics:
- ux-for-ai
- agents
- coding-agents
- mcp-tools
relevance: 4
status: active
superseded_by: []
---

# Fix unpredictable AI agent responses (no code)

[![Fix unpredictable AI agent responses (no code)](../assets/thumbs/PZcC-7r2RIg.webp)](https://www.youtube.com/watch?v=PZcC-7r2RIg)

**Google Cloud Tech** · 2026-12-09 · 7:09 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=PZcC-7r2RIg)

## Summary

A short Google Cloud Tech 'Build It' episode where Devin debugs an AI personal-trainer app in which asking to swap two days in a weekly plan returns a single-day card instead of a full week card. Using a 'post-build interrogation' session with Gemini in Google Antigravity, he builds a mental model of the server: a single endpoint where the agent guesses the response format, and weighs dedicated endpoints versus server-side routing to add determinism. The takeaway is that when the UI already declares intent (e.g., an attached week card via 'Modify Week'), the system should route deterministically rather than let the agent infer the output shape.

## Key insights

- When a user triggers an explicit UI action that attaches context (clicking 'Modify Week' adds a week-card chip), the response format should be fixed, with a week card every time. Only free-form prompts without attached context should leave format selection to the agent.
- A single 'talk to coach' endpoint where the model decides both the action and the response structure produced format bugs on edge cases. Swapping Thursday and Friday returned a single Thursday day card instead of a full week.
- There are two ways to add determinism. One is dedicated endpoints per modification type (daily vs. weekly). The other is a server-side routing mechanism in front of the agent; Gemini argued routing was the better option, and the author chose it.
  - _Relies on:_ Option 1: dedicated endpoints for daily and weekly modifications; Option 2: server-side routing (chosen) _(as of 2026-12-09)_
- A 'post-build interrogation' means questioning the coding agent about your app's architecture to build your own mental model. It only works if you read critically, question assumptions and probe gaps rather than accepting answers as given.
  - _Relies on:_ Performed with Gemini in Google Antigravity _(as of 2026-12-09)_
- The app's agentic UI pattern includes context chips showing what is being edited, suggested-action chips (e.g., 'swap an exercise', 'lower intensity'), a preview, and a proposed-plan card with modify or accept actions. Plain questions return text only, with no update card.

## Tools, models & APIs mentioned

- **Google Antigravity** (product)
- **Gemini** (model)

## How this applies to AX / design systems

In an AI component library, treat attached-context chips as typed intent signals: a 'week' or 'day' chip should map to a declared response schema and a matching card component, so the agent never has to guess the output shape. Document this contract on a developer portal page such as 'Intent-scoped responses': UI action → route → schema → component. One experiment is to add a `response-type` attribute on Lit chat-input and context-chip components that the backend router consumes. The proposed-plan card with modify and accept actions is also a good reference for approval UI.

_Relevance 4/5: It directly illustrates an AX pattern Parag designs for: attached context chips and explicit UI actions should deterministically drive the shape of agent responses such as day or week cards versus plain text._

## Best moments

- [1:00](https://www.youtube.com/watch?v=PZcC-7r2RIg&t=60s): Demo of context chips, suggestion chips, preview and the propose/accept flow
- [2:31](https://www.youtube.com/watch?v=PZcC-7r2RIg&t=151s): The bug: a week swap returns only a day card
- [4:10](https://www.youtube.com/watch?v=PZcC-7r2RIg&t=250s): Argument that attached context should make the response format deterministic
- [5:13](https://www.youtube.com/watch?v=PZcC-7r2RIg&t=313s): Dedicated endpoints vs server-side routing trade-off
