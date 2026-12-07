---
title: Build your first Site | Getting Started with ChatGPT Sites · Ep. 1
channel: OpenAI
url: https://www.youtube.com/watch?v=tivikEpFTIY
video_id: tivikEpFTIY
published: '2026-12-04'
duration: '3:40'
topics:
- ux-for-ai
- startups-product
- agents
relevance: 3
status: active
superseded_by: []
---

# Build your first Site | Getting Started with ChatGPT Sites · Ep. 1

[![Build your first Site | Getting Started with ChatGPT Sites · Ep. 1](../assets/thumbs/tivikEpFTIY.webp)](https://www.youtube.com/watch?v=tivikEpFTIY)

**OpenAI** · 2026-12-04 · 3:40 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=tivikEpFTIY)

## Summary

A short OpenAI tutorial (episode 1 of a series) introducing ChatGPT Sites, a feature for building and publishing websites and apps by describing them to ChatGPT. Gabriel builds a running-training app by dictating a prompt, asking ChatGPT for clarifying questions, requesting three layout mockups to mix and match, then refining the result with an Annotate tool before publishing. The takeaway is that non-developers can co-design small shared apps conversationally, and the prompting tactics (clarify first, compare layouts, annotate in place) are the core workflow.

## Key insights

- Adding a line asking ChatGPT to pose clarifying questions before building helps turn a fuzzy idea into a sharper spec through back-and-forth collaboration.
  - _Relies on:_ ChatGPT Sites; Prompt line: 'Can you ask me some clarifying questions so we can sharpen the idea together?' _(as of 2026-12-04)_
- Asking ChatGPT to 'show me three different layouts before you start building' produces mockups the user can compare and combine, such as merging the first and second, before code is generated.
  - _Relies on:_ ChatGPT Sites generates three layout mockups on request _(as of 2026-12-04)_
- The ChatGPT desktop app lets users select a specific part of a message and reply to it directly, which makes working through a list of clarifying questions easier.
  - _Relies on:_ ChatGPT desktop app: select-and-reply to part of a message _(as of 2026-12-04)_
- Sites has an Annotate mode where the user clicks a region of the generated site and leaves a comment describing the change. This is a spatial feedback pattern rather than a purely chat-based one.
  - _Relies on:_ ChatGPT Sites 'Annotate' feature _(as of 2026-12-04)_
- Published Sites can be used on a phone and shared with others. Upcoming episodes will cover access control via Sign in with ChatGPT, database and file storage, and embedding OpenAI models such as image generation, voice translation and agents.
  - _Relies on:_ Sign in with ChatGPT; Sites support database and file storage; Series of 5 episodes _(as of 2026-12-04)_

## Tools, models & APIs mentioned

- **ChatGPT Sites** (product)
- **ChatGPT desktop app** (product)
- **Sign in with ChatGPT** (api)

## How this applies to AX / design systems

The 'clarify, then show three layouts, then annotate in place' loop is a reusable AX pattern for delegating generative work. Parag could prototype it as components: a clarifying-question card with per-question reply, an option-comparison/merge picker, and an on-canvas annotation overlay. The select-part-of-message-and-reply interaction is worth adding to an AI chat component library as a quoted-reply primitive. For developer portals, the design-request-intake dashboard example suggests a quick internal experiment for design-system contribution requests.

_Relevance 3/5: It shows concrete intent-driven, delegate-and-refine interaction patterns (clarifying questions, layout options, in-place annotation) relevant to AX, but it is a consumer product tutorial and not about design systems or developer portals._

## Best moments

- [0:49](https://www.youtube.com/watch?v=tivikEpFTIY&t=49s): The prompt line asking for clarifying questions to sharpen a fuzzy idea
- [1:03](https://www.youtube.com/watch?v=tivikEpFTIY&t=63s): Requesting three layouts before building
- [1:34](https://www.youtube.com/watch?v=tivikEpFTIY&t=94s): Selective reply to questions, combining mockups, and the Annotate feature on the built site
- [2:34](https://www.youtube.com/watch?v=tivikEpFTIY&t=154s): Design-team request-intake form and dashboard example
- [3:07](https://www.youtube.com/watch?v=tivikEpFTIY&t=187s): Preview of under-the-hood topics: Sign in with ChatGPT, database and file storage
