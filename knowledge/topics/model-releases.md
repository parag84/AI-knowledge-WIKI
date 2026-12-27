# Model releases

> New model launches, capabilities, versions, deprecations, API changes.

_96 active · 0 stale · synthesis updated 2026-12-27_

## Current best understanding

**OpenAI: GPT-6.3 Astra (shipped mid-Dec 2026)** is the release that matters most for AX and front-end work. It is available in ChatGPT, Codex and the API. Claimed improvements:
- Noticeably better design taste in typography, color, spacing and layout, and it responds to mood-level prompts. Reviewers preferred its sites over GPT-6.2 Astra's nearly 4 in 5 times across 855 prompts.
- Native audio and video understanding. Codex uses a Video Understanding plugin; the API needs the video tool enabled.
- Better judgment on when to ask a clarifying question versus proceed.
- When sources conflict, it states what it still needs to check, which is a transparency behaviour worth surfacing in UI.
- About 3x included usage vs 6.2 Astra on Plus, Pro and eligible Business plans (Dec 18–24).

The rest of the OpenAI lineup: GPT-6.1 Terra for vision and computer use (Skydive builds on it), Ultrafast mode (8x faster at 6x cost, best for UI iteration), and GPT-Live, a full-duplex voice model (WebRTC recommended; no separate VAD needed).

