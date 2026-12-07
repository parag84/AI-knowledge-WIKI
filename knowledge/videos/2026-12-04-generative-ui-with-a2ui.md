---
title: Generative UI with A2UI
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=gHULwPDLQrI
video_id: gHULwPDLQrI
published: '2026-12-04'
duration: '20:41'
topics:
- ux-for-ai
- agents
- evals
- mcp-tools
- coding-agents
- agent-memory
relevance: 5
status: active
superseded_by: []
---

# Generative UI with A2UI

[![Generative UI with A2UI](../assets/thumbs/gHULwPDLQrI.webp)](https://www.youtube.com/watch?v=gHULwPDLQrI)

**Google Cloud Tech** · 2026-12-04 · 20:41 · relevance 5/5 · [Watch on YouTube](https://www.youtube.com/watch?v=gHULwPDLQrI)

## Summary

A Google Cloud Tech 'Real Talk About AI' interview in which Aja Hammerly talks with product manager Vishal Motwani about generative UI and A2UI (Agent-to-UI), an open protocol that lets agents output UI instead of walls of text. Vishal explains that A2UI gives agents a catalog of predefined low-level and high-level components plus a skill/language for composition, and client-side renderers decode those composition steps differently per surface (web, mobile, watch). The main takeaway is to start with three to five high-value, high-trust moments, preserve muscle memory for core actions, reserve generative UI for long-tail workflows, and fall back to plain configuration-driven UI or if-statements when an LLM isn't needed.

## Key insights

- Vishal argues generative UI assembled from a fixed component catalog is easier to test and evaluate than freeform text, because composition shrinks the model's action space (though it is still large, 'n cross n' possibilities).
  - _Relies on:_ A2UI assembles UI from existing components rather than generating net-new UI _(as of 2026-12-04)_
- A2UI splits components into low-level primitives (text, links, action cards) and team-defined high-level components (flight card, payment screen, date picker) composed from those primitives and reusable from existing HTML/CSS.
  - _Relies on:_ A2UI supports custom component catalogs; Two tiers: low-level and high-level components _(as of 2026-12-04)_
- The agent receives the catalog plus a 'skill' teaching it the A2UI language; its output is a series of composition steps, and a client-side A2UI renderer decodes them so one definition renders differently on phone, web or watch.
  - _Relies on:_ A2UI provides a skill to LLMs/agents; Client-side A2UI renderer per surface _(as of 2026-12-04)_
- Start small: let the LLM choose among five or six components, keep the rest as text, and target the three to five high-value moments (risk, missing insurance, extra fees, confirmation before long jobs) rather than measuring perfection across all cases.
- Keep core, muscle-memory actions stable and use generative UI for long-tail tailored workflows; A2UI fits high-trust cases, while from-scratch generated widgets (e.g., Antigravity's codebase dependency visualization) fit high-tolerance cases.
  - _Relies on:_ Antigravity recently introduced from-scratch generated visualizations of codebases and dependency graphs _(as of 2026-12-04)_
- User context (attention span, power-user status) can be fed to the LLM to vary UI density, but Vishal cautions that simple if-else or configuration-driven UI (around since 2016) often suffices.
  - _Relies on:_ Configuration-driven UI cited as existing since 2016 _(as of 2026-12-04)_

## Tools, models & APIs mentioned

- **A2UI** (protocol)
- **Antigravity** (product)
- **Gemini notebook** (product)
- **Claude** (product)
- **Codex** (product)

## How this applies to AX / design systems

Treat the design system as an A2UI catalog: document high-level components (approval card, citation card, confirmation form) with agent-readable descriptions of when to use them, governed separately from low-level primitives. A Lit/Web Components renderer that decodes A2UI composition steps would make one catalog work across portal, mobile and chat surfaces. An experiment: pick three high-value moments in the developer portal (e.g., confirmation before a long-running job, risky API key action) and render them via A2UI while leaving everything else as text, then compare eval pass rates against text-only output. Add a governance rule distinguishing stable muscle-memory zones from generative long-tail zones.

_Relevance 5/5: A2UI's component-catalog-plus-renderer model maps directly onto Parag's work on agentic UX, design system governance and AI component libraries._

## Best moments

- [4:07](https://www.youtube.com/watch?v=gHULwPDLQrI&t=247s): Controversial claim: generative UI is easier to test than text due to smaller action space.
- [5:41](https://www.youtube.com/watch?v=gHULwPDLQrI&t=341s): Low-level vs high-level component catalog explained.
- [7:13](https://www.youtube.com/watch?v=gHULwPDLQrI&t=433s): How the skill, composition steps and client renderer work across surfaces.
- [8:49](https://www.youtube.com/watch?v=gHULwPDLQrI&t=529s): Practical advice: start with 3-5 high-value use cases.
- [12:56](https://www.youtube.com/watch?v=gHULwPDLQrI&t=776s): Muscle memory vs long-tail personalization and high-trust vs high-tolerance distinction.
