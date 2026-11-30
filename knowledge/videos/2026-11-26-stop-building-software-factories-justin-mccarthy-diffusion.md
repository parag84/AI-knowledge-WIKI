---
title: Stop Building Software Factories — Justin McCarthy, Diffusion
channel: AI Engineer
url: https://www.youtube.com/watch?v=1S4hx3wgvBE
video_id: 1S4hx3wgvBE
published: '2026-11-26'
duration: '18:03'
topics:
- coding-agents
- agents
- startups-product
- evals
- model-releases
relevance: 2
status: active
superseded_by: []
---

# Stop Building Software Factories — Justin McCarthy, Diffusion

[![Stop Building Software Factories — Justin McCarthy, Diffusion](../assets/thumbs/1S4hx3wgvBE.webp)](https://www.youtube.com/watch?v=1S4hx3wgvBE)

**AI Engineer** · 2026-11-26 · 18:03 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=1S4hx3wgvBE)

## Summary

A conference talk by Justin McCarthy, founder and CEO of Diffusion, arguing against running new, undiscovered ideas through agentic software factories. He advocates brownfield factories: continuous 24/7 agent loops that encode an existing product's 'promises' (features, cost, security) and keep them while making the system faster, cheaper and safer, and that simplify with each model release. With code now abundant, he says engineers should also build a 'demand factory' that uses agents to find what customers will actually buy and fill the company's brand envelope.

## Key insights

- Reserve looping software factories for brownfield work that customers already pay for. Greenfield discovery, where you don't yet know what you want, wastes time and tokens when you industrialize it.
- Model a brownfield product as a set of 'promises': features, cost/price and security that should never regress. Encode each as a feedback loop whose signal comes from runtime usage and support tickets, since a loop without its feedback leg 'amplifies noise'.
- A brownfield factory should run continuously in the background. Commit activity stops following daily and weekly cycles and looks like a steady 24/7 line, as agents keep addressing slowness or insecurity.
- Factories simplify over time with each model and harness release. Skills get shorter and harnesses more general, so a barely-working factory can be expected to get fewer moving parts and higher performance, much like the Raptor 1 to Raptor 2 engine progression.
  - _Relies on:_ Diffusion began its factory work in July of the prior year on the Claude 4 series, before GPT-5 and the initial Codex harness _(as of 2026-11-26)_
- Give a brownfield factory the instruction 'the same but faster, cheaper, safer', staying at a Pareto equilibrium where no dimension is traded for another. 'Better' needs human intent and taste and belongs in discovery mode. McCarthy says standing up such a factory takes about a week.
- Because code is now abundant, the bottleneck has moved to demand. Agents can help prioritize which market questions to ask, synthesize and re-rank answers overnight, and allocate limited experiment bandwidth, for example on price elasticity.

## Tools, models & APIs mentioned

- **Claude** 4 series (model)
- **GPT-5** (model)
- **Codex** (product)
- **Claude Code** (product)
- **Bun** (framework)

## How this applies to AX / design systems

The 'promise' concept maps well onto design-system governance. Accessibility contrast, token consistency, bundle size and API stability of Lit components could each become a continuous agent loop that guards against regressions, which would be worth sketching as an experiment. The greenfield/brownfield split also suggests keeping exploratory AX design out of automated pipelines. Beyond that the talk barely touches UX or developer portals.

_Relevance 2/5: This is mainly engineering-org and product-strategy commentary on agentic software factories, with no UX, design-system or developer-portal content, though the promise/loop framing could carry over to design-system governance._

## Best moments

- [2:07](https://www.youtube.com/watch?v=1S4hx3wgvBE&t=127s): The core claim to stop putting undiscovered ideas through factories
- [5:11](https://www.youtube.com/watch?v=1S4hx3wgvBE&t=311s): Defines 'promises' and feedback loops, with the amplifier analogy
- [8:19](https://www.youtube.com/watch?v=1S4hx3wgvBE&t=499s): Factories simplify over time; the Raptor engine analogy
- [12:53](https://www.youtube.com/watch?v=1S4hx3wgvBE&t=773s): Too much software, not enough demand; introduces the demand factory
- [14:34](https://www.youtube.com/watch?v=1S4hx3wgvBE&t=874s): How agents could power demand discovery and experiment allocation
