---
title: Give your AI agent short-term memory (no code)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=Nuo7Igdg3A0
video_id: Nuo7Igdg3A0
published: '2026-12-01'
duration: '12:35'
topics:
- agent-memory
- agents
- ux-for-ai
- coding-agents
- infra-cost
relevance: 3
status: active
superseded_by: []
---

# Give your AI agent short-term memory (no code)

[![Give your AI agent short-term memory (no code)](../assets/thumbs/Nuo7Igdg3A0.webp)](https://www.youtube.com/watch?v=Nuo7Igdg3A0)

**Google Cloud Tech** · 2026-12-01 · 12:35 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=Nuo7Igdg3A0)

## Summary

A Google Cloud Tech 'Build It!' episode where Devin Chasanoff uses Gemini in Google Antigravity to diagnose why his personal-trainer agent app forgets what was just said, without writing code. Through a 'post build interrogation' conversation he discovers the app sends only the latest message plus weekly plan, staged proposal and a three-tier memory store, but no chat history, and that the 'reset' button only clears the screen. The takeaway: model requests are stateless, so short-term memory must be explicitly designed (e.g., a recent window of 10–15 turns plus current date/time zone), and unspecified parts of a spec get filled in by the AI in ways you may not want.

## Key insights

- Model requests are stateless; perceived chat memory comes from resending conversation history with every prompt, so an app agent won't have continuity unless the server explicitly includes prior turns.
  - _Relies on:_ Gemini _(as of 2026-12-01)_
- The app's context per request was: latest message, current weekly plan, a staged proposal, and a three-tier (short/medium/permanent) living memory — but no chat history, which caused 'short-term amnesia' on follow-ups like 'change that back'.
  - _Relies on:_ three tier memory architecture _(as of 2026-12-01)_
- Gemini recommended a recent window of the last 10–15 turns within the current week as the sweet spot for short-term memory, rather than the full week or full history.
  - _Relies on:_ 10 to 15 messages (turns); conversations stored per week _(as of 2026-12-01)_
- A UI 'reset/clear chat' button that only clears the screen without affecting what the agent sees creates a mismatch between user mental model and agent state; interrogate what such controls actually do.
- Agents confused about 'today' or 'tomorrow' should be passed the current date and the user's time zone explicitly, since server time zone (e.g., cloud server) can mislead scheduling.
- The 'post build interrogation method': after building with an AI coding agent, question it about the architecture, then save fixes as plan artifacts and an ongoing issues list in the workspace instead of fixing immediately, preserving context for later.
  - _Relies on:_ Google Antigravity artifacts _(as of 2026-12-01)_

## Tools, models & APIs mentioned

- **Gemini** (model)
- **Google Antigravity** (product)
- **Google Cloud** (product)

## How this applies to AX / design systems

For AX, the reset-button finding is a concrete pattern: clear/reset controls in an AI chat component should honestly reflect what context the agent retains, e.g., a 'Start new conversation' that truly drops history versus 'Clear view', with a visible memory/context indicator. In an AI component library, consider a context inspector or 'what the agent sees' disclosure listing history window, stored memories and injected state like date/time zone. A developer portal guide could document stateless requests and recommended history windows (10–15 turns) as a best-practice page.

_Relevance 3/5: Useful conceptual background on how chat continuity and context assembly work, which informs AX design of memory controls like reset/clear, but it is a beginner, no-code walkthrough with little design-system or component depth._

## Best moments

- [3:04](https://www.youtube.com/watch?v=Nuo7Igdg3A0&t=184s): Discovery that the reset button only clears the screen.
- [4:05](https://www.youtube.com/watch?v=Nuo7Igdg3A0&t=245s): Explanation of statelessness and conversation history as context.
- [5:38](https://www.youtube.com/watch?v=Nuo7Igdg3A0&t=338s): Breakdown of what actually gets sent to the model per request.
- [8:47](https://www.youtube.com/watch?v=Nuo7Igdg3A0&t=527s): Recommendation of 10–15 turn recent window and saving a plan artifact.
- [10:55](https://www.youtube.com/watch?v=Nuo7Igdg3A0&t=655s): Date/time zone confusion and fix by passing current date and time zone.
