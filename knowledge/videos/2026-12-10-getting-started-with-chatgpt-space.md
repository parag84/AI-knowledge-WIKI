---
title: Getting started with ChatGPT Space
channel: OpenAI
url: https://www.youtube.com/watch?v=2JThQ9PPw7s
video_id: 2JThQ9PPw7s
published: '2026-12-10'
duration: '3:27'
topics:
- ux-for-ai
- agents
- startups-product
- mcp-tools
- agent-memory
relevance: 4
status: active
superseded_by: []
---

# Getting started with ChatGPT Space

[![Getting started with ChatGPT Space](../assets/thumbs/2JThQ9PPw7s.webp)](https://www.youtube.com/watch?v=2JThQ9PPw7s)

**OpenAI** · 2026-12-10 · 3:27 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=2JThQ9PPw7s)

## Summary

A short OpenAI product walkthrough introducing ChatGPT Space, a workspace for creating, organizing and sharing pages, slides, websites, images and files made with ChatGPT. It demos creating a page from scratch or from an existing chat, having ChatGPT draft and edit it as an in-document co-worker, sharing with edit access, comment-driven AI requests, and keeping the page updated via connected apps like email. The takeaway is that ChatGPT is shifting from chat-only output to persistent, collaborative, agent-maintained artifacts.

## Key insights

- Space turns chat output into persistent artifacts: users can create a page from scratch, from a template, or by asking in an existing conversation to 'turn this into a page'. That establishes chat-to-artifact promotion as a core interaction pattern.
  - _Relies on:_ ChatGPT Space supports pages, slides, websites, images and other files; Pages can start from a template, from scratch, or from an existing chat _(as of 2026-12-10)_
- Collaborators with edit access can select text and leave a comment that addresses ChatGPT, for example asking whether a restaurant offers vegan options. That makes inline comments a delegation surface for the agent.
  - _Relies on:_ Sharing is done by adding the collaborator's ChatGPT email and granting edit access; Selected-text comments can direct requests to ChatGPT _(as of 2026-12-10)_
- Pages can be kept up to date automatically by asking ChatGPT to pull data from connected apps, such as reading email to add new reservations with dates, times and locations into an itinerary.
  - _Relies on:_ Connected apps such as email are used to update page content _(as of 2026-12-10)_
- ChatGPT can take actions from inside the page, such as booking reservations and linking the times back into the document. This blends a document surface with agent actions.
  - _Relies on:_ Booking reservations is demoed as an action from the page _(as of 2026-12-10)_
- Page drafting uses the user's memory of past conversations ('use what you know about me') to personalize the first draft, which shifts authorship toward an intent-first prompt.

## Tools, models & APIs mentioned

- **ChatGPT Space** (product)
- **ChatGPT** (product)

## How this applies to AX / design systems

The selected-text-comment-to-agent pattern is a strong candidate for a Lit component in an AI component library: an annotation popover that routes to an agent and shows its status and reply inline. Chat-to-artifact promotion ('turn this into a page') could inform how a developer portal lets users turn a doc Q&A session into a shareable guide or runbook. The auto-update-from-connected-apps behavior raises AX questions about provenance and approval, such as showing which content was agent-inserted and from which source, and whether edits need confirmation. Those are worth prototyping as design-system tokens and badges.

_Relevance 4/5: It shows a major vendor's pattern for moving from chat to persistent, co-edited, agent-maintained documents, which bears directly on AX and AI component design (comment-to-agent, chat-to-artifact, live-updating pages)._

## Best moments

- [0:31](https://www.youtube.com/watch?v=2JThQ9PPw7s&t=31s): Framing of ChatGPT as a co-worker inside the document
- [1:34](https://www.youtube.com/watch?v=2JThQ9PPw7s&t=94s): Intent-first prompt drafts a personalized page using memory
- [2:04](https://www.youtube.com/watch?v=2JThQ9PPw7s&t=124s): Converting an existing chat into a shareable page
- [2:35](https://www.youtube.com/watch?v=2JThQ9PPw7s&t=155s): Comment-to-ChatGPT requests, in-page bookings and auto-updating from email
