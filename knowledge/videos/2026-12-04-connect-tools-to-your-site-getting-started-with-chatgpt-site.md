---
title: Connect tools to your Site | Getting Started with ChatGPT Sites · Ep. 3
channel: OpenAI
url: https://www.youtube.com/watch?v=Y0TCFh57s2A
video_id: Y0TCFh57s2A
published: '2026-12-04'
duration: '3:16'
topics:
- mcp-tools
- ux-for-ai
- agents
- ai-security
relevance: 4
status: active
superseded_by: []
---

# Connect tools to your Site | Getting Started with ChatGPT Sites · Ep. 3

[![Connect tools to your Site | Getting Started with ChatGPT Sites · Ep. 3](../assets/thumbs/Y0TCFh57s2A.webp)](https://www.youtube.com/watch?v=Y0TCFh57s2A)

**OpenAI** · 2026-12-04 · 3:16 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=Y0TCFh57s2A)

## Summary

This short OpenAI tutorial (Ep. 3 of Getting Started with ChatGPT Sites) explains how Sites use ChatGPT plugins to connect to external tools. It demos a builder-side dashboard that pulls Stripe, HubSpot and Linear data using the builder's own connections and is refreshed by a scheduled task, then a visitor-side flow where a site visitor connects their own Slack account and reviews a message before posting. The main takeaway is the distinction between builder-identity connections, where viewers see data but not the underlying accounts, and visitor-identity connections, where the Site acts on the user's behalf with explicit permission and review.

## Key insights

- ChatGPT Sites use plugins in two modes: at build time with the builder's own connected accounts, and at visit time with the visitor's own connected accounts. Designers should make clear in the UI whose identity each action uses.
  - _Relies on:_ ChatGPT Sites; plugins directory with thousands of plugins _(as of 2026-12-04)_
- When a builder shares a dashboard built from their connections, viewers see only the data the builder chose to put on the Site. Sharing does not give them access to the underlying Stripe, HubSpot or Linear accounts.
  - _Relies on:_ Stripe; HubSpot; Linear _(as of 2026-12-04)_
- A dashboard Site can be kept fresh with a scheduled task created in natural language (for example, "every morning at 9 a.m."). The user reviews and accepts the automation, and can later edit its prompt or timing from a sidebar list of scheduled tasks.
  - _Relies on:_ scheduled tasks; sidebar list of scheduled tasks _(as of 2026-12-04)_
- Visitor-side actions need a separate permission grant beyond signing in to ChatGPT: the visitor explicitly allows the Site to use their ChatGPT Slack connection. In the Slack demo, the visitor reviews the drafted message before it is posted, which is a human-in-the-loop approval pattern.
  - _Relies on:_ Slack plugin; per-site permission separate from ChatGPT sign-in _(as of 2026-12-04)_
- If no suitable plugin exists for a tool, the video suggests using computer use so that Codex or ChatGPT can still gather the data when building or updating a Site.
  - _Relies on:_ computer use; Codex _(as of 2026-12-04)_
- Sites can trigger actions in the visitor's tools, such as a button that creates Gmail drafts from a template the visitor built. Creating drafts rather than sending keeps the final send step with the user.
  - _Relies on:_ Gmail plugin _(as of 2026-12-04)_

## Tools, models & APIs mentioned

- **ChatGPT Sites** (product)
- **ChatGPT plugins** (other)
- **Stripe** (product)
- **HubSpot** (product)
- **Linear** (product)
- **Slack** (product)
- **Gmail** (product)
- **Google Drive** (product)
- **Microsoft Teams** (product)
- **Codex** (product)
- **computer use** (other)

## How this applies to AX / design systems

The builder-identity versus visitor-identity split maps directly to a connection or permission component for an AI component library: a consent card that names the account, the scope and the acting identity. The review-before-post Slack step is a reference pattern for a tool-call approval UI. The scheduled-task review-and-accept flow and the sidebar list of tasks suggest patterns for supervising recurring agent automations. A developer portal could document these two identity modes on a 'whose credentials does this use' page.

_Relevance 4/5: The builder-versus-visitor identity model, the per-site permission grant and the review-before-post step are concrete delegation and trust patterns Parag can adapt for agentic UX and AI component libraries._

## Best moments

- [0:32](https://www.youtube.com/watch?v=Y0TCFh57s2A&t=32s): Introduces the two modes, builder-time and visit-time plugin use
- [1:03](https://www.youtube.com/watch?v=Y0TCFh57s2A&t=63s): Shared dashboard: viewers see the data without getting access to the underlying accounts
- [1:36](https://www.youtube.com/watch?v=Y0TCFh57s2A&t=96s): Scheduled task flow with review, accept and the sidebar task list
- [2:07](https://www.youtube.com/watch?v=Y0TCFh57s2A&t=127s): Visitor connects their own Slack account and reviews the message before posting
- [2:37](https://www.youtube.com/watch?v=Y0TCFh57s2A&t=157s): Gmail drafts created from a template, plus the three-part recap
