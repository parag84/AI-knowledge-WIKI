---
title: How Gemini 4 Argon & Carbon were built (ft. DeepMind’s Head of Gemini Product)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=sUcvhFGc4mw
video_id: sUcvhFGc4mw
published: '2026-11-09'
duration: '41:05'
topics:
- model-releases
- coding-agents
- agents
- ux-for-ai
- ai-security
- evals
- agent-memory
relevance: 4
status: active
superseded_by: []
---

# How Gemini 4 Argon & Carbon were built (ft. DeepMind’s Head of Gemini Product)

[![How Gemini 4 Argon & Carbon were built (ft. DeepMind’s Head of Gemini Product)](../assets/thumbs/sUcvhFGc4mw.webp)](https://www.youtube.com/watch?v=sUcvhFGc4mw)

**Google Cloud Tech** · 2026-11-09 · 41:05 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=sUcvhFGc4mw)

## Summary

An episode of The Google Cloud Show combining an interview with Tulsee Doshi (Head of Product for Gemini at Google DeepMind) about the Gemini 4 Argon and Carbon releases, an AI Studio remix demo, and an Antigravity demo of a custom sub-agent "software factory". The core story is that Gemini 4 models are "persistent" long-horizon agents, released in phases (cyber defenders first) to stress-test guardrails, with Carbon improving fabrication rates, web-dev aesthetics and secure code. The main takeaway is that agent supervision patterns (floor-manager oversight, per-sub-agent observability, direct messaging to sub-agents, read-only tool scoping) are becoming first-class product features alongside more autonomous models.

## Key insights

- Gemini 4 Argon targets deep reasoning and multi-step workflows with a 1M-token output capacity. Gemini 4 Carbon, released two weeks later, ranks #1 on the Artificial Analysis Intelligence Index and reportedly fabricates less than Argon.
  - _Relies on:_ Gemini 4 Argon: 1M token output capacity; Gemini 4 Carbon: #1 on Artificial Analysis Intelligence Index; Carbon launched ~2 weeks after Argon; Reduced fabrication was a response to Argon feedback _(as of 2026-11-09)_
- Google claims Carbon brought cheating and indirect prompt-injection attack success rates down to 0% on Terminal Bench 4.0 and the Gray Swan benchmark. Both models went first to cyber defenders via a phased early-access program before broad release.
  - _Relies on:_ Terminal Bench 4.0; Gray Swan benchmark; 0% cheating / indirect prompt injection rate claimed for Carbon; Phased rollout to trusted cyber defenders ("Fairwind" program per description) _(as of 2026-11-09)_
- Doshi frames a "persistent" model as one that works around blockers instead of bouncing back to the user too often or fabricating success. That gives designers a concrete failure taxonomy for agent UX: over-escalation, giving up, and false completion claims.
- Doshi reports a 30% increase in agentic code submissions inside Google since Argon launched. Chrome reportedly found Carbon more than 10x better than another frontier model at generating high-quality patches.
  - _Relies on:_ 30% increase in agentic code submissions at Google since Gemini 4 Argon; Chrome team: Carbon >10x better at high-quality patches vs another frontier model _(as of 2026-11-09)_
- Antigravity custom sub-agents are defined in Markdown, run in parallel with their own context windows to reduce compaction, and can have tools restricted (for example read-only reviewers). Users can click into each worker's conversation and message sub-agents directly to steer or stop them.
  - _Relies on:_ Custom sub-agents defined via Markdown skills in Google Antigravity; Each sub-agent has its own context window; Per-sub-agent tool inclusion/exclusion; Direct messaging to sub-agents is a recent Antigravity feature; /learn-style built-in command to repair workers _(as of 2026-11-09)_
- Antigravity offers an automation panel for scheduled agent runs, such as a monthly freshness report or runs around WWDC or Google I/O. It also has hands-off modes: Teamwork preview, which uses teams of sub-agents, and the /boost command, which works linearly and spins up sub-agents ad hoc.
  - _Relies on:_ Antigravity automation panel for scheduled tasks; Teamwork preview mode; /boost command; Demo used Gemini 4 Argon at medium effort level _(as of 2026-11-09)_
- In AI Studio, a voice-dictated "remix" request added chessboard coordinates to an existing app. When the agent needed a database, it surfaced an inline card offering to enable Firebase/Firestore, and it then added a leaderboard and auth.
  - _Relies on:_ Google AI Studio remix feature; Inline Firebase/Firestore enablement card; Gemini 4 Argon _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **Gemini 4 Argon** 4 (model)
- **Gemini 4 Carbon** 4 (model)
- **Google Antigravity** (product)
- **Google AI Studio** (product)
- **Firebase / Firestore** (product)
- **Wiz** (product)
- **Terminal Bench** 4.0 (other)
- **Gray Swan benchmark** (other)
- **Artificial Analysis Intelligence Index** (other)
- **Gemma** (model)

## How this applies to AX / design systems

The Antigravity "floor manager" model is a ready-made reference for an AX supervision component set. It suggests a sub-agent roster with per-worker status, a drill-in conversation view, a direct-message/steer control, a stop button and a tool-permission badge (for example "read-only"). The inline Firebase enablement card in AI Studio is a good pattern for an approval/consent component when an agent wants to provision a resource. Doshi's taxonomy of agent failure modes (over-asking, giving up, fabricating success) could become content guidelines for how agent status and completion messages are worded in a design system. For developer portals, consider documenting sub-agent configuration (Markdown skill files, platform policy config) as copyable templates.

_Relevance 4/5: The Antigravity demo shows concrete supervision UI patterns for multi-agent work, such as inspecting, steering and stopping sub-agents and scoping their tools, which map directly onto AX and approval/tool-call component design, though most of the episode is model-release PR._

## Best moments

- [9:13](https://www.youtube.com/watch?v=sUcvhFGc4mw&t=553s): Persistent vs impatient model: concrete agent failure modes (over-escalating, fabricating success)
- [13:58](https://www.youtube.com/watch?v=sUcvhFGc4mw&t=838s): Phased cyber-defender-first rollout rationale and safety framing
- [17:08](https://www.youtube.com/watch?v=sUcvhFGc4mw&t=1028s): 30% increase in agentic code submissions and the Chrome 10x patch claim
- [27:30](https://www.youtube.com/watch?v=sUcvhFGc4mw&t=1650s): AI Studio remix with an inline Firebase enablement card for auth plus leaderboard
- [33:21](https://www.youtube.com/watch?v=sUcvhFGc4mw&t=2001s): Antigravity sub-agent observability: read-only tool scoping, drill-in, direct messaging to steer or stop
