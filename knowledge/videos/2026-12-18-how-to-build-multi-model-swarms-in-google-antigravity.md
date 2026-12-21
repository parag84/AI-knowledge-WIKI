---
title: How to build multi-model swarms in Google Antigravity
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=fFywoZYP66w
video_id: fFywoZYP66w
published: '2026-12-18'
duration: '35:00'
topics:
- agents
- coding-agents
- evals
- ux-for-ai
- ai-security
- infra-cost
- agent-memory
- model-releases
- startups-product
relevance: 4
status: active
superseded_by: []
---

# How to build multi-model swarms in Google Antigravity

[![How to build multi-model swarms in Google Antigravity](../assets/thumbs/fFywoZYP66w.webp)](https://www.youtube.com/watch?v=fFywoZYP66w)

**Google Cloud Tech** · 2026-12-18 · 35:00 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=fFywoZYP66w)

## Summary

A Google Cloud Live episode where Smitha Kolan and Rich Hyndman demo Google Antigravity's self-serve access via Gemini Enterprise and Workspace, opt-in Claude Opus 5.5 and Sonnet 5.5 models, the planner/executor Orchestrator, and the /swarm multi-agent command. The core demo has three Gemini Hydrogen workers build competing coffee-shop landing pages on a shared message board while a Claude judge scores them on design, accessibility and code quality. The takeaway is that cross-model building and judging, combined with admin governance (model allowlists, enforced sandboxing, quotas), lets teams use parallel and planner/executor workflows inside one security boundary.

## Key insights

- Orchestrator is not a prompt router: a planner model and an executor model share one task, and the executor can hand control back to the planner when something unexpected happens, which gives frontier-level planning with fewer tokens.
  - _Relies on:_ In Gemini Enterprise, Orchestrator defaults to Gemini Neon high as planner and Gemini Hydrogen high as executor; Custom planner/executor can be chosen from the enabled model catalog; Defaults may differ on AI Pro vs Enterprise plans _(as of 2026-12-18)_
- /swarm turns the chat into a coordinator that splits work across named workers who communicate on a shared message board, with a verifier that can run on a different model; idle workers consume no tokens because they sleep until mentioned.
  - _Relies on:_ Demo used three Gemini Hydrogen Medium workers and a Claude Sonnet 5.5 judge; Judge scores were 24, 25 and 26 out of 30; page C won by one point on code quality _(as of 2026-12-18)_
- Swarms suit work that splits into non-overlapping pieces such as separate files or doc tabs; if every worker touches the same file they block each other. Recommended split: Orchestrator for daily repo edits, Swarm for parallel tasks, and Swarm is now preferred over the older /teamwork skill.
  - _Relies on:_ /swarm is built into the harness; /teamwork was described as more of a skill; /swarm can be combined with an Orchestrator model selection _(as of 2026-12-18)_
- Admins must opt in to Claude models per org and can enforce sandboxing for all executions, so a developer who tries to change the setting is told it is managed by the administrator. Third-party models run on Google infrastructure rather than calling out to Anthropic.
  - _Relies on:_ Claude Opus 5.5 and Sonnet 5.5 are opt-in under Gemini Enterprise settings > AI developer tools > Model availability > Non-Google models; Workspace equivalent is at gemini.admin.google.com; Gemini billed from pooled seat credits; Claude billed per token _(as of 2026-12-18)_
- Even Claude-only sessions show some Gemini usage, because Antigravity uses Gemini models for context processing and compression.
  - _Relies on:_ Gemini Helium launched the day of the stream: 40% fewer output tokens, 20-30% lower cost at medium thinking, 2x speed at extra high _(as of 2026-12-18)_
- Self-serve credit-card access uses prepaid credits. Admins must turn on pay-as-you-go above quota, or usage stops when quota runs out. The common gotcha is that only the admin gets access by default, so licenses must be assigned to everyone else.
  - _Relies on:_ Gemini team standard plan has a free 30-day trial; Auto top-up option is available for credits _(as of 2026-12-18)_

## Tools, models & APIs mentioned

- **Google Antigravity** (product)
- **Claude Opus** 5.5 (model)
- **Claude Sonnet** 5.5 (model)
- **Gemini Hydrogen** (model)
- **Gemini Neon** (model)
- **Gemini Helium** (model)
- **Gemini Enterprise** (product)
- **Gemini agent** (product)
- **Google AI Studio** (product)
- **Nano Banana** (model)
- **MCP** (protocol)

## How this applies to AX / design systems

The Swarm UI is a reference for a multi-agent supervision component set: a member list with per-agent status (waiting, cooking, retired), a shared message board that shows inter-agent chatter, and a judge verdict card with rubric scores. Parag could prototype these as Lit components in the AI component library. The Orchestrator's planner/executor handoff suggests a timeline pattern that shows which model holds control at each step. The admin 'setting managed by your administrator' state and model opt-in toggles are worth documenting as governance patterns for the developer portal.

_Relevance 4/5: The Swarm UI (members, shared message board, waiting/cooking states, judge verdicts) and the Orchestrator handoff are concrete agentic supervision patterns Parag can study for AX and AI component design, though the video is mainly a product walkthrough._

## Best moments

- [12:22](https://www.youtube.com/watch?v=fFywoZYP66w&t=742s): Explanation of Orchestrator as planner/executor handoff, not a router
- [16:35](https://www.youtube.com/watch?v=fFywoZYP66w&t=995s): Swarm concept: coordinator, named workers, shared message board, cross-model verifier
- [18:10](https://www.youtube.com/watch?v=fFywoZYP66w&t=1090s): Live Swarm UI showing agents, message board and member states
- [21:21](https://www.youtube.com/watch?v=fFywoZYP66w&t=1281s): Claude judge scores the three pages; idle workers use no tokens
- [28:38](https://www.youtube.com/watch?v=fFywoZYP66w&t=1718s): When to use swarm vs orchestrator vs teamwork, and combining them
