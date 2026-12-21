---
title: 'Cooking with Codex: Ep. 2'
channel: OpenAI
url: https://www.youtube.com/watch?v=JlOGuapN_5k
video_id: JlOGuapN_5k
published: '2026-12-01'
duration: '7:10'
topics:
- model-releases
- agents
- mcp-tools
- coding-agents
- evals
relevance: 2
status: active
superseded_by:
- 2026-12-18-what-s-new-with-gpt-6-3-astra
---

# Cooking with Codex: Ep. 2

[![Cooking with Codex: Ep. 2](../assets/thumbs/JlOGuapN_5k.webp)](https://www.youtube.com/watch?v=JlOGuapN_5k)

**OpenAI** · 2026-12-01 · 7:10 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=JlOGuapN_5k)

## Summary

A light-hearted OpenAI cooking-show episode where hosts make a grilled cheese while recapping recent releases and showing an AI-built virtual grilled cheese simulator. They briefly cover ChatGPT Images 2.6 (with GIFs), the Decisions API for fast classification, GPT-6.2 Astra and Sol, and GPT-6.1 Terra, then a guest demos a camera-guided robot arm painting, followed by community hardware projects. The main takeaway is that improved world/visual understanding in these models is enabling computer use and robotics, but the episode is mostly entertainment with thin technical detail.

## Key insights

- The Decisions API takes an image or text input and quickly returns a classification as a numeric value, a yes/no, or a true/false judgement, positioning it as a lightweight classifier endpoint.
  - _Relies on:_ Decisions API; inputs: image or text; outputs: numerical value, yes-no, or true/false _(as of 2026-12-01)_
- ChatGPT Images 2.6 is described as faster and more precise than before and adds GIF generation.
  - _Relies on:_ ChatGPT Images 2.6; supports GIFs _(as of 2026-12-01)_
- ~~GPT-6.2 Astra is pitched as frontier on 'Agents last exam' and other benchmarks, while Sol is positioned as the daily driver for coding and knowledge work.~~ ~~superseded~~ → replaced by [What’s new with GPT-6.3 Astra?](../videos/2026-12-18-what-s-new-with-gpt-6-3-astra.md): GPT-6.3 Astra (Codex Persistent mode) replaces GPT-6.2 Astra as OpenAI's frontier coding model
  - _Relies on:_ GPT-6.2 Astra; Sol; Agents last exam benchmark _(as of 2026-12-01)_
- GPT-6.1 Terra is designed for visual tasks and is claimed to be very strong at computer use, with uses ranging from image segmentation to robotics.
  - _Relies on:_ GPT-6.1 Terra; computer use; image segmentation; robotics _(as of 2026-12-01)_
- The guest claims Astra's 3D world understanding lets it drive an arbitrary robot arm with just a few cameras, without detailed knowledge of the arm, by trying actions and observing results.
  - _Relies on:_ Astra; robot arm with a few cameras; tasks: painting, picking up objects, stacking blocks _(as of 2026-12-01)_

## Tools, models & APIs mentioned

- **Codex** (product)
- **ChatGPT Images** 2.6 (product)
- **Decisions API** (api)
- **GPT-6.2 Astra** 6.2 (model)
- **Sol** (model)
- **GPT-6.1 Terra** 6.1 (model)
- **Raspberry Pi** (other)

## How this applies to AX / design systems

This episode barely applies to Parag's work. The only light connection is the Decisions API's constrained output shapes (number, yes/no, true/false), which could inform a small 'classification result' or confidence-badge component in an AI component library or a developer portal quickstart.

_Relevance 2/5: General model and API release news with only indirect bearing on agentic UX, design systems or developer portals._

## Best moments

- [1:04](https://www.youtube.com/watch?v=JlOGuapN_5k&t=64s): Recap of new releases, ChatGPT Images 2.6 with GIFs
- [1:34](https://www.youtube.com/watch?v=JlOGuapN_5k&t=94s): Decisions API explanation and output types
- [2:06](https://www.youtube.com/watch?v=JlOGuapN_5k&t=126s): 30-second pitch of GPT-6.2 Astra and Sol
- [3:08](https://www.youtube.com/watch?v=JlOGuapN_5k&t=188s): GPT-6.1 Terra and robot arm control via cameras
