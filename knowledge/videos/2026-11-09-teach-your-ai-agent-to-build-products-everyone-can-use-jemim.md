---
title: Teach Your AI Agent to Build Products Everyone Can Use - Jemima Abu, CAIS
channel: AI Engineer
url: https://www.youtube.com/watch?v=YV1x6gCdgQA
video_id: YV1x6gCdgQA
published: '2026-11-09'
duration: '14:39'
topics:
- coding-agents
- ux-for-ai
- agents
- infra-cost
relevance: 4
status: active
superseded_by: []
---

# Teach Your AI Agent to Build Products Everyone Can Use - Jemima Abu, CAIS

[![Teach Your AI Agent to Build Products Everyone Can Use - Jemima Abu, CAIS](../assets/thumbs/YV1x6gCdgQA.webp)](https://www.youtube.com/watch?v=YV1x6gCdgQA)

**AI Engineer** · 2026-11-09 · 14:39 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=YV1x6gCdgQA)

## Summary

A conference talk by product engineer and accessibility professional Jemima Abu on why AI coding agents reproduce the accessibility gaps in their training data and how to steer them toward accessible output. She describes an informal experiment where giving her agent an accessibility skill while implementing a Figma design cut runtime from 15 to 5 minutes and cost by 58%, then covers the user, money and legal costs of inaccessible code. Her four-step remedy is to define requirements, audit the codebase, use a design system, and make agents follow accessibility rules every run, backed by a lightweight skill plus Google's modern web guidance skill.

## Key insights

- In one uncontrolled experiment, implementing the same Figma design with an accessibility skill loaded took 5 minutes versus 15 without it and cost 58% less. The speaker says this is not empirical proof but evidence that prescriptive skills reduce agent wandering.
  - _Relies on:_ 15 minutes without skill vs 5 minutes with skill; 58% cost reduction; one-off, non-constrained experiment _(as of 2026-11-09)_
- Agents default to popular patterns rather than the best ones. For example, they write custom JavaScript accordions instead of the native HTML details element, so skills should tell them to prefer native, accessible-by-default primitives.
  - _Relies on:_ HTML details element for accordions; popover for modals _(as of 2026-11-09)_
- Agents treat an existing codebase as the standard, so you should audit it for accessibility faults (an agent can do this) before introducing agents. Otherwise they will reproduce the faults they find.
- A design system or shared component library means an accessibility fix made once propagates everywhere. In her example, one component fix covers 150 pages, so it should be a core step in agent-driven builds.
- Her lightweight accessibility skill tells agents to use semantic HTML, to reach for ARIA only when needed, and to make every interactive element work by keyboard alone. It should be mandatory on every agent run.
  - _Relies on:_ semantic HTML first; ARIA only when needed; keyboard-only operability for all interactive elements _(as of 2026-11-09)_
- Accessibility bolted on at the end (scattered ARIA labels or overlay widgets) fails, like 'blueberries on a plain muffin'. Training on human code that is 96% inaccessible creates a loop that excludes the 16% of people with disabilities.
  - _Relies on:_ 96% of top 1 million websites have accessibility issues; 16% of world population has a disability; ADA applies to public-facing websites in the US _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **Modern web guidance skill (Google/Chrome)** (other)
- **Figma** (product)
- **ChatGPT** (product)
- **Claude** (model)
- **Copilot** (product)

## How this applies to AX / design systems

Parag could ship an accessibility agent skill alongside his Lit / Web Components design system, so coding agents reach for semantic, native-first components (details, popover) instead of div soup. Pair it with an agent-run accessibility audit of the component library before agents consume it, since agents copy what they see. On a developer portal, a 'using our components with AI agents' page could expose these rules as a skill or instruction file. A worthwhile experiment is to re-run her with/without-skill comparison on a Figma-to-component build and measure tokens and accessibility violations.

_Relevance 4/5: It ties agent skills to design systems and accessible component defaults, which bears directly on Parag's design system and AI component library work, though it isn't about agentic UX itself._

## Best moments

- [2:35](https://www.youtube.com/watch?v=YV1x6gCdgQA&t=155s): Setup of the Figma build experiment with and without an accessibility skill
- [3:06](https://www.youtube.com/watch?v=YV1x6gCdgQA&t=186s): Results: 15 vs 5 minutes, 58% cost reduction, plus her caveats
- [6:41](https://www.youtube.com/watch?v=YV1x6gCdgQA&t=401s): Accordion example: agents choose popular custom JavaScript over the native details element
- [9:47](https://www.youtube.com/watch?v=YV1x6gCdgQA&t=587s): Four-step approach to getting agents to write accessible code
- [12:03](https://www.youtube.com/watch?v=YV1x6gCdgQA&t=723s): The lightweight accessibility skill and Google's modern web guidance skill
