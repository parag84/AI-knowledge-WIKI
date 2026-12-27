---
title: The future of game development
channel: OpenAI
url: https://www.youtube.com/watch?v=Fe1KhJWR-UI
video_id: Fe1KhJWR-UI
published: '2026-12-21'
duration: '4:13'
topics:
- coding-agents
- startups-product
- model-releases
relevance: 2
status: active
superseded_by: []
---

# The future of game development

[![The future of game development](../assets/thumbs/Fe1KhJWR-UI.webp)](https://www.youtube.com/watch?v=Fe1KhJWR-UI)

**OpenAI** · 2026-12-21 · 4:13 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=Fe1KhJWR-UI)

## Summary

A short OpenAI showcase video about building two games in two weeks using its models and Codex, one adapted from the in-production Critterz film and one (Bite Size Town) built in Unreal Engine. The team demonstrates feeding film clips to the model to translate scenes into a game world, building a custom Character Studio tool from scratch in Codex, and prototyping many game ideas in parallel. The takeaway is that domain experts steering AI models enable rapid parallel prototyping and a two-way creative loop between game and film, letting teams focus on creativity.

## Key insights

- The team built a bespoke internal tool, Character Studio, from scratch in Codex to preview character animations by emotional state (e.g. calm vs. joyful walk) derived from film footage.
  - _Relies on:_ Character Studio built with Codex; Animations sourced from Critterz film clips _(as of 2026-12-21)_
- Passing film clips to the model let it understand scene content well enough to translate locations and characters into a 3D game world, with all locations first designed by human artists.
  - _Relies on:_ Critterz film by Native Foreign and Amersia; Characters originated with DALL·E 2 _(as of 2026-12-21)_
- AI made it practical to prototype many game ideas in parallel rather than locking into one early, and tangible prototypes or concept art were what got the wider team to understand and build on an idea.
  - _Relies on:_ Two games built in two weeks _(as of 2026-12-21)_
- The team said Unreal Engine's live editing environment made it easy to iterate quickly with Codex. They also found that simple mechanics, such as a clock with one hinge and one axis of movement, turned out to be the most fun.
  - _Relies on:_ Unreal Engine; Bite Size Town _(as of 2026-12-21)_
- The speakers contrast 2023, when they were trying to get models to reliably click a button, with now, when models produce polished, animated 3D objects and work with VFX, particle systems and physics engines given lots of test-time compute.
  - _Relies on:_ GPT-Ada described as first model in OpenAI Voyager (per description) _(as of 2026-12-21)_

## Tools, models & APIs mentioned

- **Codex** (product)
- **Unreal Engine** (framework)
- **DALL·E** 2 (model)
- **GPT-Ada** (model)

## How this applies to AX / design systems

This barely applies directly to his work. The one transferable pattern is using a coding agent to spin up a throwaway, domain-specific internal tool, like Character Studio. For a design system, that could be a Codex-built token or component-state previewer showing a Lit component across its states, similar to the calm/joyful variants in the video. The parallel-prototyping point also supports testing several AX interaction concepts side by side before committing to one.

_Relevance 2/5: A promotional game-dev case study with only indirect lessons on internal tooling and parallel prototyping, nothing specific to AX, design systems or developer portals._

## Best moments

- [1:05](https://www.youtube.com/watch?v=Fe1KhJWR-UI&t=65s): Character Studio built from scratch in Codex, previewing animations by emotional state
- [1:35](https://www.youtube.com/watch?v=Fe1KhJWR-UI&t=95s): Game prototype feeds back into the film: dropped cave concept art restored
- [2:09](https://www.youtube.com/watch?v=Fe1KhJWR-UI&t=129s): Parallel prototyping of ideas instead of locking into one
- [3:42](https://www.youtube.com/watch?v=Fe1KhJWR-UI&t=222s): 2023 button-clicking contrasted with today's polished 3D output via test-time compute
