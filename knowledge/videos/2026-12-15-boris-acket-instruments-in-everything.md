---
title: 'Boris Acket: Instruments in Everything'
channel: Claude
url: https://www.youtube.com/watch?v=Aq1eIkQQNfk
video_id: Aq1eIkQQNfk
published: '2026-12-15'
duration: '4:53'
topics:
- coding-agents
- ux-for-ai
relevance: 2
status: active
superseded_by: []
---

# Boris Acket: Instruments in Everything

[![Boris Acket: Instruments in Everything](../assets/thumbs/Aq1eIkQQNfk.webp)](https://www.youtube.com/watch?v=Aq1eIkQQNfk)

**Claude** · 2026-12-15 · 4:53 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=Aq1eIkQQNfk)

## Summary

A short artist profile from Anthropic's Claude channel featuring Boris Acket and his kinetic installation EINDER, where two large fabric sheets are moved by 284 PWM-modulated fans and 120 lights. He describes using Claude Code to build a 3D simulation environment driven by his normal OSC input, with a UI to tune fabric behaviour, plus a GLSL shader that generates synthetic weather inside his control system. The takeaway is a framing of creative work as negotiation between control and surrender, and that clear UIs and parameters let you 'instrumentalize' a chaotic system.

## Key insights

- A non-developer artist used Claude Code to build a bespoke 3D pre-visualisation tool that accepts his existing OSC control signals, so he could sketch fabric motion before physically hanging the piece.
  - _Relies on:_ Claude Code; OSC input; 3D simulation of fabric _(as of 2026-12-15)_
- The simulation includes a tuning UI so parameters can be adjusted until the virtual fabric matches how the real fabric moves, i.e. calibrating a simulator against reality.
- A GLSL shader generated with AI help produces synthetic 'weather' that sits as one layer in the studio's TouchDesigner control system before output to fans as pulse width.
  - _Relies on:_ GLSL shader; TouchDesigner; 284 fans modulated by pulse width; 120 lights; two fabrics _(as of 2026-12-15)_
- Acket argues that being very clear about UIs and parameters is what lets you instrumentalize an unpredictable system: you suggest behaviour but the system 'will do its own thing', a framing directly analogous to supervising agents.
- Physical latency matters to the design: over the 20-metre fabric length, air takes noticeable time to travel top to bottom, so real-time control and actual response are decoupled.
  - _Relies on:_ 20 metre fabric length _(as of 2026-12-15)_

## Tools, models & APIs mentioned

- **Claude Code** (product)
- **TouchDesigner** (product)
- **GLSL** (other)
- **OSC** (protocol)

## How this applies to AX / design systems

Mostly inspirational: the 'control and surrender' / 'negotiation with your artwork' framing is a useful metaphor for AX docs or talks about how much autonomy users hand to agents. The idea of a parameter UI calibrated against real behaviour could inspire a supervision panel pattern where users tune agent autonomy sliders and see simulated outcomes before committing. Little direct impact on design systems, Lit components or developer portals.

_Relevance 2/5: An inspirational creative-coding case study with a light Claude Code mention; the control-vs-surrender theme loosely echoes delegation in agentic UX but offers no concrete patterns for his work._

## Best moments

- [1:10](https://www.youtube.com/watch?v=Aq1eIkQQNfk&t=70s): Specs of the installation: two fabrics, 120 lights, 284 PWM fans, and the uncontrollable material.
- [2:10](https://www.youtube.com/watch?v=Aq1eIkQQNfk&t=130s): 'You enter a state of negotiation with your artwork' — control vs surrender framing.
- [2:43](https://www.youtube.com/watch?v=Aq1eIkQQNfk&t=163s): Describes using Claude Code to build the 3D simulation with OSC input, tuning UI and weather GLSL shader.
- [4:26](https://www.youtube.com/watch?v=Aq1eIkQQNfk&t=266s): Closing question: how much control can you give away and how much do you keep.
