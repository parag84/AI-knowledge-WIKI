---
title: What’s new with GPT-6.3 Astra?
channel: OpenAI
url: https://www.youtube.com/watch?v=2Lx_Bgd7ILo
video_id: 2Lx_Bgd7ILo
published: '2026-12-18'
duration: '4:06'
topics:
- model-releases
- coding-agents
- ux-for-ai
- agents
- evals
- infra-cost
relevance: 3
status: active
superseded_by: []
---

# What’s new with GPT-6.3 Astra?

[![What’s new with GPT-6.3 Astra?](../assets/thumbs/2Lx_Bgd7ILo.webp)](https://www.youtube.com/watch?v=2Lx_Bgd7ILo)

**OpenAI** · 2026-12-18 · 4:06 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=2Lx_Bgd7ILo)

## Summary

A short OpenAI launch video walking through five headline improvements in GPT-6.3 Astra, now available in ChatGPT, Codex and the API. It demos better long-conversation instruction following, native sound-and-motion video understanding, evidence-weighing reasoning, stronger visual design and website building, and a new persistent mode in Codex for hours-long tasks. The main takeaway is that the model is pitched as both more capable at design and coding and cheaper to use, with about 3× the included usage versus GPT-6.2 Astra on the same plans.

## Key insights

- GPT-6.3 Astra is claimed to retain prior feedback across long conversations and to better judge when to ask a follow-up question versus proceed with enough context. That bears directly on how often an agent interrupts the user for clarification.
  - _Relies on:_ GPT-6.3 Astra; available in ChatGPT, Codex and the API _(as of 2026-12-18)_
- In OpenAI's own comparison, reviewers preferred GPT-6.3 Astra's website designs over GPT-6.2 Astra's nearly four out of five times across 855 identical website prompts.
  - _Relies on:_ 855 website prompts; preferred nearly 4 out of 5 times; GPT-6.3 Astra vs GPT-6.2 Astra _(as of 2026-12-18)_
- The model is claimed to have better taste in typography, color, spacing and layout, and to keep a consistent visual style across a whole presentation. It is also said to produce responsive layouts and polished interactive elements.
  - _Relies on:_ GPT-6.3 Astra _(as of 2026-12-18)_
- Codex adds a persistent mode that gives GPT-6.3 Astra more time than a single request. In that mode it can work for hours, checking its progress and trying alternative approaches.
  - _Relies on:_ persistent mode in Codex; GPT-6.3 Astra _(as of 2026-12-18)_
- GPT-6.3 Astra can process sound and motion in video directly. In the demo it used hit sounds and ball movement from a single-camera tennis rally to estimate net clearance and bounce location.
  - _Relies on:_ native sound and motion processing in video _(as of 2026-12-18)_
- When sources conflict, the model is said to go back to the original data, question its assumptions and state what it still needs to check. That is a transparency behaviour worth surfacing in the UI.
  - _Relies on:_ GPT-6.3 Astra _(as of 2026-12-18)_
- Users on ChatGPT Plus, Pro and eligible Business plans get about 3× the included usage with GPT-6.3 Astra compared with GPT-6.2 Astra at Standard speed, on the same plan.
  - _Relies on:_ ~3× included usage; Plus, Pro, eligible Business plans; compared to GPT-6.2 Astra at Standard speed _(as of 2026-12-18)_

## Tools, models & APIs mentioned

- **GPT-6.3 Astra** 6.3 (model)
- **GPT-6.2 Astra** 6.2 (model)
- **ChatGPT** (product)
- **Codex** (product)
- **OpenAI API** (api)

## How this applies to AX / design systems

Codex's persistent mode, where an agent works for hours and checks its own progress, is a concrete case for long-running-task UI in the AI component library. Useful components would be progress checkpoints, an "approaches tried" log and resumable supervision views. The claim that the model knows when to ask versus proceed suggests a clarification-request component pattern worth specifying. The design-taste claims justify an experiment: prompt GPT-6.3 Astra to generate Lit components constrained by your design tokens, then measure token adherence against the 855-prompt preference claim.

_Relevance 3/5: This is a model release with claimed gains in visual design taste, responsive website generation and long-running Codex agents. Those touch Parag's design and AX work, but the video gives only marketing-level detail._

## Best moments

- [0:00](https://www.youtube.com/watch?v=2Lx_Bgd7ILo&t=0s): Overview, plus long-conversation feedback retention and when to ask follow-up questions
- [1:00](https://www.youtube.com/watch?v=2Lx_Bgd7ILo&t=60s): Reasoning over conflicting sources and stating what it still needs to check, a transparency pattern
- [1:31](https://www.youtube.com/watch?v=2Lx_Bgd7ILo&t=91s): Visual design taste in typography, spacing and layout, plus the 855-prompt website preference result
- [3:02](https://www.youtube.com/watch?v=2Lx_Bgd7ILo&t=182s): Persistent mode in Codex for hours-long agent work, then the 3× usage pricing note
