---
title: 'Same model, 3x better: Inside Google Antigravity''s first year'
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=dQ6nggaS1fc
video_id: dQ6nggaS1fc
published: '2026-12-24'
duration: '11:31'
topics:
- coding-agents
- agents
- model-releases
- mcp-tools
- ux-for-ai
- evals
- infra-cost
- ai-security
- startups-product
relevance: 3
status: active
superseded_by: []
---

# Same model, 3x better: Inside Google Antigravity's first year

[![Same model, 3x better: Inside Google Antigravity's first year](../assets/thumbs/dQ6nggaS1fc.webp)](https://www.youtube.com/watch?v=dQ6nggaS1fc)

**Google Cloud Tech** · 2026-12-24 · 11:31 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=dQ6nggaS1fc)

## Summary

A Google Cloud Tech year-in-review of Google Antigravity, the agentic coding environment, covering its expansion from an IDE companion to 10 product surfaces, enterprise controls, and the Gemini 4 model lineup. The core argument is that harness engineering (context management, tool design, and self-verification loops) matters almost as much as the model: Gemini 4 Neon scores 12.8% in a minimal SWE-sweep wrapper but 39% inside Antigravity. The takeaway is that 2026 was 'the year of the harness' and the next bottleneck is the single chat thread, addressed by parallel /swarm and autonomous /teamwork fleets.

## Key insights

- Harness quality can triple benchmark performance on the same model. Gemini 4 Neon scored 12.8% in a minimal SWE-sweep wrapper and 39% inside Antigravity, and the gain is credited to context management, tool selection, and tight verification loops where agents test their own work.
  - _Relies on:_ Gemini 4 Neon; minimal SWE-sweep wrapper: 12.8%; Antigravity harness: 39% on the same bench _(as of 2026-12-24)_
- Dynamic model routing within one task: the orchestrator can use Neon for planning and Hydrogen for execution, and Neon's thinking level can be dialed up or down, so the heaviest reasoning budget isn't spent on every edit.
  - _Relies on:_ Gemini 4 Neon adjustable thinking levels; Gemini 4 Hydrogen 2.5x faster than previous Flash-tier model; Hydrogen flat pricing across a million tokens; Hydrogen 57% on Terminal Bench 4.1 _(as of 2026-12-24)_
- /teamwork mode first interviews the user to produce a design doc that answers the questions agents will need. The agents then work autonomously and self-organize, which is an intent-capture-before-delegation pattern beyond parallel /swarm.
  - _Relies on:_ /swarm shipped November 10; /teamwork shipped later _(as of 2026-12-24)_
- Antigravity runs one shared harness across 10 surfaces: a desktop app, editor extensions, a CLI, and a Python SDK. The CLI supports Agent Client Protocol, so it can plug into editors and supervisor software that aren't officially supported.
  - _Relies on:_ Editor integrations: Eclipse, JetBrains, Visual Studio, VS Code, Xcode, Zed; CLI supports Agent Client Protocol (ACP); Python SDK supports LiteRT with local Gemma 4 _(as of 2026-12-24)_
- The desktop app became a command center with a built-in browser and PDF viewer next to the chat, scheduled background automations, and a plugin marketplace. The marketplace syncs with the CLI and includes Figma, Linear, Notion, Stripe and Vercel.
  - _Relies on:_ Plugins: Figma, Linear, Notion, Stripe, Vercel; Google Workspace plugins: Drive, Docs, Gmail _(as of 2026-12-24)_
- Enterprise governance is described as the 'make or break' for adoption. It includes Cloud SSO, Workforce Identity Federation, headless ADC, VPC Service Controls, Private Service Connect, mTLS, full request/response audit logs, US/EU data residency, and OS-level terminal sandboxing.
  - _Relies on:_ Gemini Enterprise on Google Cloud; enterprise controls rolled out summer 2026 _(as of 2026-12-24)_
- Adoption metrics: daily Antigravity tokens rose 82% in the six weeks after the Argon launch. GitHub data shows 22–29% of active repositories worldwide use coding agents.
  - _Relies on:_ 82% token growth over 6 weeks; 22–29% of active repos use coding agents; Carbon ranked first on Cursor Bench 4.0; Neon 58.6 on Artificial Analysis coding agent index _(as of 2026-12-24)_

## Tools, models & APIs mentioned

- **Google Antigravity** 2.0 (product)
- **Gemini 4 Neon** (model)
- **Gemini 4 Hydrogen** (model)
- **Gemini 4 Carbon** (model)
- **Gemini 4 Argon** (model)
- **Gemma 4** (model)
- **LiteRT** (framework)
- **Agent Client Protocol** (protocol)
- **Antigravity Python SDK** (sdk)
- **Gemini Enterprise** (product)
- **Figma** (product)
- **Terminal Bench** 4.1 (other)
- **Cursor Bench** 4.0 (other)

## How this applies to AX / design systems

The /teamwork pattern is a concrete AX reference for designing a delegation flow that front-loads intent capture: the agent interviews the user, produces a design doc, then runs autonomously. Consider an 'intent brief' component in the AI component library. Plan-vs-execute model routing and adjustable thinking levels suggest exposing effort and model controls in agent UI, and the 'harness over model' finding supports investing in verification and status UI rather than model pickers alone. For developer portals, a single harness behind CLI, SDK, ACP and editor extensions argues for documenting one capability model with surface-specific quickstarts.

_Relevance 3/5: Useful background on agentic coding surfaces and delegation patterns (swarms, interview-first teamwork, plugin marketplaces). It is mostly a product recap, though, with little direct UX or design-system guidance._

## Best moments

- [2:02](https://www.youtube.com/watch?v=dQ6nggaS1fc&t=122s): Desktop app command center: built-in browser, background automations, and a plugin marketplace that includes Figma
- [6:39](https://www.youtube.com/watch?v=dQ6nggaS1fc&t=399s): Dynamic routing between Neon (plan) and Hydrogen (execute), plus adjustable thinking levels
- [7:26](https://www.youtube.com/watch?v=dQ6nggaS1fc&t=446s): Harness vs model: 12.8% vs 39% on the same model
- [9:00](https://www.youtube.com/watch?v=dQ6nggaS1fc&t=540s): /swarm and /teamwork, including the interview-first design doc flow
