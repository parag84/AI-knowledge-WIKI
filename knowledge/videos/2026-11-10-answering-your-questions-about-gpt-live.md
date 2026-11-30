---
title: Answering your questions about GPT-Live
channel: OpenAI
url: https://www.youtube.com/watch?v=5YXlrzC_RYE
video_id: 5YXlrzC_RYE
published: '2026-11-10'
duration: '9:13'
topics:
- agents
- ux-for-ai
- mcp-tools
- agent-memory
- model-releases
- evals
relevance: 4
status: active
superseded_by: []
---

# Answering your questions about GPT-Live

[![Answering your questions about GPT-Live](../assets/thumbs/5YXlrzC_RYE.webp)](https://www.youtube.com/watch?v=5YXlrzC_RYE)

**OpenAI** · 2026-11-10 · 9:13 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=5YXlrzC_RYE)

## Summary

An OpenAI developer Q&A in which Aarti answers community questions about GPT-Live, OpenAI's full-duplex voice model series, covering how it differs from GPT Realtime, noise handling, use cases, custom voices and delegation. The core explanation is that GPT-Live listens and speaks at the same time and splits responsibilities: the voice model runs the conversation and delegates complex work to a swappable backend model or system, through built-in (Responses/Decisions) or client delegation. The main takeaway is to keep the GPT-Live prompt short and explicit about when to delegate, and to use client delegation with commentary and thinking updates when you need fine control over parameter collection and context.

## Key insights

- GPT-Live is full duplex: it listens and speaks at the same time, so it can tell a backchannel acknowledgement ('mm-hmm') from a real interruption or correction. Turn-based speech-to-speech models like GPT Realtime have to decide when the user has finished before they respond.
  - _Relies on:_ GPT-Live series is full duplex; GPT Realtime series is single-model speech-to-speech but turn-based; First-generation voice was cascaded STT -> LLM -> TTS _(as of 2026-11-10)_
- GPT-Live separates conversation from work. The live model handles dialogue and delegates complex tasks to a backend model or system, so you can swap in newer backend models or put voice on top of an existing text agent's backend.
  - _Relies on:_ GPT-Live delegates to a backend model/system; Delegation modes: built-in via Responses or Decisions, and client delegation _(as of 2026-11-10)_
- Keep the GPT-Live prompt short and explicit about when to delegate and when not to. Tool details and full operating procedures belong in the backend prompt. For GPT-Live 1 specifically, updated guidance recommends a special SpawnThinking token to make delegation more reliable.
  - _Relies on:_ GPT-Live 1; SpawnThinking token applies only to GPT-Live 1; GPT Live prompting guide at developers.openai.com/api/docs/guides/live-prompting _(as of 2026-11-10)_
- To catch skipped delegations, monitor the transcript with Decisions triggers, a native GPT-Live and Decisions API integration that answers predefined-answer questions in near real time. If it decides a delegation should have happened and GPT-Live hasn't delegated, you can force one.
  - _Relies on:_ Decisions API; Decisions triggers native integration with GPT-Live _(as of 2026-11-10)_
- To stop over-delegation while collecting tool parameters, use client delegation. The backend's 'commentary' field gives the immediate next question (e.g. ask for the name), and the 'thinking' update lists every required field (name, date, time, address), with instructions to confirm them and not delegate until all are collected.
  - _Relies on:_ Client delegation; Backend update fields: commentary and thinking _(as of 2026-11-10)_
- OpenAI compacts the voice model's context automatically, but compaction can drop key details, so critical information should be persisted in the application. Built-in delegation passes the full conversation history to the backend, while client delegation gives granular control over what context goes to the backend and what updates come back.
  - _Relies on:_ Voice model context compaction handled automatically by OpenAI; Built-in delegation passes full conversation context to the backend _(as of 2026-11-10)_
- Voices can be customized in two ways: prompt-to-voice (a natural-language description of accent, tone and pacing) or generation from a recording with the speaker's consent. Prompting can further shape pacing, personality, formality and pronunciation. New regional voices include two French voices, Brise and Sillage.
  - _Relies on:_ French voices: Brise, Sillage; Prompt to voice; Custom voice from recording with consent _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **GPT-Live** 1 (model)
- **GPT Realtime** 2.1 (model)
- **gpt-realtime** 1.5 (model)
- **Decisions API** (api)
- **Responses API** (api)
- **Devin** (product)
- **WebSocket** (protocol)
- **6.1 Sol** (model)

## How this applies to AX / design systems

The frontend-conversation / backend-delegation split is a strong AX pattern. It suggests UI states that show when a voice agent has handed work to a 'brain' (a delegation-in-progress indicator, status updates fed back to the user), plus a clear treatment for 'verbally committed but no action happened' failures. The commentary/thinking pattern for staged slot-filling maps onto a progress or checklist component for agent intake flows, with a confirm-before-act step. For a developer portal, this is a useful model for documenting delegation modes (built-in vs. client) side by side with a decision guide and per-model-version prompt guidance.

_Relevance 4/5: The frontend-voice / backend-brain delegation split, interruption vs. acknowledgement handling, and staged parameter collection are directly relevant agentic UX patterns, though the video is voice- and API-specific rather than about visual component design._

## Best moments

- [0:10](https://www.youtube.com/watch?v=5YXlrzC_RYE&t=10s): Evolution from cascaded systems to Realtime to GPT-Live (full duplex plus delegation)
- [1:31](https://www.youtube.com/watch?v=5YXlrzC_RYE&t=91s): Why splitting the conversation model from the backend model matters
- [5:10](https://www.youtube.com/watch?v=5YXlrzC_RYE&t=310s): Fixing unreliable delegation: short prompt, SpawnThinking token, Decisions triggers
- [6:43](https://www.youtube.com/watch?v=5YXlrzC_RYE&t=403s): Client delegation with commentary/thinking updates for collecting parameters
- [8:17](https://www.youtube.com/watch?v=5YXlrzC_RYE&t=497s): Context compaction and choosing built-in vs. client delegation for context control
