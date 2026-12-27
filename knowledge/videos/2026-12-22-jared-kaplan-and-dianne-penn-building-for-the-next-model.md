---
title: 'Jared Kaplan and Dianne Penn: Building for the next model'
channel: Claude
url: https://www.youtube.com/watch?v=pApih-JI1hE
video_id: pApih-JI1hE
published: '2026-12-22'
duration: '24:03'
topics:
- agents
- ux-for-ai
- startups-product
- evals
- model-releases
- mcp-tools
relevance: 4
status: active
superseded_by: []
---

# Jared Kaplan and Dianne Penn: Building for the next model

[![Jared Kaplan and Dianne Penn: Building for the next model](../assets/thumbs/pApih-JI1hE.webp)](https://www.youtube.com/watch?v=pApih-JI1hE)

**Claude** · 2026-12-22 · 24:03 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=pApih-JI1hE)

## Summary

A fireside chat at Claude Founder House (October 2026) where Anthropic's Jared Kaplan (Chief Science Officer) and Dianne Penn (research product) discuss how founders should build for the next Claude model, moderated by Anu Bharadwaj of ICONIQ. They argue for prototyping with the most capable models about three to six months ahead and treating features that are inconsistent today as bets on the next model. They also urge teams to read agent transcripts ("sweating the tokens") rather than over-polishing UI for agents whose behavior will change in a few months, and to validate ideas through cheap time-boxed prototypes and evals.

## Key insights

- Build roughly three to six months ahead of current model capability. If a prototype works only inconsistently today, treat that as a signal it may work well after the next model release, not as a reason to drop it.
  - _Relies on:_ Kaplan suggests ~3 months ahead; Penn's team uses 3–6 months as a gauge; Teams overestimate weekly/monthly jumps and underestimate yearly jumps _(as of 2026-12-22)_
- Anthropic considers pixel polish overvalued for agent products. The higher-ROI work is 'sweating the tokens': reading user and agent transcripts to understand human–agent flows, because a perfect UI may be obsolete when agent behavior changes in 2–3 months.
- Penn says user experience combines tokens and pixels, and teams should stop orienting mainly around static surfaces like onboarding flows. AI products are increasingly dynamic and need UI that adapts to them.
- Research-to-product at Anthropic is iterative, not a one-way handoff. Computer use was tried and failed on Claude 3, began working around 3.5 new/3.6, shipped to the API first for developers, and reached full app form 6+ months later. Who you ship to depends on how reliable the capability is for that user group.
  - _Relies on:_ Computer use shipped on API fall 2024; Tried with Claude 3 series, worked with Claude 3.5 new / 3.6; ~6 months research collaboration before API launch _(as of 2026-12-22)_
- Anthropic Labs validates ideas by prototyping before writing vision docs, often with a two-hour time-boxed test checked by a few users. Teams hit a keep-or-kill decision point on prototypes every two weeks.
  - _Relies on:_ 2-hour time-box for prototype tests; 2-week decision cycle in Anthropic Labs _(as of 2026-12-22)_
- Skills came out of a failed first attempt at Cowork, which aimed to make Claude Code usable for non-coders. The team built skills first to bridge user inputs to good outcomes, then returned to Cowork about nine months later.
  - _Relies on:_ Claude skills preceded Cowork by ~9 months; Cowork goal: Claude Code for non-coders _(as of 2026-12-22)_
- Inside Anthropic, Claude use is multiplayer and public: threads in Claude tag let people see and join each other's sessions. Claude instances also communicate behind the scenes, for example flagging a bug in another person's code.
  - _Relies on:_ Claude tag used internally for multiplayer threads _(as of 2026-12-22)_

## Tools, models & APIs mentioned

- **Claude Opus** 5.5 (model)
- **Claude Haiku** 5.5 (model)
- **Claude Code** (product)
- **Claude Design** (product)
- **Claude Cowork** (product)
- **Claude Skills** (framework)
- **Model Context Protocol (MCP)** (protocol)
- **Claude computer use** (api)
- **Claude tag** (product)
- **Amazon Bedrock** (product)

## How this applies to AX / design systems

Make transcript review a standing design-system ritual. Read agent traces to define which states AI components must represent, such as tool calls, approvals, and long-horizon progress, before polishing visuals. Favor composable Lit primitives that can be recombined as agent behavior shifts every few months, rather than bespoke static flows like onboarding. Prototype an AX pattern that only works intermittently on today's model, and document capability tiers on the developer portal so features can be staged from developers to end users the way computer use was.

_Relevance 4/5: The explicit argument that agent UX should weigh tokens and pixels together, favor dynamic over static UI, and come from reading transcripts speaks directly to Parag's AX and AI component work, though the talk is mostly founder strategy._

## Best moments

- [2:49](https://www.youtube.com/watch?v=pApih-JI1hE&t=169s): Why inconsistent prototypes are a good sign and how far ahead to build
- [4:52](https://www.youtube.com/watch?v=pApih-JI1hE&t=292s): Computer use's path from research to API to app, staged by user group
- [10:01](https://www.youtube.com/watch?v=pApih-JI1hE&t=601s): Pixels are overvalued; 'sweating the tokens' and reading transcripts for agent UX
- [14:41](https://www.youtube.com/watch?v=pApih-JI1hE&t=881s): Prototype-first evals: 2-hour time-box and 2-week decision cycles
- [21:21](https://www.youtube.com/watch?v=pApih-JI1hE&t=1281s): UX as tokens plus pixels; move beyond static onboarding flows
