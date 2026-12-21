---
title: Running agents across Uber
channel: Claude
url: https://www.youtube.com/watch?v=H7RaHot-U7s
video_id: H7RaHot-U7s
published: '2026-12-18'
duration: '11:47'
topics:
- agents
- coding-agents
- infra-cost
- startups-product
- agent-memory
- rag
- evals
relevance: 3
status: active
superseded_by: []
---

# Running agents across Uber

[![Running agents across Uber](../assets/thumbs/H7RaHot-U7s.webp)](https://www.youtube.com/watch?v=H7RaHot-U7s)

**Claude** · 2026-12-18 · 11:47 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=H7RaHot-U7s)

## Summary

An interview in which Boris Cherny talks with Uber CTO Praveen Neppalli Naga about how Uber rolled out Claude-powered agents across engineering and other functions. Naga describes pairing AI-first engineers with domain experts, building a context graph for agents, setting spend tiers with model routing and caching, and an agent called Minion that reproduces region-specific bugs and fixes them. His main takeaway is that adoption grows from small proven experiments and peer coaching rather than top-down mandates, and that CI, deploy and decision-making processes become the new bottlenecks.

## Key insights

- Pairing an AI-first engineer with a functional expert to automate one specific workflow worked better than spreading AI across everyone. A weekly finance capital-allocation process across cities dropped from about 15 hours to about 30 minutes.
  - _Relies on:_ 15 hours reduced to ~30 minutes; initial experiment with 3-4 workflows _(as of 2026-12-18)_
- Agents were slow and token-hungry while they searched for data on their own. Building a context graph that tells them where data lives made them faster, cut token use, and the graph is now becoming a core company entity.
  - _Relies on:_ Uber context graph; GPS location data is the highest-volume data feeding routing, pricing and matching _(as of 2026-12-18)_
- Uber uses spend tiers rather than spend caps for agent tokens, so it can see who spends what and learn from heavy users. Model routing, caching and context-window tuning then let usage keep rising while spend stabilized.
  - _Relies on:_ blew the AI budget by April because it only covered IDE-based AI; models routed: Fable, Opus, Haiku _(as of 2026-12-18)_
- Uber keeps internal benchmarks, for example for code review, so it can test each new model and route tasks to the right model tier.
  - _Relies on:_ code review benchmark used for model routing decisions _(as of 2026-12-18)_
- Agentic code volume overwhelms CI and submit-queue infrastructure that was built around human diff volume. Naga argues that CI conflicts and errors need self-healing rather than human triage.
  - _Relies on:_ 65,000 diffs per week; AI reviewer sees 90% of diffs _(as of 2026-12-18)_
- Uber's Minion agent captures the logs and analytics from when a bug was filed, reproduces region-specific bugs, writes the fix and sends the diff to an engineer for review.
  - _Relies on:_ Minion: Uber internal coding/planning agent _(as of 2026-12-18)_
- Naga says top-down mandates like "adopt AI" fail. What worked was a tiger team with a two-day decision rule (escalate to the CTO on day two), plus top engineers coaching others and hackathons; Uber's biggest internal AI assistant came out of a hackathon in India.
  - _Relies on:_ two-day decision framework; tiger team shipped a product spanning four organizations in one month _(as of 2026-12-18)_

## Tools, models & APIs mentioned

- **Claude Opus** (model)
- **Claude Haiku** (model)
- **Fable** (model)
- **Minion** (product)

## How this applies to AX / design systems

The Minion flow, where an agent reproduces a bug, fixes it and sends the diff to a human, is a good reference for designing an agent-handoff review component. That component would show the captured evidence (logs, analytics) alongside the proposed change. Spend tiers instead of caps suggest a usage-visibility dashboard pattern for developer portals rather than hard quota errors. The context-graph idea could inform how design-system docs are structured so agents can find components and tokens with fewer tokens.

_Relevance 3/5: This is useful organizational context on agent adoption, context graphs and agent-generated diffs handed to humans for review, but it contains no UX, design system or component guidance._

## Best moments

- [1:01](https://www.youtube.com/watch?v=H7RaHot-U7s&t=61s): Pairing an AI-first engineer with a finance expert cut a 15-hour workflow to 30 minutes.
- [1:31](https://www.youtube.com/watch?v=H7RaHot-U7s&t=91s): Why Uber built a context graph for its agents.
- [5:13](https://www.youtube.com/watch?v=H7RaHot-U7s&t=313s): Spend tiers versus caps, plus model routing and caching.
- [6:19](https://www.youtube.com/watch?v=H7RaHot-U7s&t=379s): CI and submit queue breaking under agentic diff volume.
