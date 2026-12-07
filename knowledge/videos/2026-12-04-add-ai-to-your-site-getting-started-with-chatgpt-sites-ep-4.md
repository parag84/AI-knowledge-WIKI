---
title: Add AI to your Site | Getting Started with ChatGPT Sites · Ep. 4
channel: OpenAI
url: https://www.youtube.com/watch?v=7WAElql7uJM
video_id: 7WAElql7uJM
published: '2026-12-04'
duration: '3:14'
topics:
- startups-product
- mcp-tools
- infra-cost
- ux-for-ai
- agents
- model-releases
relevance: 2
status: active
superseded_by: []
---

# Add AI to your Site | Getting Started with ChatGPT Sites · Ep. 4

[![Add AI to your Site | Getting Started with ChatGPT Sites · Ep. 4](../assets/thumbs/7WAElql7uJM.webp)](https://www.youtube.com/watch?v=7WAElql7uJM)

**OpenAI** · 2026-12-04 · 3:14 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=7WAElql7uJM)

## Summary

A short OpenAI tutorial (episode 4 of Getting Started with ChatGPT Sites) on adding OpenAI API capabilities into a Site built with ChatGPT. Gabriel shows using the OpenAI Developers plugin in ChatGPT to set up an API Platform account and API key, explains pay-as-you-go API billing versus ChatGPT plans, and demos example Sites like a comic-book photo booth, menu translation, receipt extraction and a customer-facing agent. The takeaway is to let ChatGPT guide integration and model choice against latency, quality and cost, while only adding AI where it genuinely adds value to a workflow.

## Key insights

- ChatGPT can act as a guided onboarding layer for an API platform: tagging the OpenAI Developers plugin walks users through account creation, connecting it to ChatGPT and generating an API key, with the plugin helping keep the key secure.
  - _Relies on:_ OpenAI Developers plugin in ChatGPT; Requires an OpenAI API Platform account; Plugin guides API key creation _(as of 2026-12-04)_
- API billing is pay-as-you-go, distinct from the quota/allowance of a ChatGPT subscription, which is a point of confusion worth explaining explicitly when consumers start building with the API.
  - _Relies on:_ OpenAI API billing is pay-as-you-go; ChatGPT plans use a quota or allowance _(as of 2026-12-04)_
- A prompt like 'build a Site where guests upload a photo, choose a style and generate a comic book version' produces a working image-generation app; adding Sign in with ChatGPT lets returning visitors see previous generations.
  - _Relies on:_ OpenAI image generation models; Sign in with ChatGPT _(as of 2026-12-04)_
- Small businesses can embed a visitor-facing agent built with the Agents API to help users find relevant services or products.
  - _Relies on:_ OpenAI Agents API _(as of 2026-12-04)_
- The recommended model-selection approach is to tell ChatGPT your constraints (response time, quality, budget) and let it recommend a model, backed by the OpenAI Developers documentation.
  - _Relies on:_ Models differ in price, strengths, quality and response time _(as of 2026-12-04)_

## Tools, models & APIs mentioned

- **ChatGPT Sites** (product)
- **OpenAI Developers plugin** (product)
- **OpenAI API** (api)
- **Agents API** (api)
- **Sign in with ChatGPT** (product)
- **OpenAI image generation models** (model)

## How this applies to AX / design systems

Mostly a reference for developer-portal onboarding: the conversational, plugin-guided flow for creating an account and API key is a pattern worth comparing against traditional 'Get API key' doc pages. The billing explainer and constraint-based model recommender suggest portal components like a 'choose a model' wizard (latency/quality/cost sliders) and a plain-language billing callout. Beyond that it barely applies to AX or design-system work.

_Relevance 2/5: A beginner-level product walkthrough of a no-code AI integration flow; touches developer onboarding and API key UX but offers little Parag can directly apply to AX or design systems._

## Best moments

- [0:30](https://www.youtube.com/watch?v=7WAElql7uJM&t=30s): Plugin-guided API account and key setup inside ChatGPT, including key security.
- [1:02](https://www.youtube.com/watch?v=7WAElql7uJM&t=62s): Pay-as-you-go API billing vs ChatGPT subscription explained.
- [1:34](https://www.youtube.com/watch?v=7WAElql7uJM&t=94s): Comic book photo booth demo and Sign in with ChatGPT for persistence.
- [2:34](https://www.youtube.com/watch?v=7WAElql7uJM&t=154s): Model selection by stating latency, quality and cost constraints; 'not every feature needs AI'.
