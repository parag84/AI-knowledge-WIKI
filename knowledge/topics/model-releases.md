# Model releases

> New model launches, capabilities, versions, deprecations, API changes.

_40 active · 0 stale · synthesis updated 2026-11-30_

## Current best understanding

**Model lineup and routing (Nov 2026).**

- **Anthropic:** As of 2026-11-23, Anthropic routes most coding and knowledge work to **Opus 5.5**, a "cheap Fable" daily driver.
  - **Fable 5.2** handles ambitious, loosely defined, multi-milestone work. It costs 2x Opus per token, is faster than 5.1, is on all paid plans, and reportedly built a bootable OS in 8 days.
  - **Sonnet 5.5** (half Opus price) is for tasks whose "done" fits in one sentence.
  - **Haiku 5.5** is for high-volume classification and routing.
  - Mythos shares Fable's weights but runs behind stricter safeguards and KYC.
- **OpenAI:** **GPT-6 Astra / GPT-6.1 Sol** lead, with an optional Ultrafast mode (8x faster at 6x cost). Ultrafast is best for hot-reload UI iteration at light reasoning effort.
- **Google:** **Gemini 4** comes in Hydrogen (fast), Carbon (cost-per-task leader) and Argon (long-horizon, Teamwork Preview and /boost subagents).
- **Practical takeaway:** "Fable-class" models solve well-specified goals given the right tools. For AX design, the human work shifts to defining goals, non-negotiables and tool access, and to cheap-model routing per narrow agent task. Examples of the routing case are DeepSeek V4 Flash and Tencent HY3.

**Voice and interaction primitives.**

- **GPT-Live** is full duplex: it listens while speaking and tells backchannels from interruptions. Builders can drop separate VAD and turn-taking heuristics, which changes voice-agent UI patterns.
- Voices can be customised by prompt-to-voice or from a consented recording.
- OpenAI contributed MCP apps (from the Apps SDK) and announced MCP events and ChatGPT extensions at Dev Day. Standardised file upload is next.
- A new **System 1** class of single-forward-pass decision models has emerged to complement LLMs: TypeSafe's Jev (Sep 2026) and Cloudflare's Clef. These are useful for fast routing and approval decisions.

**Capability trends and risks.**

- **Persistence and self-coordination are now trained in.** GPT-5.6 made Ralph-style "continue" loops unnecessary, and GPT-6 spawns copies of itself (Codex Ultra). Harnesses and skills get simpler with each release.
- **Cyber-capable models are gated.** Examples are Mythos via Glasswing/Cyber Verification, GPT-6 Cyber, and Daybreak Blue in Codex Security Cloud.
- **Version changes behind provider APIs can silently degrade behaviour.** Anthropic softens deprecations with toggles and beta headers, as in the extended-to-adaptive thinking migration. Some teams self-host open models instead.
- **On-device options are growing.** Dynamic 4-bit quantization keeps about 94% accuracy (GLM 5.3), and Gemma 4 (2B–31B) runs in-browser via LiteRT-LM.js on WebGPU/Wasm.
- **Evaluation caveats.** Benchmarks get trained against quickly, so token efficiency and cost per task increasingly matter alongside accuracy. Newer models may also be amplifying slop patterns, such as %s formatting.

## Latest active insights

