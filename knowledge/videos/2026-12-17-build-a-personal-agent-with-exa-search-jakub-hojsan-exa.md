---
title: Build a Personal Agent with Exa Search — Jakub Hojsan, Exa
channel: AI Engineer
url: https://www.youtube.com/watch?v=ENfIOhcxbWg
video_id: ENfIOhcxbWg
published: '2026-12-17'
duration: '1:01:45'
topics:
- agents
- ux-for-ai
- mcp-tools
- agent-memory
- rag
- startups-product
- infra-cost
relevance: 3
status: active
superseded_by: []
---

# Build a Personal Agent with Exa Search — Jakub Hojsan, Exa

[![Build a Personal Agent with Exa Search — Jakub Hojsan, Exa](../assets/thumbs/ENfIOhcxbWg.webp)](https://www.youtube.com/watch?v=ENfIOhcxbWg)

**AI Engineer** · 2026-12-17 · 1:01:45 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=ENfIOhcxbWg)

## Summary

A hands-on AI Engineer workshop in which Exa's first forward-deployed engineer walks attendees through assembling a personal agent from OpenRouter inference, Exa web search, Kernel browser infrastructure, Mem0 memory and Linq messaging using a starter repo and agent prompts. The core argument is that roughly 80% of a personal agent is easily composable commodity pieces (model, memory, search, browser use), while the hard 20% is proactivity: deciding what is important enough to message the owner about. The main takeaway is that query-aware extractive search highlights, messaging-native affordances (link cards, reactions, typing bubbles, voice notes) and a memory-gated alert loop define the personal agent experience, though messaging-channel onboarding can be a real blocker.

## Key insights

- The speaker frames personal agents as 80% easy composition of model, memory, search and browser use. The differentiating 20% is proactivity, meaning deciding when something is important enough to trigger a message.
  - _Relies on:_ Examples cited: Grokbot, Instinct, Muse, Poke _(as of 2026-12-17)_
- Exa highlights are fully extractive, query-conditioned snippets with no LLM summary, which saves context tokens. Agents should therefore write rich, descriptive queries rather than Google-style keywords, because the query shapes what gets extracted.
  - _Relies on:_ Enabled via contents highlights: true; Highlights is about the fifth or sixth released version; A condensed, deduplicated cross-result snippet mode is in research preview _(as of 2026-12-17)_
- Exa splits its offering by job: Search for query-to-URLs-and-passages, Contents for fetching static pages from cache or crawl, Agent for deep-research-style orchestrated searches with structured cited output, and Monitors for topic or field change feeds on a cadence. Dynamic JavaScript-rendered pages are better handled by a browser tool such as Kernel.
  - _Relies on:_ Index of over 100 billion pages; Tracks over 2 trillion URLs; Over 200 million places (POIs) indexed; About 3 million podcasts now searchable _(as of 2026-12-17)_
- Memory can be exposed as a tool, or simply retrieved at the start of every turn and injected into context. The speaker calls the per-turn injection pattern common.
  - _Relies on:_ Mem0 open source library; Embeddings via Cohere or Qwen through OpenRouter _(as of 2026-12-17)_
- Because messaging channels can't stream tokens, the agent signals progress with an emoji reaction while it thinks and a typing bubble during generation. It also renders custom OG link cards (for example a weather card) instead of bare URLs, and can send voice notes via a speech API.
  - _Relies on:_ Linq iMessage API; OpenRouter speech API; ElevenLabs suggested for nicer voices _(as of 2026-12-17)_
- The recommended proactivity design connects email and calendar and runs inference on each new item to judge importance against the user's memory. Alerts should then be rate-limited, as in Instinct, which messages on its own at most once or twice a day unless something is urgent.
- iMessage access via Linq's sandbox put several attendees on a waitlist, likely because of physical Mac hardware limits. Terminal simulation and Telegram's bot API are lower-friction alternatives, while WhatsApp needs a Meta developer key and Twilio needs KYC and 2FA.
  - _Relies on:_ Linq sandbox offers a 7-day free phone number trial; ngrok used for webhooks _(as of 2026-12-17)_

## Tools, models & APIs mentioned

- **Exa Search API** (api)
- **Exa MCP** (protocol)
- **Exa Agent** (api)
- **OpenRouter** (api)
- **Kernel** (product)
- **Mem0** (framework)
- **Linq** (api)
- **Telegram** (api)
- **ngrok** (other)
- **Codex** (product)
- **Claude Code** (product)
- **OpenCode** (product)
- **ElevenLabs** (product)
- **Cohere embeddings** (model)
- **Twilio** (api)

## How this applies to AX / design systems

The messaging-native progress signals (emoji reaction for 'thinking', typing bubble in place of streaming) are reusable patterns for an AI component library's status and progress tokens, especially for non-streaming channels. The custom link card idea suggests a citation/source card component with structured variants (weather, place, article). The proactive alert loop (an importance check against memory plus a daily message budget) is a concrete AX pattern to prototype for supervision and notification settings. For developer portals, the workshop's reliance on llms.txt docs and copy-paste prompts per step is a useful model for agent-first onboarding docs.

_Relevance 3/5: Useful background on personal-agent architecture and some concrete messaging-native AX patterns (reactions as thinking state, typing bubbles, rich cards, proactive alert budgets), but it is mostly a setup-heavy workshop with little design depth._

## Best moments

- [9:59](https://www.youtube.com/watch?v=ENfIOhcxbWg&t=599s): Overview of the Search, Contents, Agent and Monitors endpoints
- [13:38](https://www.youtube.com/watch?v=ENfIOhcxbWg&t=818s): How query-conditioned extractive highlights work and why queries should be descriptive
- [17:26](https://www.youtube.com/watch?v=ENfIOhcxbWg&t=1046s): Personal agent architecture diagram and memory-as-tool vs per-turn injection
- [57:43](https://www.youtube.com/watch?v=ENfIOhcxbWg&t=3463s): Rich link cards, reaction-as-thinking, typing bubble and voice notes
- [1:00:09](https://www.youtube.com/watch?v=ENfIOhcxbWg&t=3609s): Designing proactive alerts with memory-based importance and rate limits
