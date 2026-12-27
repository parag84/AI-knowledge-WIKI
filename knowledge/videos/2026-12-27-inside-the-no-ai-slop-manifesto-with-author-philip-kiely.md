---
title: Inside the No AI Slop Manifesto (with author Philip Kiely)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=ByHzex844NM
video_id: ByHzex844NM
published: '2026-12-27'
duration: '14:44'
topics:
- ux-for-ai
- coding-agents
- evals
- model-releases
- agents
- agent-memory
- ai-security
- infra-cost
- startups-product
- mcp-tools
relevance: 3
status: active
superseded_by: []
---

# Inside the No AI Slop Manifesto (with author Philip Kiely)

[![Inside the No AI Slop Manifesto (with author Philip Kiely)](../assets/thumbs/ByHzex844NM.webp)](https://www.youtube.com/watch?v=ByHzex844NM)

**Google Cloud Tech** · 2026-12-27 · 14:44 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=ByHzex844NM)

## Summary

An interview on Google Cloud Tech in which Tilde Thurium talks with Philip Kiely, editor of the No AI Slop Manifesto, which began as a Claude draft at the AI Engineer Code speaker dinner and has drawn over 1,000 developer signatures. Kiely argues that review effort should be matched to the importance and nature of the work, and judged by outcome rather than process. He also says review is shifting toward plans, designs, evals, datasets and agent trajectories, and that taste, curated examples and clear personal lines are the best guardrails against slop.

## Key insights

- Match the depth and style of review to the stakes and nature of the artifact. A throwaway website can be checked just by loading it, while mission-critical performance or reliability work needs deep understanding of what is under the hood.
  - _Relies on:_ Manifesto line 20: 'unreviewed output isn't always bad'; one-shot prompts and vibe coding are high-leverage tools _(as of 2026-12-27)_
- As models improve, review moves from line-by-line output checks to plans, designs, evals, datasets, and traces and trajectories of agents. Review becomes a holistic, statistical picture of a system's capabilities.
- Giving a model curated excerpts of your own writing plus templates and brand design elements makes it 'replicate' rather than 'replace' you. Kiely notes that context windows and token costs mean you send excerpts rather than the whole corpus.
  - _Relies on:_ Kiely has published about half a million words of technical content _(as of 2026-12-27)_
- Rigid AI-use policies go out of date quickly. Code review flipped from humans hunting subtle AI bugs in 2025 to models finding niche security vulnerabilities in foundational OS and networking code, so the manifesto deliberately avoids 'only use it for X' rules.
  - _Relies on:_ 2025 paradigm: humans combing AI code for subtle bugs _(as of 2026-12-27)_
- Open-weight models that run locally make systems inspectable down to weights, activations and hidden states, and let teams customize them for domains like law, medicine and finance.
  - _Relies on:_ Gemma 4, 26B parameters, runs on a laptop; Open models named: Gemma, Nemotron, GLM, Kimi _(as of 2026-12-27)_
- Teams should make it socially acceptable to kindly call out slop and people acting as 'a proxy for prompts', because doing so quietly offloads their work onto teammates.
- Google's Modern Web Guidance 1.0 packages web platform expertise, best practices and browser compatibility data as skills for coding agents. It is free and works with common coding agents.
  - _Relies on:_ Modern Web Guidance version 1.0 _(as of 2026-12-27)_

## Tools, models & APIs mentioned

- **Claude** (model)
- **Gemma** 4 (model)
- **Nemotron** (model)
- **GLM** (model)
- **Kimi** (model)
- **Gemini** (model)
- **Modern Web Guidance** 1.0 (other)
- **HumanLayer** (product)
- **Factory** (product)

## How this applies to AX / design systems

The 'review by outcome, not process' principle suggests designing approval UI with risk-tiered review levels, for example a quick 'looks fine, push' path for low-stakes changes and a deep diff or trajectory view for critical ones. The shift to reviewing plans, evals and trajectories argues for components in an AI component library that show agent plans and run traces as first-class review surfaces, not just final outputs. Modern Web Guidance 1.0 is worth trying with Parag's coding agents on Lit / Web Components work to see whether it improves browser compatibility and adherence to platform best practices.

_Relevance 3/5: The 'review by outcome, not process' framing and the shift to reviewing plans and trajectories are useful background for designing agent supervision and approval UX, but the video offers no concrete design patterns._

## Best moments

- [3:39](https://www.youtube.com/watch?v=ByHzex844NM&t=219s): Line 20, 'unreviewed output isn't always bad', and matching review depth to stakes
- [7:17](https://www.youtube.com/watch?v=ByHzex844NM&t=437s): Review shifts to evals, datasets and agent trajectories
- [8:22](https://www.youtube.com/watch?v=ByHzex844NM&t=502s): Curating examples and templates so the model replicates your style rather than replacing you
- [11:56](https://www.youtube.com/watch?v=ByHzex844NM&t=716s): Code review flipped from humans finding AI bugs to models finding security vulnerabilities
