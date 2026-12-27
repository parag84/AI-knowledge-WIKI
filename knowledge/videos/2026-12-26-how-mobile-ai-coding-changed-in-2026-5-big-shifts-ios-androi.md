---
title: 'How mobile AI coding changed in 2026: 5 big shifts (iOS & Android)'
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=5wCuS-UCZ18
video_id: 5wCuS-UCZ18
published: '2026-12-26'
duration: '4:24'
topics:
- coding-agents
- mcp-tools
- infra-cost
- ai-security
- ux-for-ai
- model-releases
- agents
relevance: 3
status: active
superseded_by: []
---

# How mobile AI coding changed in 2026: 5 big shifts (iOS & Android)

[![How mobile AI coding changed in 2026: 5 big shifts (iOS & Android)](../assets/thumbs/5wCuS-UCZ18.webp)](https://www.youtube.com/watch?v=5wCuS-UCZ18)

**Google Cloud Tech** · 2026-12-26 · 4:24 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=5wCuS-UCZ18)

## Summary

A short Google Cloud Tech / Firebase recap video in which Marina Coelho and Peter Friese list five shifts in mobile AI development during 2026. They cover calling cloud LLMs from apps without exposing API keys via Firebase AI Logic, unified access to on-device models (Gemini Nano, Apple Foundation Models), hybrid local/cloud AI, and customizing coding agents with MCP, AGENTS.md, swarms and Agent Skills. The main takeaway is that a single SDK now spans on-device and cloud models, and that coding agents become far more useful for mobile once tuned with focused skills and project ground rules.

## Key insights

- Firebase AI Logic lets mobile and web apps call Gemini directly without building a proxy backend. API keys stay on Google servers and never ship in the app binary.
  - _Relies on:_ Firebase AI Logic; API keys never leave Google servers; Gemini _(as of 2026-12-26)_
- One SDK, Firebase AI Logic, can now target both on-device models and cloud models. On-device options are Gemini Nano on Android (also reachable via ML Kit GenAI APIs) and Apple's Foundation Models on iOS (also reachable from Swift).
  - _Relies on:_ Firebase AI Logic SDK; Gemini Nano via ML Kit GenAI APIs; Apple Foundation Models framework (Swift) _(as of 2026-12-26)_
- The recommended hybrid AI split works as follows. Private, offline and zero-cost tasks run locally. Heavy reasoning, large files, broad world knowledge and media generation escalate to cloud models such as Gemini 4.
  - _Relies on:_ Gemini 4 _(as of 2026-12-26)_
- Coding agents become more effective for a specific app when customized in four ways. Use MCP to connect external services (e.g., UI design tools), Agent Skills to teach new tricks, an AGENTS.md file for ground rules and project priorities, and agent swarms (natively supported in Antigravity).
  - _Relies on:_ Model Context Protocol; AGENTS.md; Agent Skills; Google Antigravity swarms; Claude Code _(as of 2026-12-26)_
- The presenters name their favorite mobile skills. For Android: the Jetpack Compose performance skill, an iOS-to-Android skill, Stitch's generate design skills, and Firebase skills. For iOS: Apple's own skills (exportable from Xcode), an iPhone Duo skill, and a custom skill for API design.
  - _Relies on:_ Jetpack Compose performance skill; iOS to Android skill; Stitch generate design skills; Firebase skills; Apple skills exportable from Xcode; iPhone Duo skill _(as of 2026-12-26)_
- Peter wrote custom skills that push the agent toward APIs with developer-friendly call sites and progressive disclosure. This shows that skills can encode API-design principles, not just framework knowledge.

## Tools, models & APIs mentioned

- **Firebase AI Logic** (sdk)
- **Gemini Nano** (model)
- **ML Kit GenAI APIs** (api)
- **Apple Foundation Models** (framework)
- **Gemini** 4 (model)
- **Claude Code** (product)
- **Google Antigravity** (product)
- **Model Context Protocol** (protocol)
- **AGENTS.md** (other)
- **Agent Skills** (other)
- **Stitch** (product)
- **Jetpack Compose** (framework)
- **Xcode** (product)

## How this applies to AX / design systems

Peter's custom skill encoding progressive disclosure and developer-friendly call sites is a model Parag could copy. He could write an Agent Skill plus an AGENTS.md for his Lit design system so coding agents generate token-correct, accessible components. The hybrid local/cloud split suggests an AX pattern worth designing for: a UI indicator showing whether a task runs privately on-device or escalates to the cloud. Firebase AI Logic's 'keys stay server-side' framing is also a reference point for developer-portal docs on secure client-side AI calls.

_Relevance 3/5: This is useful background on agent customization (skills, AGENTS.md, MCP) and hybrid AI patterns, but it is mobile-focused and light on UX or design-system specifics._

## Best moments

- [0:30](https://www.youtube.com/watch?v=5wCuS-UCZ18&t=30s): Firebase AI Logic keeps API keys off the device
- [1:01](https://www.youtube.com/watch?v=5wCuS-UCZ18&t=61s): Single SDK spanning Gemini Nano, Apple Foundation Models, and cloud
- [1:33](https://www.youtube.com/watch?v=5wCuS-UCZ18&t=93s): Hybrid AI criteria: what runs locally vs in the cloud
- [2:04](https://www.youtube.com/watch?v=5wCuS-UCZ18&t=124s): Customizing coding agents with MCP, skills, AGENTS.md, swarms
- [3:37](https://www.youtube.com/watch?v=5wCuS-UCZ18&t=217s): Custom skill for progressive-disclosure API design
