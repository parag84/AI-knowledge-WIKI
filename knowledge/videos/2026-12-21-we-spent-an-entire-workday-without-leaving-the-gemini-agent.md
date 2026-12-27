---
title: We spent an entire workday without leaving the Gemini agent
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=_1PG1s-ZGVM
video_id: _1PG1s-ZGVM
published: '2026-12-21'
duration: '22:39'
topics:
- agents
- ux-for-ai
- mcp-tools
- ai-security
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# We spent an entire workday without leaving the Gemini agent

[![We spent an entire workday without leaving the Gemini agent](../assets/thumbs/_1PG1s-ZGVM.webp)](https://www.youtube.com/watch?v=_1PG1s-ZGVM)

**Google Cloud Tech** · 2026-12-21 · 22:39 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=_1PG1s-ZGVM)

## Summary

A Google Cloud Tech challenge video where Luke Schlangen and Mollie Pettit try to spend a full workday inside the Gemini agent for business, timing every second spent outside it. They demo email and chat triage, embedded Docs editing, a recurring 30-minute focus-time notification agent, a spreadsheet-auditing workflow with a dry run, script drafting from past docs, and a video-to-shorts skill, while Luke fails to embed Google Meet inside Gemini. The takeaway is that a single agent surface with workspace integrations can absorb most routine knowledge work, but real-time apps like Meet stay outside, and hard constraints reveal how much delegation is possible.

## Key insights

- Gemini for business lets users draft an email, review it in the chat, then send and snooze it without opening Gmail. The draft-review-then-send step is a concrete human-in-the-loop approval pattern for outbound actions.
  - _Relies on:_ Gemini for business sends and snoozes Gmail from within the chat; Draft is reviewed before sending _(as of 2026-12-21)_
- A dedicated Gemini chat was set to check email and chat every 30 minutes and surface only urgent items. This works as a 'focus time' interruption filter that lets the user stop monitoring inboxes.
  - _Relies on:_ Check interval: every 30 minutes; Named 'focus time' _(as of 2026-12-21)_
- For a scheduled spreadsheet-audit workflow, Mollie ran a dry-run audit on real data before locking rules and schedule, and every alert is prefixed with a bot emoji to mark it as automated. Both are trust patterns worth copying: preview on real data, plus clear attribution of agent-authored messages.
  - _Relies on:_ Workflow checks planning tracker 1 and 2 weeks before filming; Dry run on the 2026 tab; Alerts prefixed with bot emoji 'automated via Gemini' _(as of 2026-12-21)_
- Google Docs can be embedded and edited directly inside the Gemini interface. The chat surface becomes a host for full artifacts rather than links out to other apps.
  - _Relies on:_ Google Docs embedded and editable within Gemini _(as of 2026-12-21)_
- Gemini for Workspace connects to Slack, Microsoft 365, Jira, Salesforce, ServiceNow and custom MCP connectors, so the agent-hub pattern isn't limited to Google tools.
  - _Relies on:_ Connectors: Slack, Microsoft 365, Jira, Salesforce, ServiceNow, custom MCP connectors _(as of 2026-12-21)_
- Google Meet blocks being embedded in other pages, including Gemini's preview, and has no supported public embed method. Real-time communication remains a hard boundary for 'stay in the agent' workflows.
  - _Relies on:_ Google Meet blocks iframe embedding; No public supported embed method _(as of 2026-12-21)_
- Gemini inferred an existing intro and closing style and brainstorm guidelines from prior docs without being told which docs to use. Mollie also created a reusable video-to-shorts 'skill' that produced acceptable first-pass clips with no iteration.
  - _Relies on:_ Skills feature in Gemini for business; Video-to-shorts skill _(as of 2026-12-21)_

## Tools, models & APIs mentioned

- **Gemini for business** (product)
- **Gemini for Google Workspace** (product)
- **Google Meet** (product)
- **Google Docs** (product)
- **Gmail** (product)
- **Google Chat** (product)
- **Model Context Protocol** (protocol)
- **Slack** (product)
- **Jira** (product)

## How this applies to AX / design systems

Several patterns map straight onto AI component library work. These include a review-before-send approval card for outbound actions, a dry-run preview component for scheduled workflows, and an 'automated by agent' attribution badge for agent-authored messages. The 30-minute focus-time digest suggests an interruption-policy setting pattern, where users decide what counts as urgent, for AX notification design. The embedded-Doc-in-chat pattern argues for artifact panel components in the library that host full editors next to the conversation.

_Relevance 3/5: A product demo of agentic delegation patterns (dry runs, review-before-send, interruption filtering, embedded artifacts) that informs AX design, though it offers no design-system or developer-portal specifics._

## Best moments

- [2:39](https://www.youtube.com/watch?v=_1PG1s-ZGVM&t=159s): Draft-review-send email flow inside Gemini
- [6:13](https://www.youtube.com/watch?v=_1PG1s-ZGVM&t=373s): Setting up the focus-time agent that checks every 30 minutes and filters urgency
- [7:53](https://www.youtube.com/watch?v=_1PG1s-ZGVM&t=473s): Workflow building with dry-run audit and bot-emoji attribution
- [12:02](https://www.youtube.com/watch?v=_1PG1s-ZGVM&t=722s): Creating a video-to-shorts skill
- [14:05](https://www.youtube.com/watch?v=_1PG1s-ZGVM&t=845s): Attempt to embed Google Meet and why it's blocked
