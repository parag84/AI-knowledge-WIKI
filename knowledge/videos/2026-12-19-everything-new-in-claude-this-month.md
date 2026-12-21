---
title: Everything new in Claude this month
channel: Claude
url: https://www.youtube.com/watch?v=KM40iaIkzPY
video_id: KM40iaIkzPY
published: '2026-12-19'
duration: '3:58'
topics:
- ux-for-ai
- model-releases
- mcp-tools
- coding-agents
- startups-product
- agents
relevance: 4
status: active
superseded_by: []
---

# Everything new in Claude this month

[![Everything new in Claude this month](../assets/thumbs/KM40iaIkzPY.webp)](https://www.youtube.com/watch?v=KM40iaIkzPY)

**Claude** · 2026-12-19 · 3:58 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=KM40iaIkzPY)

## Summary

A short monthly roundup from the Claude channel covering new Claude product features released in December. It demos prompt-generated Home Screen widgets that pull from connected apps, installing artifacts as desktop apps, an Explore gallery for remixing artifacts, themeable Claude Code sessions, and assorted updates (Apple Watch, Claude Duet GA, voice, QuickBooks, a public changelog). The main takeaway is that Claude is pushing generative, user-described UI out of the chat window into persistent surfaces like widgets, standalone apps and customizable workspaces.

## Key insights

- Claude can generate a Home Screen widget from a natural-language description, pull data from a connected app (e.g. email) after explicit permission, iterate via redesign prompts, and keep updating while the app is closed.
  - _Relies on:_ Widgets in beta on Pro, Max, and Ultra plans; Available for iPhone, iPad, and Android; Widgets read from connected apps once the user allows it _(as of 2026-12-19)_
- Artifacts can be promoted to standalone desktop apps via Share > 'Install as app', getting their own icon and window, and the installed app updates when the user asks Claude to change the artifact.
  - _Relies on:_ 'Install as app' in the Share menu; Beta on all plans in Claude desktop app for Mac and Windows _(as of 2026-12-19)_
- A new Explore page lets users browse artifacts others made and select 'Make my own' to remix them by describing changes, with company-scoped Explore pages for Team and Enterprise.
  - _Relies on:_ Explore public page not yet available in EU or UK; Per-company Explore pages in beta on Team and Enterprise plans _(as of 2026-12-19)_
- Claude Code's appearance in the desktop app is customized by prompting: in a local session in the Code tab, users ask Claude to set colors, light/dark mode, and a possibly animated backdrop behind the conversation.
  - _Relies on:_ Claude desktop app Code tab, local session; Backdrop can be animated _(as of 2026-12-19)_
- Claude Duet, an app where Claude messages the user first, exited research preview with no waitlist, signaling proactive, agent-initiated interaction as a shipped pattern.
  - _Relies on:_ Claude Duet out of research preview; Pro, Max, Ultra, and Team plans; More than 150 countries _(as of 2026-12-19)_
- Other updates: Claude on Apple Watch on every plan, redesigned iPhone app on iOS 26+, voice 'quick write' dictation in almost any desktop app plus live translation, and a QuickBooks integration in the US.
  - _Relies on:_ Apple Watch on every plan via iPhone app update; New iPhone look rolling out on iOS 26 or later; QuickBooks on all plans, US only; Public changelog at claude.com/changelog _(as of 2026-12-19)_

## Tools, models & APIs mentioned

- **Claude** (product)
- **Claude Code** (product)
- **Claude Duet** (product)
- **Claude artifacts** (product)
- **QuickBooks** (product)
- **Apple Watch** (product)

## How this applies to AX / design systems

The widget and 'Install as app' flows are reference patterns for intent-driven design: user describes an outcome, gets a first version, refines via prompt, then promotes it to a persistent surface—worth mapping as a lifecycle (draft → refine → pin/install) in an AX pattern library. The permission step before a widget reads a connected app is a model for consent/approval components. Prompt-based theming of Claude Code suggests exposing design tokens (color, mode, backdrop) as an agent-editable API, an experiment Parag could try with a Lit component library. 'Make my own' remixing from Explore is a strong pattern for developer portals: let users fork sample apps or snippets by describing changes.

_Relevance 4/5: Prompt-generated widgets, artifacts promoted to installable apps, and remix-from-gallery flows are concrete intent-driven and generative-UI patterns directly relevant to AX design, though the video is a feature tour without design depth._

## Best moments

- [0:00](https://www.youtube.com/watch?v=KM40iaIkzPY&t=0s): Overview of prompt-built widget, installed app, and themed Claude Code
- [0:30](https://www.youtube.com/watch?v=KM40iaIkzPY&t=30s): Widget reading a connected email app after permission, then redesign to a map
- [1:01](https://www.youtube.com/watch?v=KM40iaIkzPY&t=61s): Artifact gift planner installed as a desktop app via Share menu
- [1:31](https://www.youtube.com/watch?v=KM40iaIkzPY&t=91s): Explore page and 'Make my own' remix flow
- [2:03](https://www.youtube.com/watch?v=KM40iaIkzPY&t=123s): Theming Claude Code by prompting colors, mode, and animated backdrop
