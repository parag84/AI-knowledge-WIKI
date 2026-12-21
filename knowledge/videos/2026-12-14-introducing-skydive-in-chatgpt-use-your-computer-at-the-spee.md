---
title: 'Introducing Skydive in ChatGPT: Use your computer at the speed of thought'
channel: OpenAI
url: https://www.youtube.com/watch?v=suIHOhNhgao
video_id: suIHOhNhgao
published: '2026-12-14'
duration: '23:14'
topics:
- agents
- ux-for-ai
- ai-security
- model-releases
- evals
- startups-product
relevance: 4
status: active
superseded_by: []
---

# Introducing Skydive in ChatGPT: Use your computer at the speed of thought

[![Introducing Skydive in ChatGPT: Use your computer at the speed of thought](../assets/thumbs/suIHOhNhgao.webp)](https://www.youtube.com/watch?v=suIHOhNhgao)

**OpenAI** · 2026-12-14 · 23:14 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=suIHOhNhgao)

## Summary

OpenAI's launch livestream introduces Skydive (the transcript also renders it as Skyvern or Skydio), a real-time, voice-driven computer-use mode in the ChatGPT Mac app that sees the screen and acts as you talk. The team demos fine-grained and high-level voice control across 2048, Gmail, Excalidraw, Finder, Photo Booth, Illustrator and Premiere, explains the interleaved audio, video and reasoning architecture, and covers accessibility, a rebuilt two-stage safety stack and privacy. The main takeaway is that low latency turns computer use from turn-based delegation into continuous, steerable collaboration, which changes the interaction model, the safety checkpoints and the confirmation UX.

## Key insights

- Skydive replaces turn-based computer use (screenshot, decide, act, repeat) with continuous interleaved streams: native audio and desktop video go straight into a frontier reasoning model while it thinks and acts. This lets users steer at granular ('press left') or task level in real time.
  - _Relies on:_ Native audio input interleaved with thinking; Continuous desktop video stream interleaved with audio and thinking; Available in the ChatGPT app on Mac _(as of 2026-12-14)_
- Even in a fast voice-driven flow, consequential actions stay gated: the agent drafted the email but waited for explicit confirmation before sending. Safety review latency was tuned so that actions like sending a payment don't stall for long.
  - _Relies on:_ Agent waited for user confirmation before pressing send in Gmail _(as of 2026-12-14)_
- Safety uses a two-stage system. A larger-than-usual probe classifier reads the model's internal activations in real time and flags actions, and only flagged actions go to a slower second reasoning system. The design trades recall, which is critical because anything the probe misses gets no second look, against false positives, which add latency.
  - _Relies on:_ Stage 1: activation probe classifier running in real time; Stage 2: reasoning reviewer for flagged actions only; Paired with new model safety instructions _(as of 2026-12-14)_
- The agent can draw and annotate anywhere on the screen, for example sketching Swiss-railway-clock ideas as a checklist and ticking items off as it implements them in Illustrator. This makes its plan and progress visible directly in the user's workspace.
  - _Relies on:_ Demoed in Adobe Illustrator and Excalidraw _(as of 2026-12-14)_
- On OSWorld, tasks that take a human about 2 hours take Skydive just under 2 minutes, a claimed speedup of over 50x versus humans and 5x versus Terra in ChatGPT. In a moving-target clicking test, the 'fastest' mode exceeds 300 clicks per minute, about 26x Terra in ChatGPT, and the default mode is about 17x.
  - _Relies on:_ Based on the Terra model (stated as 6.1 and as 6.4 in the transcript); OSWorld: ~2h human vs under 2 min; Two speed modes: fastest and default; 300+ clicks/min in fastest mode _(as of 2026-12-14)_
- Privacy is positioned as a product feature: the live screen video and microphone audio are not retained or used for training. Access launches on Pro and Business Premium plans on Mac first, with a holiday promotion for Plus and Business Standard users.
  - _Relies on:_ No retention of video or audio feed; No training on screen or audio data; Pro and Business Premium on Mac at launch; Windows and Europe coming _(as of 2026-12-14)_

## Tools, models & APIs mentioned

- **Skydive (ChatGPT)** (product)
- **Terra** 6.1 / 6.4 (inconsistent in transcript) (model)
- **GPT-6** (model)
- **OSWorld** (other)
- **Excalidraw** (product)
- **Adobe Illustrator** (product)
- **Adobe Premiere** (product)
- **Gmail** (product)

## How this applies to AX / design systems

Skydive is a reference for a 'steer-while-it-acts' AX pattern, where users interrupt, refine and redirect an agent mid-execution rather than approving discrete turns. Parag could prototype components for it: an always-on voice and live status indicator, an on-canvas annotation or checklist overlay showing the agent's plan, and an inline confirmation gate for irreversible actions like send or pay. The two-stage safety design suggests a UI state for actions 'under review' with expected latency. Accessibility-first voice control is also worth noting for design-system guidance on agent-operable, well-labelled UIs.

_Relevance 4/5: Real-time, voice-steerable computer use with on-screen annotation and confirmation gates is a concrete new agentic interaction model that Parag should study for AX patterns, though it is a consumer product rather than a design-system tool._

## Best moments

- [2:09](https://www.youtube.com/watch?v=suIHOhNhgao&t=129s): Starts Skydive and shows granular voice steering in 2048
- [4:14](https://www.youtube.com/watch?v=suIHOhNhgao&t=254s): Agent waits for explicit confirmation before sending the email
- [4:48](https://www.youtube.com/watch?v=suIHOhNhgao&t=288s): Ryan explains the interleaved audio, video and reasoning architecture and how it ignores background talk
- [9:31](https://www.youtube.com/watch?v=suIHOhNhgao&t=571s): Fast error recovery, and using unfamiliar software by reading manuals or the UI
- [16:57](https://www.youtube.com/watch?v=suIHOhNhgao&t=1017s): Safety team explains why real time broke turn-based checks and describes the probe plus reasoning-reviewer design
