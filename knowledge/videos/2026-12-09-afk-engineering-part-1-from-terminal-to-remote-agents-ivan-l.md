---
title: 'AFK Engineering (Part 1): From Terminal to Remote Agents — Ivan Leo, Google
  DeepMind'
channel: AI Engineer
url: https://www.youtube.com/watch?v=GURwzKssTnk
video_id: GURwzKssTnk
published: '2026-12-09'
duration: '28:43'
topics:
- coding-agents
- agents
- ux-for-ai
- mcp-tools
- agent-memory
- infra-cost
- ai-security
relevance: 4
status: active
superseded_by: []
---

# AFK Engineering (Part 1): From Terminal to Remote Agents — Ivan Leo, Google DeepMind

[![AFK Engineering (Part 1): From Terminal to Remote Agents — Ivan Leo, Google DeepMind](../assets/thumbs/GURwzKssTnk.webp)](https://www.youtube.com/watch?v=GURwzKssTnk)

**AI Engineer** · 2026-12-09 · 28:43 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=GURwzKssTnk)

## Summary

Ivan Leo of Google DeepMind walks through how he uses Antigravity, Google's Gemini-native agent app/CLI/IDE extension, as an always-on system for coding and everyday tasks, drawing on roughly 1,800 threads of his own use. He argues that most bad model output comes from a misaligned "definition of good", and that the remedy is to codify your taste: dump raw context into files, state goals and verification criteria rather than steps, run daily automations that audit blockers, and turn repeated corrections into lints, hooks, scripts and eventually shared CLIs. The main takeaway is to invest in process and grow tooling organically from simple bash scripts, so that agents prove their work with evidence and humans focus on goals and verification.

## Key insights

- Prompting should shift from prescribing specific file edits to supplying skills, context and an explicit definition of good: run this linter, record before/after video of the front-end change, embed it in the GitHub PR. The agent then picks its own path and returns proof that the work is done.
  - _Relies on:_ Rationale given: modern models have million-token context and are trained on harder, longer tasks _(as of 2026-12-09)_
- Repeated human corrections should become deterministic hooks or lints that fire before the agent reports it is done. The agent can still ignore a flag or ask for clarification rather than being hard-blocked.
  - _Relies on:_ Antigravity hooks fire at different lifecycle points; Deterministic rule runs in under 50 ms; Examples named: Ruff, Oxlint, Playwright checks _(as of 2026-12-09)_
- A daily automation can audit the agent's own history: which skills are used, how the user keeps correcting it, the model distribution, and whether a cheaper or newer model could rerun the tasks. The speaker reports agents are good at naming what blocks them.
  - _Relies on:_ Antigravity automations are recurring jobs created from a prompt _(as of 2026-12-09)_
- An end-of-day voice transcription dump into markdown files, plus a "Grill Me" skill that interviews the user, builds context the agent can query months later. The speaker used it to write his six-month performance review summary in minutes.
  - _Relies on:_ Context stored as plain markdown files in Antigravity; Grill Me skill _(as of 2026-12-09)_
- Remote projects in Antigravity run each thread on its own cloud VM and can be seeded with repos, Google Drive docs and files. This allows long-running work and scheduled jobs that don't depend on the user's laptop.
  - _Relies on:_ Debian OS, 8 GB RAM, 20 GB disk per thread VM; Plugins named: Google Slides, Docs, Gmail, Canva; MCP servers supported _(as of 2026-12-09)_
- For design exploration, the speaker first had the agent write an HTML artifact outlining the talk, then asked for five design variations per slide. He moved from low to high fidelity, commenting on artifacts and walkthroughs like a doc.
  - _Relies on:_ Antigravity artifacts are plain-text HTML documents; Walkthroughs support inline comments and revision; Sub-agents and swarms supported _(as of 2026-12-09)_
- Agents can reverse-engineer undocumented enterprise APIs from pasted curl requests and browser cookies, then write CLIs. The speaker's flow is to explore with browser use first and then encode a deterministic script, which cut a bank-site task from about 2 minutes to about 5 seconds.
  - _Relies on:_ SAP Concur reverse-engineered via browser cookie; 1Password used for credentials _(as of 2026-12-09)_

## Tools, models & APIs mentioned

- **Antigravity** (product)
- **Antigravity CLI** (product)
- **Gemini 4 Carbon** 4 (model)
- **Model Context Protocol** (protocol)
- **Ruff** (other)
- **Oxlint** (other)
- **Playwright** (framework)
- **SAP Concur** (product)
- **1Password** (product)
- **Codex browser extension** (product)
- **Kikyaku** (other)

## How this applies to AX / design systems

The artifact-plus-comment walkthrough and the "show proof" pattern (recorded before/after video embedded in the PR) are strong references for AI component library pieces: a reviewable plan artifact, a verification-evidence card and an approval step. For the design system, repeated review comments could be encoded as hooks or lints, such as token-usage or Lit component lint rules, that fire before an agent declares a component done. A useful experiment: write a design-system "definition of good" skill that requires Storybook or Playwright screenshots, then set up a daily automation that audits recurring corrections. The Grill Me interview skill is also a pattern worth exploring for intent-capture UX in developer portals.

_Relevance 4/5: It isn't about UI design directly, but it shows concrete delegation and supervision patterns (artifacts you can comment on, walkthroughs, proof-of-work, Grill Me interviews, automations) that map onto agentic UX components and onto how Parag could run his own design-system workflows._

## Best moments

- [2:16](https://www.youtube.com/watch?v=GURwzKssTnk&t=136s): Argues that bad output usually comes from a misaligned definition of good, not missing capability.
- [6:25](https://www.youtube.com/watch?v=GURwzKssTnk&t=385s): Artifacts, five design variations per slide, and commentable walkthroughs.
- [15:42](https://www.youtube.com/watch?v=GURwzKssTnk&t=942s): Shift from step-by-step prompts to stating context, goals and proof requirements.
- [19:19](https://www.youtube.com/watch?v=GURwzKssTnk&t=1159s): Turning corrections into lints and lifecycle hooks (under 50 ms).
- [22:56](https://www.youtube.com/watch?v=GURwzKssTnk&t=1376s): HTML-to-PPTX workflow verified by the agent in a loop using Chrome.
