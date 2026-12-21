---
title: Let ChatGPT take on the work you do often
channel: OpenAI
url: https://www.youtube.com/watch?v=UyZe41IiQzU
video_id: UyZe41IiQzU
published: '2026-12-15'
duration: '3:48'
topics:
- ux-for-ai
- agents
- mcp-tools
- infra-cost
relevance: 4
status: active
superseded_by: []
---

# Let ChatGPT take on the work you do often

[![Let ChatGPT take on the work you do often](../assets/thumbs/UyZe41IiQzU.webp)](https://www.youtube.com/watch?v=UyZe41IiQzU)

**OpenAI** · 2026-12-15 · 3:48 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=UyZe41IiQzU)

## Summary

A short OpenAI tutorial from the ChatGPT-at-work series showing how to turn repeated work into scheduled ChatGPT tasks. It demos a to-do list Page that refreshes every morning from email, Slack and calendar, a Monday onboarding deck refresh from connected apps, and a Friday HILL team update drafted from Notion, email and Slack with a review-before-posting step. The takeaway is that recurring delegation works best when you give examples and formats, set explicit completion rules, pick a notification channel, and manage everything from a Scheduled tab.

## Key insights

- Scheduled tasks are created in natural language from the conversation beside an artifact ("Every morning at 8:30...", "Do this every Monday at 9:00 a.m."), not through a form-based scheduler. The schedule attaches to the work just reviewed.
  - _Relies on:_ ChatGPT scheduled tasks; Page = editable document in ChatGPT, stored in a Space alongside slides and spreadsheets _(as of 2026-12-15)_
- The demo writes guardrails on autonomous state changes into the instruction itself: the to-do task may only check an item off "if you find confirmation it's done" and otherwise leaves it open. This is a reusable pattern for limiting what an agent can change without supervision.
- For outputs other people will see, the recommended pattern is a review gate: "Bring me a draft to review before we post it." The agent then writes to the shared Page only after the user approves.
  - _Relies on:_ HILL format: Highlights, Issues, Learnings, Lookahead _(as of 2026-12-15)_
- Grounding the agent in an existing example improves format fidelity. You give it the team's existing Page by pasting the link or @mentioning it in the composer, and point it at the data sources (Notion, email, Slack).
  - _Relies on:_ @mention in composer to reference Pages; Connected apps: Notion, Slack, email, calendar _(as of 2026-12-15)_
- The notification channel for results (Slack, Teams, email or in-chat) is set in conversation, and all recurring tasks can be viewed and edited in one Scheduled tab.
  - _Relies on:_ Notification channels: Slack, Teams, email, ChatGPT; Scheduled tab _(as of 2026-12-15)_
- The presenter turns reasoning up for multi-source recurring tasks so the model has more time to work through them.
  - _Relies on:_ Reasoning effort setting in ChatGPT _(as of 2026-12-15)_

## Tools, models & APIs mentioned

- **ChatGPT** (product)
- **ChatGPT Pages** (product)
- **ChatGPT Scheduled tasks** (product)
- **Slack** (product)
- **Notion** (product)
- **Microsoft Teams** (product)

## How this applies to AX / design systems

This is a ready-made pattern set for a 'recurring delegation' component family. It covers a schedule-from-conversation affordance, a completion-rule or guardrail field, a draft-review approval card before publishing, a notification-channel selector, and a central Scheduled-tasks management view. In an AI component library built with Lit, these could be specified as an approval-gate component plus a task-list or management component with status, next run and last result. For developer portals, the 'refresh the help center or internal wiki weekly' idea suggests an experiment: a scheduled agent that drafts doc updates from changelogs, with human review before publishing.

_Relevance 4/5: It is a concrete, shipping reference for recurring-delegation AX patterns: scheduling in conversation, human review gates, notification channel choice and a central place to manage tasks, all of which bear directly on how Parag designs agent supervision UI._

## Best moments

- [0:32](https://www.youtube.com/watch?v=UyZe41IiQzU&t=32s): Prompt that builds a structured to-do Page with priorities, due dates and a status dropdown
- [1:03](https://www.youtube.com/watch?v=UyZe41IiQzU&t=63s): Daily schedule with the rule to only check off items once there is confirmation they're done
- [2:06](https://www.youtube.com/watch?v=UyZe41IiQzU&t=126s): HILL update grounded in an existing Page via @mention and Notion sources
- [3:09](https://www.youtube.com/watch?v=UyZe41IiQzU&t=189s): Review-before-posting gate, notification channel choice and the Scheduled tab
