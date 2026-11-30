---
title: 12 Rules for a Software Factory That Doesn't Ship Slop — Dex Horthy, Factory
channel: AI Engineer
url: https://www.youtube.com/watch?v=-NFMsM2y0Vk
video_id: -NFMsM2y0Vk
published: '2026-11-23'
duration: '20:24'
topics:
- coding-agents
- agents
- evals
- ux-for-ai
- model-releases
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# 12 Rules for a Software Factory That Doesn't Ship Slop — Dex Horthy, Factory

[![12 Rules for a Software Factory That Doesn't Ship Slop — Dex Horthy, Factory](../assets/thumbs/-NFMsM2y0Vk.webp)](https://www.youtube.com/watch?v=-NFMsM2y0Vk)

**AI Engineer** · 2026-11-23 · 20:24 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=-NFMsM2y0Vk)

## Summary

Dex Horthy (formerly Human Layer, now Factory) gives an AI Engineer talk laying out 12 practices for agentic 'software factories' and launching the Anti-Slop Manifesto. He argues software factories are just good pre-AI engineering with agents doing the building, organised around forward pressure (what starts work) and back pressure (agentic review, testing, CI, linters), and uses Slop Code Bench data to show unattended models degrade codebases over time. The takeaway is that humans must plan, align visually, enforce anti-slop rules and keep reviewing some subset of output because verification and judgment can't be bought or fully delegated.

## Key insights

- Slop Code Bench measures how well agents evolve a codebase across sequential checkpoints rather than one-shot builds, and it is far from saturated: top models score around 15-16%.
  - _Relies on:_ Slop Code Bench from Gabe Orlanski's lab at University of Wisconsin; GPT-5.5 ~15%; Astra ~16.3%; ~200 custom code-quality rules, ~50 based on established practice _(as of 2026-11-23)_
- Slop patterns appear to be amplifying in newer models: e.g. Claude and GLM now default to Python 2-style %s formatting instead of f-strings, and models increasingly use exceptions over returning tuples.
  - _Relies on:_ Patterns compared against models from ~6 months earlier; Claude and GLM writing %s format strings by default _(as of 2026-11-23)_
- Frame agentic software factories as forward pressure (routing feature requests and incidents straight into agent work, e.g. a pager alert arrives with a candidate PR) plus back pressure (agentic code review, agentic testing, CI, linters, formal verification) so agents can hill-climb before a human looks.
- Decide planning depth by 'expected pain' = probability something must change later × how hard it is to change; spend planning effort on database schemas, not button colours.
  - _Relies on:_ Two-sentence prompt ~50% chance of follow-up prompts; 5-hour spec ~10% rework, per speaker's rough estimate _(as of 2026-11-23)_
- Replace walls of agent text with visual alignment artifacts: Horthy's 'Show Me' skill makes agents return HTML mockups, tables and charts for human review, and agents should be given screenshots, browsers, video and curl to test their own work.
  - _Relies on:_ Show Me skill has about 40,000 installs _(as of 2026-11-23)_
- Enforce anti-slop with lint rules: Dylan Moroy's Anti Slop repo (~100 rules, TypeScript), Factory's ESLint plugin, and forkable Python rules from Slop Code Bench; give agents feature flagging systems so they can experiment safely.
  - _Relies on:_ Anti Slop repo by Dylan Moroy (Cloudflare principal engineer), ~100 rules; Factory ESLint plugin; Feature flag tools: PostHog, Statsig, LaunchDarkly _(as of 2026-11-23)_
- Unify the forge: centralise designs, decisions and docs (Notion, Google Docs, Slack threads) close to the code so agents and humans see why something was built, not just the code.

## Tools, models & APIs mentioned

- **Slop Code Bench** (other)
- **GPT** 5.5 (model)
- **Astra** (model)
- **Claude** (model)
- **GLM** (model)
- **Factory** (product)
- **Human Layer** (product)
- **Show Me skill** (other)
- **Anti Slop** (other)
- **ESLint** (framework)
- **OpenCode** (product)
- **PostHog** (product)
- **Statsig** (product)
- **LaunchDarkly** (product)
- **Anti-Slop Manifesto** (other)

## How this applies to AX / design systems

The 'align visually' practice suggests an AI component library pattern: an agent plan/review artifact component that renders mockups, tables and charts instead of prose for approval steps. The expected-pain heuristic could become a UX pattern for scaling human checkpoints by reversibility (e.g. require approval on schema changes, auto-proceed on styling). For a design system, the anti-slop lint approach maps directly to shipping ESLint/stylelint rules that keep agents using tokens and Lit components correctly, and a developer portal could document these rules as agent-facing guidance.

_Relevance 3/5: Mostly about coding-agent engineering practice, but the 'align visually' skill, expected-pain planning and manifesto's focus on efficient elicitation of human intent and human understanding touch AX design for supervising agents._

## Best moments

- [1:13](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=73s): Slop Code Bench intro and top model scores
- [3:48](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=228s): Forward pressure vs back pressure model of agentic factories
- [8:05](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=485s): Evidence that slop patterns amplify in newer models
- [10:32](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=632s): Expected-pain framing and Show Me visual alignment skill
- [17:17](https://www.youtube.com/watch?v=-NFMsM2y0Vk&t=1037s): Manifesto: optimise for efficient elicitation of human intent and understanding
