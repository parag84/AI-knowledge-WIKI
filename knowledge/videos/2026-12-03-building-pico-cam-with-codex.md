---
title: Building Pico Cam with Codex
channel: OpenAI
url: https://www.youtube.com/watch?v=RF7Tv4AF4tU
video_id: RF7Tv4AF4tU
published: '2026-12-03'
duration: '11:13'
topics:
- coding-agents
- ux-for-ai
- model-releases
- startups-product
relevance: 3
status: active
superseded_by: []
---

# Building Pico Cam with Codex

[![Building Pico Cam with Codex](../assets/thumbs/RF7Tv4AF4tU.webp)](https://www.youtube.com/watch?v=RF7Tv4AF4tU)

**OpenAI** · 2026-12-03 · 11:13 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=RF7Tv4AF4tU)

## Summary

An OpenAI interview in which Gabriel Chua talks with indie developer Soon about Pico Cam, a tactile, Polaroid-style iPhone camera app that he says he built entirely with Codex. Soon demos the small notch viewfinder, the shake-to-develop animation, saving photos to Apple Wallet, sound effects recorded from real objects, a smooth ultra-wide transition, and Action button / Live Activities capture. He also shows Codex handling unusual inputs: he had it isolate and pitch-shift clicks from a recording of a comb, and he fixed a bug by attaching a phone video of it. The main takeaway is that a designer-minded builder can reach a high level of craft with a coding agent by giving it multimodal inputs (audio, video) and returning to hard features as the models improve.

## Key insights

- Soon says Codex's desktop app UI was his main reason for choosing it, because he prefers working through user interfaces. That suggests the agent's own interface is a deciding factor for adoption among design-oriented users.
  - _Relies on:_ Codex desktop app; Soon used Codex since March/April _(as of 2026-12-03)_
- Coding agents can handle audio asset work. Soon recorded one rake across a comb, then asked Codex to isolate the clicks, randomise them, pitch-shift them and clean them up as iOS sound effects. He says it took about three prompts and replaced manual editing in free audio software.
  - _Relies on:_ Recorded with Voice Memos; About three prompts _(as of 2026-12-03)_
- Showing a bug as a video can stand in for written repro steps. Soon attached an MOV file shot on a second phone, told Codex to look at it frame by frame, and Codex worked on the fix for about 30 minutes on its own.
  - _Relies on:_ MOV video attachment; About 30 minutes of autonomous work; 'Sol Ultrafast' mode at an extra-high setting _(as of 2026-12-03)_
- Soon held back features until newer model versions could build them to his quality bar. One example is the smooth 1× to roughly 0.67× ultra-wide lens transition with a blur, which only became feasible with a recent model he calls 'Astra'.
  - _Relies on:_ Model referred to as 'Astra'; Ultra-wide transition from 1x to about 0.67x; Some features took five months _(as of 2026-12-03)_
- Deliberate tactile design (small viewfinder, shake gesture, haptics, real-object sounds) was the app's differentiator and drove its viral spread. Soon built it to reduce selfie camera-shyness by making the camera feel like a toy.
  - _Relies on:_ Featured by TechCrunch for iPhone Duo; Uses Apple Wallet, AirDrop, Action button, Live Activities _(as of 2026-12-03)_

## Tools, models & APIs mentioned

- **Codex** (product)
- **Astra** (model)
- **Sol Ultrafast** (model)
- **Apple Wallet** (product)
- **Live Activities** (api)
- **Voice Memos** (product)

## How this applies to AX / design systems

The most transferable idea is multimodal delegation. Letting users attach video or audio as the specification of a task is a pattern worth adding to an AX intent-input or attachment component in an AI component library. The observation that the agent's own UI drives adoption among designers supports investing in a polished agent console in a developer portal. Separately, the craft lesson (haptics and sound as feedback) could inspire feedback tokens in a design system, though that is peripheral to his work.

_Relevance 3/5: Useful background on how a UI-focused maker works with a coding agent, but it is a consumer iOS craft story with no direct bearing on AX patterns, design systems or developer portals._

## Best moments

- [1:12](https://www.youtube.com/watch?v=RF7Tv4AF4tU&t=72s): Why Soon chose Codex: the desktop UI suits a designer
- [5:27](https://www.youtube.com/watch?v=RF7Tv4AF4tU&t=327s): Comb recording turned into filter clicks by Codex
- [6:46](https://www.youtube.com/watch?v=RF7Tv4AF4tU&t=406s): Holding back features until newer models could deliver them
- [9:53](https://www.youtube.com/watch?v=RF7Tv4AF4tU&t=593s): Showing Codex a bug through a video attachment