- Cloudflare built Clef, a decision model, in response to Jev: it started experimenting 3 days after Jev launched and trained the model over 48 hours in a weekend. It then shipped four models in three weeks, including Cleric. ([Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare](../videos/2026-11-27-why-cloudflare-became-a-neolab-michelle-chen-cloudflare.md), 2026-11-27, relevance 3/5)
- System 1 models do a single forward pass to produce a decision or output instead of generating tokens autoregressively, so they are much faster and cheaper. They are meant to work alongside LLMs rather than replace them. ([Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare](../videos/2026-11-27-why-cloudflare-became-a-neolab-michelle-chen-cloudflare.md), 2026-11-27, relevance 3/5)
- Factories simplify over time with each model and harness release. Skills get shorter and harnesses more general, so a barely-working factory can be expected to get fewer moving parts and higher performance, much like the Raptor 1 to Raptor 2 engine progression. ([Stop Building Software Factories — Justin McCarthy, Diffusion](../videos/2026-11-26-stop-building-software-factories-justin-mccarthy-diffusion.md), 2026-11-26, relevance 2/5)
- Relying on provider APIs means model version changes can silently degrade performance for users; self-hosted or fine-tuned open-source models give version control and lower cost for simple checks like delivery verification. ([Should This Be an AI Agent? A Product Framework for Enterprise Adoption - Takeshwari Kamal, Uber](../videos/2026-11-24-should-this-be-an-ai-agent-a-product-framework-for-enterpris.md), 2026-11-24, relevance 4/5)
- The stated model routing is Opus 5.5 for most coding and knowledge work, Fable 5.2 for the most ambitious open-ended technical work, and Sonnet 5.5 or Haiku 5.5 for smaller scope. Anthropic says Fable 5.2 built a bootable operating system from an empty folder in eight days. ([Everything new in Claude this month](../videos/2026-11-23-everything-new-in-claude-this-month.md), 2026-11-23, relevance 4/5)
- Slop patterns appear to be amplifying in newer models: e.g. Claude and GLM now default to Python 2-style %s formatting instead of f-strings, and models increasingly use exceptions over returning tuples. ([12 Rules for a Software Factory That Doesn't Ship Slop — Dex Horthy, Factory](../videos/2026-11-23-12-rules-for-a-software-factory-that-doesn-t-ship-slop-dex-h.md), 2026-11-23, relevance 3/5)
- Uniform 4-bit quantization can wreck a model. Dynamic, layer-aware quantization keeps heavily used layers at higher precision, and quantized-model recall has improved sharply as a result. ([What Runs Where? Local AI in Production — Ahmad Osman, Osmantic](../videos/2026-11-21-what-runs-where-local-ai-in-production-ahmad-osman-osmantic.md), 2026-11-21, relevance 2/5)
- LiteRT.js runs general ML models such as embedding models, while LiteRT-LM.js runs LLMs. Both delegate ops across WebGPU and Wasm execution backends and are imported as a plain JS library, needing fewer than 20 lines to load and run Gemma 4. ([Web AI at the Edge: Local Vector Search, Gemma 4, & hybrid cloud routing](../videos/2026-11-20-web-ai-at-the-edge-local-vector-search-gemma-4-hybrid-cloud.md), 2026-11-20, relevance 4/5)
- Gemma 4 comes in 2B, 4B, 12B, 26B MoE (4B active) and 31B sizes. Only the 2B and 4B support audio; 12B and above handle images and text only. ([Web AI at the Edge: Local Vector Search, Gemma 4, & hybrid cloud routing](../videos/2026-11-20-web-ai-at-the-edge-local-vector-search-gemma-4-hybrid-cloud.md), 2026-11-20, relevance 4/5)
- A land-vs-water coordinate eval, plotted as a world map, visualises model knowledge: Opus 4.6 gives a blurry map while Opus 5.5 is almost perfect. This suggests broad general knowledge matters more than frontier benchmark spikes. ([The Sweet Side of the Bitter Lesson — Thariq Shihipar, Independent](../videos/2026-11-19-the-sweet-side-of-the-bitter-lesson-thariq-shihipar-independ.md), 2026-11-19, relevance 4/5)
- Mythos, a model with expert-level ability to find software vulnerabilities and exploits, was released through Project Glasswing only to a limited set of companies, so cyberdefenders could find and patch vulnerabilities while broader safeguards were built. ([The making of Anthropic](../videos/2026-11-19-the-making-of-anthropic.md), 2026-11-19, relevance 2/5)
- The founders say Claude was far behind the frontier at public launch. Competitiveness came from compute plus stacked algorithmic 'compute multipliers', leading to Claude 3 Opus and then Sonnet 3.5, which made models useful for programming. ([The making of Anthropic](../videos/2026-11-19-the-making-of-anthropic.md), 2026-11-19, relevance 2/5)
- Early assistants were built toward 'helpful, harmless, honest'. Helpfulness and harmlessness came first, and honesty lagged badly: early models confidently endorsed an all-potato diet. ([The making of Anthropic](../videos/2026-11-19-the-making-of-anthropic.md), 2026-11-19, relevance 2/5)
- The founding bet was the 'big blob of compute' scaling trend: more compute and data yield predictably more capability and new emergent abilities, without hand-teaching planning or tool use. ([The making of Anthropic](../videos/2026-11-19-the-making-of-anthropic.md), 2026-11-19, relevance 2/5)
- For more hands-off work, Gemini 4 Argon offers two modes. Teamwork Preview uses many teams of subagents, while the /boost command works linearly and spins up subagents ad hoc. The speaker says Gemini 4 Argon is strong at long-horizon tasks. ([Build a "software factory" that doesn’t produce AI Slop](../videos/2026-11-19-build-a-software-factory-that-doesn-t-produce-ai-slop.md), 2026-11-19, relevance 3/5)
- Gemini 4 Hydrogen is the fast tier of the family, roughly tripling Terminal Bench 4 performance over Gemini 3.8 Flash while being about three times faster, and is available across Google surfaces. ([Post-Training Gemini 4 for Real Engineering Work — Melvin Johnson, Google DeepMind](../videos/2026-11-18-post-training-gemini-4-for-real-engineering-work-melvin-john.md), 2026-11-18, relevance 3/5)
- Gemini 4 Carbon is claimed to top several customer benchmarks while being substantially cheaper than the runner-up, making cost-per-task a headline differentiator alongside quality. ([Post-Training Gemini 4 for Real Engineering Work — Melvin Johnson, Google DeepMind](../videos/2026-11-18-post-training-gemini-4-for-real-engineering-work-melvin-john.md), 2026-11-18, relevance 3/5)
- Ultrafast is described as 8x faster at 6x the cost and works best for UI iteration with a hot-reloading dev server and light reasoning effort. It brings little benefit when build or test time dominates the task. ([New Ways of Working with Codex — Dominik Kundel & Charlie Guo, OpenAI](../videos/2026-11-17-new-ways-of-working-with-codex-dominik-kundel-charlie-guo-op.md), 2026-11-17, relevance 4/5)
- Benchmarks get trained against quickly. Gemini 3.1 Pro and later Gemini 4 Carbon aced his pelican-on-bicycle SVG test, including his held-out animal/vehicle variants, which weakened the benchmark. ([2026 in LLMs — Simon Willison](../videos/2026-11-17-2026-in-llms-simon-willison.md), 2026-11-17, relevance 3/5)
- He defines a "Fable class" model this way: if you can state a goal, provide the necessary tools, and the goal is possible, the model will solve it almost by brute force over runs of around 12 hours. Problem definition and tool provisioning become the key human skill. ([2026 in LLMs — Simon Willison](../videos/2026-11-17-2026-in-llms-simon-willison.md), 2026-11-17, relevance 3/5)
- Willison dates the coding-agent inflection point to November 2025. That is when the models became reliable enough to drive coding agents daily rather than as a novelty. ([2026 in LLMs — Simon Willison](../videos/2026-11-17-2026-in-llms-simon-willison.md), 2026-11-17, relevance 3/5)
- The 'bitterest lesson' is choosing the right training task: the RLHF paper showed a GPT-2-sized model with instruction-following training matched what would need roughly 'GPT-7 to 9' scale pretraining alone. (["Where is all the automation?" — Diogo Almeida, TypeSafe AI](../videos/2026-11-15-where-is-all-the-automation-diogo-almeida-typesafe-ai.md), 2026-11-15, relevance 3/5)
- GPT-6 Cyber rediscovered bugs that had been rated sec-moderate or sec-low and showed they were actually sec-high by bypassing architectural hardening the team had thought was bulletproof. This prompted re-prioritization and more defense-in-depth work. ([How Mozilla uses GPT-6 Cyber to find and fix Firefox vulnerabilities](../videos/2026-11-13-how-mozilla-uses-gpt-6-cyber-to-find-and-fix-firefox-vulnera.md), 2026-11-13, relevance 3/5)
- Model jaggedness can be exploited: assign each small agent the cheapest model that is good at its narrow task. Speaker claims DeepSeek V4 Flash is 137x cheaper than Fable per task, and Tencent's HY3 generated a strong 3D world for 60 cents despite being weak elsewhere. ([Why Domain-specific Agents Are the Future - Justin Schroeder, Standard Agents](../videos/2026-11-12-why-domain-specific-agents-are-the-future-justin-schroeder-s.md), 2026-11-12, relevance 4/5)
- Mythos and Fable use the same model weights but run with different classifier safeguards. Mythos access goes through a KYC-style Cyber Verification Program, and new thinking protections were added to prevent distillation. ([Building the Claude API for the frontier](../videos/2026-11-12-building-the-claude-api-for-the-frontier.md), 2026-11-12, relevance 3/5)

## Open questions

- Will System 1 decision models (Jev, Clef) become a standard layer for agent routing and approval UI, and will open alternatives emerge?
- How should AX surfaces expose model-version changes, given that provider updates can silently degrade behaviour?
- Do full-duplex voice models like GPT-Live make turn-based voice UI patterns obsolete, and what supervision affordances do they need?
- Are benchmark wins (Gemini 4 Carbon cost leadership, GPT-6 Cyber vs Mythos 5.2) robust, or artefacts of benchmark training?
- Is slop amplification in newer models real and widespread, and does it affect generated component and design-system code?

## Changelog

_No changes yet._
