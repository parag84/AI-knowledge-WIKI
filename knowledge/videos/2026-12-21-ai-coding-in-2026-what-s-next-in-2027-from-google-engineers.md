---
title: AI coding in 2026 & what's next in 2027 (from Google engineers)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=osjUnYNjDwE
video_id: osjUnYNjDwE
published: '2026-12-21'
duration: '24:22'
topics:
- coding-agents
- agents
- ux-for-ai
- model-releases
- mcp-tools
- evals
- agent-memory
- infra-cost
relevance: 3
status: active
superseded_by: []
---

# AI coding in 2026 & what's next in 2027 (from Google engineers)

[![AI coding in 2026 & what's next in 2027 (from Google engineers)](../assets/thumbs/osjUnYNjDwE.webp)](https://www.youtube.com/watch?v=osjUnYNjDwE)

**Google Cloud Tech** · 2026-12-21 · 24:22 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=osjUnYNjDwE)

## Summary

A Google Cloud Show year-in-review episode recapping AI coding in 2026 (Gemini 4 Neon, Nano Banana 3, Gemini agent and minis, Google Antigravity's first year, the No Slop Manifesto, and mobile AI changes) with predictions for 2027. The core argument is that harness engineering (context, tools, verification loops) matters nearly as much as the model, illustrated by Gemini 4 Neon scoring 12.8% on SWE-bench in a barebones wrapper versus 39% inside Antigravity, and that human judgment and outcome-based review become the main job. The takeaway is that teams will win on the context and tools they give agents, delegate whole tasks to async agents that return finished PRs, and split work between on-device small models and cloud reasoning models.

## Key insights

- Harness engineering can triple agent performance without changing the model: Gemini 4 Neon went from 12.8% on SWE-bench in a minimal wrapper to 39% inside Antigravity, attributed to context management, tool choice and tight self-verification loops.
  - _Relies on:_ Gemini 4 Neon; SWE-bench: 12.8% barebones wrapper vs 39% in Google Antigravity _(as of 2026-12-21)_
- Nano Banana 3 preview targets 'prompt roulette' with region-targeted edits that leave everything else pixel-identical, plus layer splitting, transparent-background assets, exact hex color matching and editable-text SVG output via the API, making it viable for a design asset pipeline.
  - _Relies on:_ Nano Banana 3 (preview); SVG output with editable text available through the API; Exact hex color matching _(as of 2026-12-21)_
- Google positions the Gemini agent as one goal-driven agent with shared memory and skills across web, phone, CLI, Workspace and Slack, and lets teams build 'minis', specialized agents with their own identity and email address that can be @-mentioned like teammates.
  - _Relies on:_ Gemini agent rolling out globally to businesses; Minis get their own identity and email address _(as of 2026-12-21)_
- Antigravity's orchestrator can route models mid-task (Neon for planning, Hydrogen for execution), and Neon exposes adjustable thinking levels so users don't spend heavy reasoning budget on every edit.
  - _Relies on:_ Gemini 4 lineup: Argon (Oct), Carbon (Nov 10), Hydrogen (Nov 12), Neon (Nov 18); Hydrogen 2.5x faster than previous Flash tier, 57% on Terminal Bench 4.1; Neon 58.6 on Artificial Analysis coding agent index; Antigravity 2.0 (May) spans 10 surfaces sharing one harness; 51 releases in November _(as of 2026-12-21)_
- The No Slop Manifesto defines slop as putting less effort into making something than you ask the reader to spend understanding it, and recommends matching review depth to the stakes, reviewing by outcome rather than process.
  - _Relies on:_ No Slop Manifesto, line 20: unreviewed output isn't always bad; Originated at AI Engineer Code conference, San Francisco, November _(as of 2026-12-21)_
- Google predicts that in 2027 developers will hand off whole tasks to agents running overnight or in the cloud, with over half of routine work (upgrades, security patches, migrations) arriving as finished PRs with test results attached for review.
  - _Relies on:_ Antigravity multi-agent modes: sub-agents, boost, dynamic workflows, swarm, teamwork _(as of 2026-12-21)_
- Firebase AI Logic lets mobile and web apps call Gemini directly without exposing API keys, and the Firebase Genkit SDK unifies cloud calls with on-device Gemini Nano (Android) and Apple Foundation Models (iOS) for hybrid AI features.
  - _Relies on:_ Firebase AI Logic; Gemini Nano via ML Kit GenAI APIs; Apple Foundation Models framework; Firebase Genkit SDK covers cloud and on-device _(as of 2026-12-21)_

## Tools, models & APIs mentioned

- **Gemini 4 Neon** 4 (model)
- **Gemini 4 Hydrogen** 4 (model)
- **Gemini 4 Carbon** 4 (model)
- **Gemini 4 Argon** 4 (model)
- **Nano Banana 3** preview (model)
- **Google Antigravity** 2.0 (product)
- **Gemini agent** (product)
- **Gemma 4** 26B (model)
- **Firebase AI Logic** (sdk)
- **Firebase Genkit** (sdk)
- **Gemini Nano** (model)
- **Apple Foundation Models** (framework)
- **ML Kit GenAI APIs** (api)
- **Model Context Protocol** (protocol)
- **AGENTS.md** (other)
- **Stitch** (product)
- **Claude Code** (product)
- **No Slop Manifesto** (other)

## How this applies to AX / design systems

The 'minis' pattern (an agent with its own identity, email and @-mention presence) and the 'finished PR waiting for review' handoff are concrete AX patterns worth adding to an agent-delegation component spec: agent identity badges, async task cards with attached test results, and an outcome-review approval view. 'Review by outcome, not process' with stakes-matched review depth could shape tiered approval UI in an AI component library, offering lightweight confirm for low-risk outputs and expanded diff/plan review for critical ones. Nano Banana 3's layer, transparency, hex-matching and editable SVG output is worth a quick experiment for generating design-system-compliant icon assets, and the harness-over-model finding supports developer portal docs that emphasize context files (AGENTS.md), tools and verification loops.

_Relevance 3/5: Useful background on agent harnesses, multi-surface agent products, task delegation and design-pipeline image tooling that sit next to Parag's AX and design-system work, though it is mostly a developer-oriented recap._

## Best moments

- [1:35](https://www.youtube.com/watch?v=osjUnYNjDwE&t=95s): Nano Banana 3 targeted edits, layers, hex colors and editable SVG output for design pipelines
- [2:36](https://www.youtube.com/watch?v=osjUnYNjDwE&t=156s): Gemini agent across surfaces with shared memory, plus minis with their own identity
- [7:18](https://www.youtube.com/watch?v=osjUnYNjDwE&t=438s): Harness vs model: 12.8% to 39% on SWE-bench with the same model
- [12:02](https://www.youtube.com/watch?v=osjUnYNjDwE&t=722s): Unreviewed output isn't always bad; review by outcome, not process
- [18:34](https://www.youtube.com/watch?v=osjUnYNjDwE&t=1114s): Multi-agent modes and prediction of overnight task handoff as finished PRs