**Google: the Gemini 4 family** is Argon (Oct, deep reasoning, 1M output), Carbon (Nov 10, #1 on Artificial Analysis and cheapest per task on several benchmarks), Hydrogen (Nov 12, fast tier) and Neon (Nov 18, adjustable thinking levels). Gemini Helium followed on Dec 18 with ~40% fewer output tokens. Antigravity routes models mid-task (Neon plans, Hydrogen executes), a pattern worth designing for in agent UIs: visible model and effort choice per step. Other relevant Google releases:
- Nano Banana 3 preview: region-targeted edits, layer splitting, exact hex matching and editable-text SVG via the API, which makes it a candidate for a design-asset pipeline.
- Gemini 3.8 Live and TTS: designed voices, which don't yet work with Live.
- Gemini 3.5 Transcribe's intent-level transcripts.

**Anthropic, as of Nov–Dec 2026:** Opus 5.5 is the default, Fable 5.2 handles ambitious long-horizon work at 2x Opus price, and Sonnet 5.5 and Haiku 5.5 cover scoped or high-volume tasks. Mythos (same weights as Fable) is restricted via the Cyber Verification Program.

**On-device and open models:** Gemma 4 runs in the browser via LiteRT-LM.js and on laptops. Firebase AI Logic (Dec 26) targets Gemini Nano, Apple Foundation Models and cloud from one SDK. Open-weight models are reported to be 30–50x cheaper for most work.

Practical stance:
- Validate model swaps on production-traffic evals.
- Expect silent behaviour changes behind model strings.
- Build 3–6 months ahead of current capability, since flaky prototypes often work after the next release.

## Latest active insights

- Open-weight models that run locally make systems inspectable down to weights, activations and hidden states, and let teams customize them for domains like law, medicine and finance. ([Inside the No AI Slop Manifesto (with author Philip Kiely)](../videos/2026-12-27-inside-the-no-ai-slop-manifesto-with-author-philip-kiely.md), 2026-12-27, relevance 3/5)
- One SDK, Firebase AI Logic, can now target both on-device models and cloud models. On-device options are Gemini Nano on Android (also reachable via ML Kit GenAI APIs) and Apple's Foundation Models on iOS (also reachable from Swift). ([How mobile AI coding changed in 2026: 5 big shifts (iOS & Android)](../videos/2026-12-26-how-mobile-ai-coding-changed-in-2026-5-big-shifts-ios-androi.md), 2026-12-26, relevance 3/5)
- Dynamic model routing within one task: the orchestrator can use Neon for planning and Hydrogen for execution, and Neon's thinking level can be dialed up or down, so the heaviest reasoning budget isn't spent on every edit. ([Same model, 3x better: Inside Google Antigravity's first year](../videos/2026-12-24-same-model-3x-better-inside-google-antigravity-s-first-year.md), 2026-12-24, relevance 3/5)
- On ChatGPT Plus, Pro and eligible Business plans, included usage of GPT-6.3 Astra is about 3x what GPT-6.2 Astra offered at Standard speed on the same plan. ([Get the most out of GPT-6.3 Astra](../videos/2026-12-24-get-the-most-out-of-gpt-6-3-astra.md), 2026-12-24, relevance 3/5)
- The model is claimed to have much better front-end design taste (typography, color, spacing), and responds to mood-level prompts like a coffee shop site that 'feels like slow Sunday morning' versus a 'busy little espresso bar in Milan' to produce very different designs from the same assets. ([Get the most out of GPT-6.3 Astra](../videos/2026-12-24-get-the-most-out-of-gpt-6-3-astra.md), 2026-12-24, relevance 3/5)
- GPT-6.3 Astra processes audio and video natively instead of relying on tools to transcribe speech and extract frames, so it can relate tone, pacing and on-screen motion. ([Get the most out of GPT-6.3 Astra](../videos/2026-12-24-get-the-most-out-of-gpt-6-3-astra.md), 2026-12-24, relevance 3/5)
- Research-to-product at Anthropic is iterative, not a one-way handoff. Computer use was tried and failed on Claude 3, began working around 3.5 new/3.6, shipped to the API first for developers, and reached full app form 6+ months later. Who you ship to depends on how reliable the capability is for that user group. ([Jared Kaplan and Dianne Penn: Building for the next model](../videos/2026-12-22-jared-kaplan-and-dianne-penn-building-for-the-next-model.md), 2026-12-22, relevance 4/5)
- Build roughly three to six months ahead of current model capability. If a prototype works only inconsistently today, treat that as a signal it may work well after the next model release, not as a reason to drop it. ([Jared Kaplan and Dianne Penn: Building for the next model](../videos/2026-12-22-jared-kaplan-and-dianne-penn-building-for-the-next-model.md), 2026-12-22, relevance 4/5)
- Claude's 50%-success task horizon grew from about 4 minutes in early 2024 to about 1 hour a year later and nearly 5 hours by late 2025, with each step larger than the last. ([Why is AI moving so fast?](../videos/2026-12-22-why-is-ai-moving-so-fast.md), 2026-12-22, relevance 2/5)
- Antigravity's orchestrator can route models mid-task (Neon for planning, Hydrogen for execution), and Neon exposes adjustable thinking levels so users don't spend heavy reasoning budget on every edit. ([AI coding in 2026 & what's next in 2027 (from Google engineers)](../videos/2026-12-21-ai-coding-in-2026-what-s-next-in-2027-from-google-engineers.md), 2026-12-21, relevance 3/5)
- Nano Banana 3 preview targets 'prompt roulette' with region-targeted edits that leave everything else pixel-identical, plus layer splitting, transparent-background assets, exact hex color matching and editable-text SVG output via the API, making it viable for a design asset pipeline. ([AI coding in 2026 & what's next in 2027 (from Google engineers)](../videos/2026-12-21-ai-coding-in-2026-what-s-next-in-2027-from-google-engineers.md), 2026-12-21, relevance 3/5)
- The speakers contrast 2023, when they were trying to get models to reliably click a button, with now, when models produce polished, animated 3D objects and work with VFX, particle systems and physics engines given lots of test-time compute. ([The future of game development](../videos/2026-12-21-the-future-of-game-development.md), 2026-12-21, relevance 2/5)
- Google claims to be the only hyperscaler offering all three frontier models plus many open-weight models in one place, after adding GPT-6 to Model Garden. ([Keynote: Shipping Autonomous Agents Safely with Open Standards,... - Rao Surapaneni, Google](../videos/2026-12-21-keynote-shipping-autonomous-agents-safely-with-open-standard.md), 2026-12-21, relevance 3/5)
- GPT-6.3 Astra ships with 3x usage limits on Plus, Pro and Business plans compared with the prior model. ([GPT-6.3 Astra for Developers](../videos/2026-12-19-gpt-6-3-astra-for-developers.md), 2026-12-19, relevance 4/5)
- Astra natively understands audio and video rather than transcribing or sampling frames; in Codex a preinstalled Video Understanding plugin handles it, while in the API you enable a video tool and the model decides which parts to watch. ([GPT-6.3 Astra for Developers](../videos/2026-12-19-gpt-6-3-astra-for-developers.md), 2026-12-19, relevance 4/5)
- Astra is claimed to be better at refactoring and deletion, with examples of removing 10–15% of a codebase (mostly unnecessary tests or dead code), and more willing to push back on the user's proposed approach. ([GPT-6.3 Astra for Developers](../videos/2026-12-19-gpt-6-3-astra-for-developers.md), 2026-12-19, relevance 4/5)
- Other updates: Claude on Apple Watch on every plan, redesigned iPhone app on iOS 26+, voice 'quick write' dictation in almost any desktop app plus live translation, and a QuickBooks integration in the US. ([Everything new in Claude this month](../videos/2026-12-19-everything-new-in-claude-this-month.md), 2026-12-19, relevance 4/5)
- Even Claude-only sessions show some Gemini usage, because Antigravity uses Gemini models for context processing and compression. ([How to build multi-model swarms in Google Antigravity](../videos/2026-12-18-how-to-build-multi-model-swarms-in-google-antigravity.md), 2026-12-18, relevance 4/5)
- Users on ChatGPT Plus, Pro and eligible Business plans get about 3× the included usage with GPT-6.3 Astra compared with GPT-6.2 Astra at Standard speed, on the same plan. ([What’s new with GPT-6.3 Astra?](../videos/2026-12-18-what-s-new-with-gpt-6-3-astra.md), 2026-12-18, relevance 3/5)
- When sources conflict, the model is said to go back to the original data, question its assumptions and state what it still needs to check. That is a transparency behaviour worth surfacing in the UI. ([What’s new with GPT-6.3 Astra?](../videos/2026-12-18-what-s-new-with-gpt-6-3-astra.md), 2026-12-18, relevance 3/5)
- GPT-6.3 Astra can process sound and motion in video directly. In the demo it used hit sounds and ball movement from a single-camera tennis rally to estimate net clearance and bounce location. ([What’s new with GPT-6.3 Astra?](../videos/2026-12-18-what-s-new-with-gpt-6-3-astra.md), 2026-12-18, relevance 3/5)
- The model is claimed to have better taste in typography, color, spacing and layout, and to keep a consistent visual style across a whole presentation. It is also said to produce responsive layouts and polished interactive elements. ([What’s new with GPT-6.3 Astra?](../videos/2026-12-18-what-s-new-with-gpt-6-3-astra.md), 2026-12-18, relevance 3/5)
- In OpenAI's own comparison, reviewers preferred GPT-6.3 Astra's website designs over GPT-6.2 Astra's nearly four out of five times across 855 identical website prompts. ([What’s new with GPT-6.3 Astra?](../videos/2026-12-18-what-s-new-with-gpt-6-3-astra.md), 2026-12-18, relevance 3/5)
- GPT-6.3 Astra is claimed to retain prior feedback across long conversations and to better judge when to ask a follow-up question versus proceed with enough context. That bears directly on how often an agent interrupts the user for clarification. ([What’s new with GPT-6.3 Astra?](../videos/2026-12-18-what-s-new-with-gpt-6-3-astra.md), 2026-12-18, relevance 3/5)
- Deutsche Telekom co-developed the feature with OpenAI while the model was still being built, feeding back network integration findings. The team credits this with lower latency and better translation quality, compared with its older cycle of a year or more. ([How Deutsche Telekom is transforming telecommunications with OpenAI](../videos/2026-12-16-how-deutsche-telekom-is-transforming-telecommunications-with.md), 2026-12-16, relevance 2/5)

## Open questions

- Do GPT-6.3 Astra's design-taste claims hold against a real design system with tokens and constraints, or does it drift toward its own house style?
- Hydrogen figures conflict across sources (~60% on Terminal Bench 4 and ~3x faster vs 57% on TB 4.1 and 2.5x faster); which is accurate?
- How should agent UIs expose mid-task model routing and thinking-level choices (e.g. Neon/Hydrogen) without overwhelming users?
- Will restricted-access cyber models (Mythos, GPT-6 Cyber successor) remain gated, and how will safeguard differences between Fable and Mythos surface to developers?
- Can on-device paths (Firebase AI Logic, Gemma 4 in browser via LiteRT) be good enough for AI component libraries, or remain fallback-only?

## Changelog

_No changes yet._
