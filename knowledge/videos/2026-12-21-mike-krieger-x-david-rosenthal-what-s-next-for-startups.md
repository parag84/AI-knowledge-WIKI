---
title: 'Mike Krieger x David Rosenthal: What''s next for startups'
channel: Claude
url: https://www.youtube.com/watch?v=YacP2xlzrlY
video_id: YacP2xlzrlY
published: '2026-12-21'
duration: '24:27'
topics:
- startups-product
- ux-for-ai
- agents
- mcp-tools
- evals
relevance: 4
status: active
superseded_by: []
---

# Mike Krieger x David Rosenthal: What's next for startups

[![Mike Krieger x David Rosenthal: What's next for startups](../assets/thumbs/YacP2xlzrlY.webp)](https://www.youtube.com/watch?v=YacP2xlzrlY)

**Claude** · 2026-12-21 · 24:27 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=YacP2xlzrlY)

## Summary

A fireside chat at Claude Founder House where Acquired's David Rosenthal interviews Mike Krieger about his path from Instagram and Artifact to running Anthropic Labs. Krieger covers how Labs keeps urgency with two-week project reviews, where startup moats come from when building is cheap, what product taste means, and building for models six months ahead using scaffolding. He closes on malleable, disposable 'n-of-one' software generated on demand, where data and relationships persist while the interface layer becomes ephemeral.

## Key insights

- Anything personalized must also be useful before it has learned about the user; Artifact failed partly because people read only two or three articles on day one, too little signal compared with TikTok's roughly 30 videos.
  - _Relies on:_ Artifact median first-day reads ~2-3 articles; TikTok ~30 videos scrolled in first session _(as of 2026-12-21)_
- Anthropic Labs keeps urgency by sending every project to review every two weeks, often winding projects down. This avoids the 'retired engineers on the rooftop' labs anti-pattern.
  - _Relies on:_ Labs projects reviewed every two weeks; MCP, Claude Code, Claude Cowork and Skills cited as Labs outputs _(as of 2026-12-21)_
- Because building is cheap, teams risk shipping 'seasons 1 through 7' of features before validating the pilot. Krieger recommends earning each expansion through a tight feedback loop with a niche of real customers.
- To build for models six months ahead, ship today's capability with extra scaffolding, supervision and prompting, then remove the scaffolding as models improve. Computer use was kept in an evaluation harness from 2024 and each new model was tested until it was good enough to launch.
  - _Relies on:_ Computer use first built in 2024 _(as of 2026-12-21)_
- Taste is mostly editing. Each screen should have one obvious primary action, and 'if your product needs a tab to be successful, it shouldn't be a tab.'
  - _Relies on:_ Instagram avoided hamburger menus _(as of 2026-12-21)_
- Krieger has Claude generate n-of-one disposable software. For example, he built a one-email-at-a-time triage artifact on top of the Gmail MCP in about 5 minutes, and he asks Claude Code to create a dashboard suited to each goal-driven workflow. Data and relationships persist while the UI becomes malleable.
  - _Relies on:_ Gmail MCP used with Claude artifacts; Anthropic public API supports goal/outcome-style tasks _(as of 2026-12-21)_

## Tools, models & APIs mentioned

- **Claude** (model)
- **Claude 3 Opus** 3 (model)
- **GPT** 3.5 / 4 (model)
- **Claude Code** (product)
- **Claude Cowork** (product)
- **Model Context Protocol** (protocol)
- **Claude Skills** (product)
- **Computer use** (api)
- **Gmail MCP** (other)
- **Claude Artifacts** (product)
- **Greasemonkey** (other)
- **Artifact** (product)

## How this applies to AX / design systems

The 'disposable, n-of-one UI' idea is a signal for AI component libraries: agents compose throwaway dashboards from building blocks, so Lit components need tight token-driven theming and schemas an agent can assemble reliably. A concrete experiment is to give Claude Code a catalogue of your design-system web components and have it generate a per-workflow supervision dashboard, then check how far it drifts from your guidelines. The scaffolding-then-remove approach also suggests designing approval and supervision UI that can be dialled back as autonomy increases, rather than hard-coding it. The 'one primary action per screen' rule is a useful heuristic for agent approval cards.

_Relevance 4/5: The malleable/disposable UI idea, the agent-generated dashboard per workflow and the scaffolding-then-remove approach bear directly on agentic UX and intent-driven, generative interfaces, though much of the talk is founder narrative._

## Best moments

- [4:37](https://www.youtube.com/watch?v=YacP2xlzrlY&t=277s): Lesson that personalized products must work in their unpersonalized state
- [11:51](https://www.youtube.com/watch?v=YacP2xlzrlY&t=711s): The 'seasons 1-7 vs pilot episode' trap of over-building
- [17:02](https://www.youtube.com/watch?v=YacP2xlzrlY&t=1022s): Taste as editing: one action per screen, no hamburger menus
- [20:06](https://www.youtube.com/watch?v=YacP2xlzrlY&t=1206s): Computer use eval harness and building with scaffolding for future models
- [22:12](https://www.youtube.com/watch?v=YacP2xlzrlY&t=1332s): Malleable software demo: email triage artifact via Gmail MCP and per-workflow dashboards
