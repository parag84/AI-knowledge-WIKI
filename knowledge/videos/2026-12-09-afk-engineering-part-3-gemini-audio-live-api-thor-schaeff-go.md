---
title: 'AFK Engineering (Part 3): Gemini Audio & Live API — Thor Schaeff, Google DeepMind'
channel: AI Engineer
url: https://www.youtube.com/watch?v=G1vNAkHrKIQ
video_id: G1vNAkHrKIQ
published: '2026-12-09'
duration: '40:27'
topics:
- ux-for-ai
- agents
- mcp-tools
- model-releases
- coding-agents
- evals
- infra-cost
relevance: 4
status: active
superseded_by: []
---

# AFK Engineering (Part 3): Gemini Audio & Live API — Thor Schaeff, Google DeepMind

[![AFK Engineering (Part 3): Gemini Audio & Live API — Thor Schaeff, Google DeepMind](../assets/thumbs/G1vNAkHrKIQ.webp)](https://www.youtube.com/watch?v=G1vNAkHrKIQ)

**AI Engineer** · 2026-12-09 · 40:27 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=G1vNAkHrKIQ)

## Summary

A Google DeepMind developer-experience talk by Thor Schaeff showing Gemini audio understanding, smart transcription, TTS voice design, the Gemini Live API and Lyria music generation as ways to add voice to remote managed agents. The core demo pairs a real-time native-audio Live model in the client with tool calls that kick off work in a managed agent sandbox, injecting the agent's streamed progress back into the conversation as narration. The takeaway is that voice is a viable delegation interface, but cascaded STT-LLM-TTS pipelines still win today where observability, guardrails and tool-call reliability matter.

## Key insights

- Smart transcription returns both a verbatim transcript and an intent-level 'what they meant' transcript that collapses self-corrections (e.g. a changed coffee order), which suits voice notes sent to coding agents.
  - _Relies on:_ Gemini 3.5 Transcribe with smart transcription mode; Used in Antigravity voice notes and the Gemini macOS app (hold FN key) _(as of 2026-12-09)_
- Managed agents currently accept only text and images, so audio must be added as skills: give the Linux sandbox a script, Gemini API dev skills and a stored API credential to transcribe incoming voice notes (e.g. from Telegram/WhatsApp) and generate spoken replies.
  - _Relies on:_ Managed agents lack native audio input; Gemini API dev skills; Credentials API for storing Gemini API key _(as of 2026-12-09)_
- Custom voices can be designed from a text prompt in AI Studio (three candidates per generation), saved as a voice ID tied to the generating API key, and reused via the API; prompts must be very specific (e.g. state the spoken language) or results drift.
  - _Relies on:_ Gemini 3.8 Flash TTS and 3.8 Flash Lite TTS; Over a thousand prebuilt voices; Designed voices do not yet work with the Live model _(as of 2026-12-09)_
- The Gemini Live API is a stateful WebSocket accepting text, audio and video frames and returning transcript plus real-time audio; the extended-thinking variant offloads reasoning to a background text model so the foreground voice stays conversational while work proceeds.
  - _Relies on:_ Gemini 3.8 Live and 3.8 Live extended thinking; ai.studio/live; Ephemeral tokens enable direct client-side connection and client-side tool calls _(as of 2026-12-09)_
- In blind human-preference arena Elo for voice agents, the extended-thinking Live variant scored lower than the plain Live model, suggesting conversational fluidity outweighs raw intelligence in voice UX.
  - _Relies on:_ Arena preference Elo blind comparison of voice agents _(as of 2026-12-09)_
- Recommended architecture: client connects directly to Gemini Live, uses tool calls to trigger the remote managed agent, and injects the agent's streamed thinking/progress ('editing this file', 'these are the PRs') back into the conversation for live narration.
  - _Relies on:_ Shipped as real-time voice in Antigravity; github.com/google-gemini/gemini-live-api-examples _(as of 2026-12-09)_
- For enterprise use, cascaded voice pipelines remain preferable because each stage can be benchmarked, swapped and observed and responses can be rewritten in real time; native audio models lag on observability, guardrails and tool-call reliability, not just latency.

## Tools, models & APIs mentioned

- **Gemini Transcribe** 3.5 (model)
- **Gemini Flash TTS** 3.8 (model)
- **Gemini Flash Lite TTS** 3.8 (model)
- **Gemini Live** 3.8 (model)
- **Gemini Live API** (api)
- **Lyria** 3.5 (model)
- **Lyria 3 Clip** (model)
- **Google AI Studio** (product)
- **Antigravity** (product)
- **Gemini API dev skills** (other)
- **Interactions API** (api)
- **Gemini macOS app** (product)

## How this applies to AX / design systems

The verbatim-vs-smart transcript split suggests an AI component pattern: show the cleaned intent prominently with an expandable raw transcript for trust and correction before delegation. The Live-plus-background-agent architecture maps to a 'narrated progress' component where streamed agent events (file edits, PRs) are surfaced both as voice and as a visual activity log, worth prototyping as a Lit web component alongside existing tool-call/approval UI. The cascade-vs-native tradeoff is a good framing for a developer-portal guide on choosing voice architectures, and voice design (voice ID per API key) could be treated like a brand token in a design system.

_Relevance 4/5: Voice-driven delegation to background agents with narrated progress is a concrete AX pattern worth prototyping, though the talk is mostly API/model demos rather than design guidance._

## Best moments

- [4:42](https://www.youtube.com/watch?v=G1vNAkHrKIQ&t=282s): Barista demo contrasting verbatim and smart transcription of self-corrections
- [19:47](https://www.youtube.com/watch?v=G1vNAkHrKIQ&t=1187s): Explains extended-thinking orchestration and narrating background agent progress
- [24:57](https://www.youtube.com/watch?v=G1vNAkHrKIQ&t=1497s): Client-side Live API with tool calls to a remote sandbox agent
- [28:33](https://www.youtube.com/watch?v=G1vNAkHrKIQ&t=1713s): Live jukebox DJ: snappy conversation kicking off an async task
- [36:09](https://www.youtube.com/watch?v=G1vNAkHrKIQ&t=2169s): Native audio vs cascaded pipelines: observability, guardrails, control
