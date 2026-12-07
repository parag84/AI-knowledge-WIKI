---
title: Build your first voice application with GPT-Live
channel: OpenAI
url: https://www.youtube.com/watch?v=KNXW7mRK0WE
video_id: KNXW7mRK0WE
published: '2026-12-04'
duration: '4:49'
topics:
- ux-for-ai
- mcp-tools
- agent-memory
- model-releases
- infra-cost
- ai-security
- agents
relevance: 3
status: active
superseded_by: []
---

# Build your first voice application with GPT-Live

[![Build your first voice application with GPT-Live](../assets/thumbs/KNXW7mRK0WE.webp)](https://www.youtube.com/watch?v=KNXW7mRK0WE)

**OpenAI** · 2026-12-04 · 4:49 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=KNXW7mRK0WE)

## Summary

An OpenAI course lesson on building a first voice application with GPT-Live, covering how live audio streams over a persistent bidirectional connection. It compares WebSocket and WebRTC, recommends WebRTC, and walks through the SDP offer/answer flow between browser, application server and OpenAI, plus audio tracks, a data channel, auto-summarization and a server-side WebSocket 'sideband'. The takeaway is to use WebRTC with the API key kept server-side, read transcripts and delegation events from the data channel, and persist critical info yourself because long conversations get summarized.

## Key insights

- OpenAI recommends WebRTC over WebSocket for GPT-Live audio in browser, mobile and server apps, because WebRTC handles compression and smooths playback when chunks arrive unevenly. With a WebSocket, your own code has to stitch chunks into continuous speech.
  - _Relies on:_ GPT-Live; WebRTC recommended for browser, mobile and server; WebSocket also used with the Responses API _(as of 2026-12-04)_
- The connection flow is: the browser generates an SDP offer, your server (which holds the OpenAI API key) creates the session with the model name and instructions, then relays OpenAI's SDP answer back to the browser. This keeps the API key off the client.
  - _Relies on:_ SDP = Session Description Protocol; Session settings include the model name and assistant instructions _(as of 2026-12-04)_
- Ask for microphone permission at an explicit user action such as a 'Start conversation' click, not on page load.
- Besides two simultaneous audio tracks, the WebRTC connection has a data channel carrying transcript segments, session updates and delegation-related events. The app can also send commands on it, such as ending the conversation.
  - _Relies on:_ WebRTC audio tracks (bidirectional); data channel events: transcripts, session updates, delegation events _(as of 2026-12-04)_
- GPT-Live automatically summarizes long conversations and may drop details, so the app should store critical information itself and re-supply it when needed.
  - _Relies on:_ GPT-Live auto-summarizes long conversations _(as of 2026-12-04)_
- A second server-side WebSocket connection, called a sideband, attaches to the same GPT-Live session. It lets the server receive transcripts and delegation requests and send information back, while the browser keeps handling the mic and playback.
  - _Relies on:_ Sideband uses WebSocket _(as of 2026-12-04)_
- Phone-based agents can connect through a telephony provider using SIP instead of WebRTC.
  - _Relies on:_ SIP supported for phone agents _(as of 2026-12-04)_

## Tools, models & APIs mentioned

- **GPT-Live** (model)
- **WebRTC** (protocol)
- **WebSocket** (protocol)
- **Responses API** (api)
- **SIP** (protocol)
- **SDP (Session Description Protocol)** (protocol)

## How this applies to AX / design systems

The data-channel event types (transcript segments, session updates, delegation events) map directly onto AI components: a live transcript, a session-status indicator and a 'delegated work' card that could all consume one event stream, which makes them good candidates for Lit components. Mic-permission-on-explicit-start and an 'end conversation' command define the core voice-session controls a design system should standardize. For developer portals, the browser–server–OpenAI SDP handshake and the sideband are well suited to an interactive sequence diagram on a quickstart page. Auto-summarization dropping details argues for a visible 'pinned facts' or memory surface in voice AX.

_Relevance 3/5: Useful background on the realtime voice-agent architecture and event model he'd design UI around, but it is mostly connection plumbing rather than interaction design._

## Best moments

- [0:40](https://www.youtube.com/watch?v=KNXW7mRK0WE&t=40s): WebSocket vs WebRTC comparison and why WebRTC is recommended
- [2:01](https://www.youtube.com/watch?v=KNXW7mRK0WE&t=121s): Start of the browser/server/OpenAI WebRTC connection walkthrough
- [2:32](https://www.youtube.com/watch?v=KNXW7mRK0WE&t=152s): SDP offer/answer flow, with the API key kept on the server
- [3:05](https://www.youtube.com/watch?v=KNXW7mRK0WE&t=185s): Audio tracks and the data channel's event types
- [4:08](https://www.youtube.com/watch?v=KNXW7mRK0WE&t=248s): Sideband server connection for transcripts and delegation requests
