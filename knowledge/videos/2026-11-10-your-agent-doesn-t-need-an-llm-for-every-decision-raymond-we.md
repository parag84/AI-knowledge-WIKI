---
title: Your Agent Doesn't Need an LLM for Every Decision - Raymond Weitekamp, OpenProse
channel: AI Engineer
url: https://www.youtube.com/watch?v=hFNbPmzzcEs
video_id: hFNbPmzzcEs
published: '2026-11-10'
duration: '51:48'
topics:
- agents
- ux-for-ai
- mcp-tools
- infra-cost
- rag
- coding-agents
relevance: 4
status: active
superseded_by: []
---

# Your Agent Doesn't Need an LLM for Every Decision - Raymond Weitekamp, OpenProse

[![Your Agent Doesn't Need an LLM for Every Decision - Raymond Weitekamp, OpenProse](../assets/thumbs/hFNbPmzzcEs.webp)](https://www.youtube.com/watch?v=hFNbPmzzcEs)

**AI Engineer** · 2026-11-10 · 51:48 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=hFNbPmzzcEs)

## Summary

A talk by Raymond Weitekamp (OpenProse) introducing Recursive Decision Models (RDMs), which apply the recursive language model (RLM) harness pattern to fast 'System One' decision/classifier models like Type Safe's Jev. He demos decisions-all-the-way-down examples (Galton board, hierarchical product search, recursive image zoom, Factorio play) and a smart-home demo where decision models and LLMs share a 'map' interface, plus an 'arbiter' that gates parallel speculative decisions. The takeaway is that many tasks assumed to need reasoning can be done by architected trees of tiny fast decisions, pointing toward real-time, voice-first 'Operating System One' interfaces like his upcoming oSo computer-use agent.

## Key insights

- RDMs follow three rules: context stays outside the model and code slices it, a decision can call another decision up to a max depth, and the system must work with no generative model while still composing with LLMs and agents.
  - _Relies on:_ Recursive Decision Models (RDM) by Raymond Weitekamp; Derived from Recursive Language Models (RLM) from MIT (Alex Zhang and Omar's group) _(as of 2026-11-10)_
- Hierarchical search over a large taxonomy can be done by having a decision model pick the next sub-category at each layer instead of loading all options into context, effectively 'beam search without the beam', with greedy vs top-k choices made in code.
  - _Relies on:_ Type Safe launch cookbook used a Shopify taxonomy of ~12,000 product categories; Example query: 'laptop backpack' _(as of 2026-11-10)_
- Decision models and LLMs can cooperate through a shared 'map': named pointers with short descriptions and underlying functions; the decision model only selects entries, while the LLM adds or edits entries (e.g. learning that 'movie time' = TV on + lights off).
  - _Relies on:_ Adapted from Type Safe's smart home demo; High-level intents like 'we're off to bed' or 'let's watch a film' are decomposed into device actions _(as of 2026-11-10)_
- Because decision models are fast and cheap enough to run in parallel speculatively, an 'arbiter' is needed to gate which decision may write to shared state, analogous to concurrent reads with write locks, and to decide when a smaller model has earned enough trust to act.
  - _Relies on:_ Inspired by Alex Zhang's work on speculative programmatic tool calling _(as of 2026-11-10)_
- In the Earshot demo a teacher model supervises a tiny on-the-fly audio classifier working on 40-100 ms slices, and the RDM decides when to trust it, reducing voice-command latency to about 45 ms.
  - _Relies on:_ Earshot built with Chai (ChucK AI), successor to Wekinator; ~45 millisecond response achieved; Uses Philip Glass's Einstein on the Beach Knee Play 1 as input _(as of 2026-11-10)_
- Computer use may not need frontier reasoning models if all available actions on screen (e.g. DOM interactive elements, hotkeys) are enumerated and navigated by a tree of fast decisions; oSo is a decision-first computer-use agent that delegates generative work to Claude Code or Codex.
  - _Relies on:_ oSo (oso.computer) is waitlist-only, voice is the first input; Jev cannot generate text (part of Type Safe's API key quiz) _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **Jev** (model)
- **Type Safe** (product)
- **Recursive Language Models (RLM)** (framework)
- **RDM** (sdk)
- **DSPy** (framework)
- **Wekinator** (product)
- **Chai (ChucK AI)** (framework)
- **oSo** (product)
- **Hunch** (product)
- **EmbeddingGemma** (model)
- **WebGPU** (api)
- **Claude Code** (product)
- **Codex** (product)

## How this applies to AX / design systems

The 'map' pattern is a concrete design-system idea: a registry of named, described actions that both a fast classifier and an LLM can read and extend maps neatly onto a declarative action/intent component catalogue for intent-driven UIs. The arbiter's 'trust earned over time' gating suggests AX patterns for showing which actor (fast model vs LLM vs human) made a decision and for progressive autonomy in approval UI. A Lit component experiment could enumerate a page's interactive elements as a decision map and let a lightweight classifier route voice intents to them, with a visible confidence/arbiter indicator.

_Relevance 4/5: The decision-first agent pattern, shared action 'map', arbiter trust-gating and voice-first computer use directly inform how Parag could design delegation, supervision and intent-driven interfaces for agents._

## Best moments

- [21:21](https://www.youtube.com/watch?v=hFNbPmzzcEs&t=1281s): Factorio played by an RDM with no generative model
- [28:49](https://www.youtube.com/watch?v=hFNbPmzzcEs&t=1729s): The 'map' shared interface between decision models and LLMs in the smart home demo
- [32:19](https://www.youtube.com/watch?v=hFNbPmzzcEs&t=1939s): The arbiter for gating parallel speculative decisions
- [44:43](https://www.youtube.com/watch?v=hFNbPmzzcEs&t=2683s): Earshot demo: RDM learning when to trust a tiny audio model, latency dropping to ~45 ms
- [48:09](https://www.youtube.com/watch?v=hFNbPmzzcEs&t=2889s): oSo vision: decision-first, voice-driven computer use and critique of default interfaces
