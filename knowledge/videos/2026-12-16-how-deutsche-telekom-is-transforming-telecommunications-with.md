---
title: How Deutsche Telekom is transforming telecommunications with OpenAI
channel: OpenAI
url: https://www.youtube.com/watch?v=AcJdHN6pkE8
video_id: AcJdHN6pkE8
published: '2026-12-16'
duration: '3:07'
topics:
- ux-for-ai
- startups-product
- model-releases
- evals
- infra-cost
relevance: 2
status: active
superseded_by: []
---

# How Deutsche Telekom is transforming telecommunications with OpenAI

[![How Deutsche Telekom is transforming telecommunications with OpenAI](../assets/thumbs/AcJdHN6pkE8.webp)](https://www.youtube.com/watch?v=AcJdHN6pkE8)

**OpenAI** · 2026-12-16 · 3:07 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=AcJdHN6pkE8)

## Summary

A short OpenAI customer-story video showing how Deutsche Telekom embedded real-time speech translation directly into phone calls on its network, built with OpenAI models and Codex. The speakers describe moving from a turn-by-turn, imperfect OpenAI demo to a network-level feature, citing real-world challenges like accents, volume, mid-sentence changes and interruptions, and a co-development process where model and integration evolved in parallel. The takeaway is that demo-to-production for voice AI is hard because of conversational messiness, and close vendor partnership compressed what used to be a year-plus product cycle.

## Key insights

- Deutsche Telekom placed real-time translation inside the phone network itself, so callers don't need a separate app. Each person speaks their own language and the other party hears a translation.
  - _Relies on:_ Deutsche Telekom; OpenAI models; Example: Czech speaker to German listener _(as of 2026-12-16)_
- The original OpenAI translation demo was turn-by-turn and imperfect, yet still convincing enough to start a production effort. This shows how a rough demo can justify an early bet.
  - _Relies on:_ Initial OpenAI demo translated calls turn by turn _(as of 2026-12-16)_
- In live calls, translation quality depends on accents, loud or quiet speech, people changing their minds mid-sentence, and interruptions. Translation UX has to be designed and tested against these failure modes, not against clean A-to-B speech.
- Deutsche Telekom co-developed the feature with OpenAI while the model was still being built, feeding back network integration findings. The team credits this with lower latency and better translation quality, compared with its older cycle of a year or more.
  - _Relies on:_ Previous telco product cycle: a year or more; Latency fell and translation quality improved during co-development _(as of 2026-12-16)_

## Tools, models & APIs mentioned

- **Codex** (product)
- **OpenAI real-time translation models** (model)

## How this applies to AX / design systems

This applies only loosely. The useful lesson is that invisible, embedded AI (translation inside an existing call rather than a new app) is a strong intent-driven pattern. The list of conversational failure modes (interruptions, mid-sentence corrections) is a good checklist for voice or streaming-output components in an AI component library.

_Relevance 2/5: A marketing case study on in-call translation with little detail on interaction design, components or developer tooling relevant to Parag's AX and design-system work._

## Best moments

- [0:30](https://www.youtube.com/watch?v=AcJdHN6pkE8&t=30s): The first OpenAI demo was turn-by-turn and imperfect but still sparked the idea of putting translation in the network.
- [1:01](https://www.youtube.com/watch?v=AcJdHN6pkE8&t=61s): Why translation was embedded directly in the call instead of a separate app.
- [1:31](https://www.youtube.com/watch?v=AcJdHN6pkE8&t=91s): Real-world conversational factors that break the experience when moving from demo to production.
- [2:02](https://www.youtube.com/watch?v=AcJdHN6pkE8&t=122s): How co-development with OpenAI drove down latency and improved quality.
