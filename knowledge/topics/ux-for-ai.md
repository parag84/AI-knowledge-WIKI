# UX for AI

> Interaction design for AI and agentic products, trust, transparency, generative UI, AX.

_284 active · 0 stale · synthesis updated 2026-12-07_

## Current best understanding

**Approval and autonomy (as of Dec 2026).** The field has converged on *earned, risk-tiered autonomy* rather than per-call consent clicks.

- Asking users to click "allow" on every tool call fails. Auto mode is the default in Claude Code and Managed Agents: a classifier reads plain-English trust lists and is backed by online and offline checks.
- Permissions should grow or shrink on evidence. Repeatedly requested access gets promoted, and unused access is pruned (e.g. GitHub unused for 2 weeks).
- Review and merge follow risk lanes. Low risk auto-ships, medium gets one reviewer, high (auth, billing, migrations, one-way doors, and anything *unknown*) needs specs and plans reviewed. Autonomy ladders at Meta and Factory raise levels based on track record or regret-free merge rate.
- Gates must be enforced in code, not prompts. Use deterministic pause nodes, single-use approvals bound to an action identity, and a third tool state, *unknown*. "Submitted is not confirmed": the app keeps the record of what actually happened.
- Supervision surfaces are shifting to verification. Useful patterns:
  - latest-semantic-step views (Antigravity)
  - orchestrator chats that only delegate (Factory Workstreams)
  - daily digests and bulk review inboxes
  - visible AI edits in shared artifacts (Claude Sheets)
  - PRs carrying intent, door classification, semantic diffs and validation videos
  - a precision-before-recall approach for AI reviewers

**Generative and intent-driven UI.** Two patterns matter most for design systems:

- **A2UI.** The LLM composes from a fixed, team-owned catalog of low-level primitives plus high-level components. A client renderer adapts the result per surface. This is more testable than freeform output. Start with 5–6 components at the 3–5 high-value moments, and keep muscle-memory actions stable.
- **Intent cards.** Workday's prototype uses a fast decision model (Jev) to pick intent cards as the user types, with a chat fallback, collision evals and 96% accuracy across 7 cards.

MCP Apps and the ChatGPT/Codex plugin extensions (Nov–Dec 2026) make component libraries agent-addressable:

- side-panel and conversation-panel entry points
- update-model-context, so UI selection becomes context
- @-mention search tools
- annotation APIs that mark design-system components as selectable or editable
- WebMCP site tools

Context can enter from either side, through UI selection or composer mentions. Selection-as-scope (Whiteboards, Sites Annotate) beats describing referents in prose. Mandatory tool annotations (read-only vs destructive) drive auto-approval in OpenAI plugin submissions.

**Proactive, voice and latency.**

- Agents increasingly initiate: Claude Duet, ChatGPT Dots, and event- or schedule-triggered agents. Their check-ins should be actionable proposals, and "useful silence" counts as a success state.
- Provisional actions (tentative holds, drafts rather than sends) keep the final step with the user. Per-app approval rules and explicit per-Site permission grants should make clear whose identity each action uses.
- GPT-Live (Dec 2026) is full duplex. It handles backchannels and interruptions without VAD and delegates work to backend models while it keeps talking. Progress narration should stay silent unless the user asks, and quality should be evaluated separately for conversation and for task completion.
- Human latency thresholds still apply: 100 ms feels instant, 1 s keeps the train of thought, 10 s triggers a task switch. The median coding-agent turn is 63 s, so async, status-reporting UIs are necessary. Out-of-sync status sends users back to compulsive manual checking.

## Latest active insights

- Asking users to click "allow" on tool calls doesn't work. The speaker recommends auto mode or an automated approval system, backed by online classifiers and offline checks. ([Machine Trust — CJ Avilla, Anthropic](../videos/2026-12-06-machine-trust-cj-avilla-anthropic.md), 2026-12-06, relevance 4/5)
- Permissions should shrink based on evidence. Access an agent repeatedly requests can be promoted at the agent level, and unused access can be pruned back to base, for example GitHub access unused for two weeks. ([Machine Trust — CJ Avilla, Anthropic](../videos/2026-12-06-machine-trust-cj-avilla-anthropic.md), 2026-12-06, relevance 4/5)
- The full F1 demo pipeline (two Fivetran connectors written by Codex via the connector SDK skill, BigQuery, dbt, Gemini agent) took about 5 hours to build, and in use the agent does reconnaissance queries and asks clarifying questions before writing large multi-join SQL. ([The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran](../videos/2026-12-05-the-new-job-of-the-data-team-is-providing-context-to-ai-geor.md), 2026-12-05, relevance 3/5)
- The naive 'make it better' move for an agent UI is adding detail to every step and knobs for everything. Dey argues teams should define what 'better' means at each iteration rather than accept the agent's first output. ([Judgement Is the Last Job — Ishaan Dey, Google DeepMind](../videos/2026-12-05-judgement-is-the-last-job-ishaan-dey-google-deepmind.md), 2026-12-05, relevance 4/5)
- Antigravity redesigned its agent manager to show only the latest thing the agent is doing, summarized semantically, instead of a wall of text and tool calls, so users carry less cognitive load and can multitask across agents. ([Judgement Is the Last Job — Ishaan Dey, Google DeepMind](../videos/2026-12-05-judgement-is-the-last-job-ishaan-dey-google-deepmind.md), 2026-12-05, relevance 4/5)
- Turn-based queuing of instructions made sense for weaker models; with smarter long-running agents, a better pattern is to hand the agent user intent immediately and let it decide whether to orchestrate workers or defer the task. ([Judgement Is the Last Job — Ishaan Dey, Google DeepMind](../videos/2026-12-05-judgement-is-the-last-job-ishaan-dey-google-deepmind.md), 2026-12-05, relevance 4/5)
- Use three lanes: low risk auto-approves (even 30% of PRs yields big throughput), medium requires human review of PR or work package, and high additionally requires review of specs and plans; treat 'unknown' as high risk. ([Should This Merge? — Itamar Friedman, Qodo](../videos/2026-12-04-should-this-merge-itamar-friedman-qodo.md), 2026-12-04, relevance 4/5)
- Risk output should read like a senior reviewer: an overall level, one sentence per dimension, a next step, links to a full report, plus a ready prompt an agent can use to lower risk (e.g. medium to low). ([Should This Merge? — Itamar Friedman, Qodo](../videos/2026-12-04-should-this-merge-itamar-friedman-qodo.md), 2026-12-04, relevance 4/5)
- Sites has an Annotate mode where the user clicks a region of the generated site and leaves a comment describing the change. This is a spatial feedback pattern rather than a purely chat-based one. ([Build your first Site | Getting Started with ChatGPT Sites · Ep. 1](../videos/2026-12-04-build-your-first-site-getting-started-with-chatgpt-sites-ep.md), 2026-12-04, relevance 3/5)
- The ChatGPT desktop app lets users select a specific part of a message and reply to it directly, which makes working through a list of clarifying questions easier. ([Build your first Site | Getting Started with ChatGPT Sites · Ep. 1](../videos/2026-12-04-build-your-first-site-getting-started-with-chatgpt-sites-ep.md), 2026-12-04, relevance 3/5)
- Asking ChatGPT to 'show me three different layouts before you start building' produces mockups the user can compare and combine, such as merging the first and second, before code is generated. ([Build your first Site | Getting Started with ChatGPT Sites · Ep. 1](../videos/2026-12-04-build-your-first-site-getting-started-with-chatgpt-sites-ep.md), 2026-12-04, relevance 3/5)
- Adding a line asking ChatGPT to pose clarifying questions before building helps turn a fuzzy idea into a sharper spec through back-and-forth collaboration. ([Build your first Site | Getting Started with ChatGPT Sites · Ep. 1](../videos/2026-12-04-build-your-first-site-getting-started-with-chatgpt-sites-ep.md), 2026-12-04, relevance 3/5)
- Sign in with ChatGPT gives a Site the user's identity and email when available. Creators can use it to prefill forms or to gate access by checking the email against an allowlist, as the family meal planner does. ([Build Sites others can use | Getting Started with ChatGPT Sites · Ep. 2](../videos/2026-12-04-build-sites-others-can-use-getting-started-with-chatgpt-site.md), 2026-12-04, relevance 3/5)
- GPT-Live separates the voice conversation from deeper work: it hands off to another model or agent, keeps talking with the user, and brings the result back when ready, so backend models can be upgraded without changing the voice model and existing text agents can be voice-enabled by connecting GPT-Live to them. ([Evolution of voice agents](../videos/2026-12-04-evolution-of-voice-agents.md), 2026-12-04, relevance 4/5)
- GPT-Live is full duplex: it listens and speaks simultaneously, deciding many times per second whether to speak, keep listening, pause, interrupt or invoke a tool, which lets it tell an acknowledgment from an interruption and even interrupt the user (e.g., live corrections in language learning). ([Evolution of voice agents](../videos/2026-12-04-evolution-of-voice-agents.md), 2026-12-04, relevance 4/5)
- Turn-based systems rely on voice activity detection (silence detection), optionally plus checks for whether an utterance sounds complete, to decide when the user is done; this causes premature replies during thinking pauses and false stops on backchannels like "Mm-hmm". ([Evolution of voice agents](../videos/2026-12-04-evolution-of-voice-agents.md), 2026-12-04, relevance 4/5)
- Cascaded voice systems chain speech-to-text, a language model and text-to-speech; each handoff adds latency and the transcript loses tone and emphasis, so sarcasm and similar cues are lost. ([Evolution of voice agents](../videos/2026-12-04-evolution-of-voice-agents.md), 2026-12-04, relevance 4/5)
- User context (attention span, power-user status) can be fed to the LLM to vary UI density, but Vishal cautions that simple if-else or configuration-driven UI (around since 2016) often suffices. ([Generative UI with A2UI](../videos/2026-12-04-generative-ui-with-a2ui.md), 2026-12-04, relevance 5/5)
- Keep core, muscle-memory actions stable and use generative UI for long-tail tailored workflows; A2UI fits high-trust cases, while from-scratch generated widgets (e.g., Antigravity's codebase dependency visualization) fit high-tolerance cases. ([Generative UI with A2UI](../videos/2026-12-04-generative-ui-with-a2ui.md), 2026-12-04, relevance 5/5)
- Start small: let the LLM choose among five or six components, keep the rest as text, and target the three to five high-value moments (risk, missing insurance, extra fees, confirmation before long jobs) rather than measuring perfection across all cases. ([Generative UI with A2UI](../videos/2026-12-04-generative-ui-with-a2ui.md), 2026-12-04, relevance 5/5)
- The agent receives the catalog plus a 'skill' teaching it the A2UI language; its output is a series of composition steps, and a client-side A2UI renderer decodes them so one definition renders differently on phone, web or watch. ([Generative UI with A2UI](../videos/2026-12-04-generative-ui-with-a2ui.md), 2026-12-04, relevance 5/5)
- A2UI splits components into low-level primitives (text, links, action cards) and team-defined high-level components (flight card, payment screen, date picker) composed from those primitives and reusable from existing HTML/CSS. ([Generative UI with A2UI](../videos/2026-12-04-generative-ui-with-a2ui.md), 2026-12-04, relevance 5/5)
- Vishal argues generative UI assembled from a fixed component catalog is easier to test and evaluate than freeform text, because composition shrinks the model's action space (though it is still large, 'n cross n' possibilities). ([Generative UI with A2UI](../videos/2026-12-04-generative-ui-with-a2ui.md), 2026-12-04, relevance 5/5)
- MCPJam publishes an open-source 'Can I use'-style capability matrix for MCP clients. It shows per-capability adoption percentages (elicitation, MCP Apps, MCP events, tasks, skills over MCP, pagination following), so you can check whether to build a feature before relying on it. ([The Context ft. MCPJam](../videos/2026-12-04-the-context-ft-mcpjam.md), 2026-12-04, relevance 4/5)
- Sites can trigger actions in the visitor's tools, such as a button that creates Gmail drafts from a template the visitor built. Creating drafts rather than sending keeps the final send step with the user. ([Connect tools to your Site | Getting Started with ChatGPT Sites · Ep. 3](../videos/2026-12-04-connect-tools-to-your-site-getting-started-with-chatgpt-site.md), 2026-12-04, relevance 4/5)

## Open questions

- How many layers of agents-watching-agents (guardian agents, auto-mode classifiers) are acceptable before a human must be accountable, especially under the EU AI Act?
- Will A2UI-style catalog composition or from-scratch generated widgets win for enterprise design systems, and how should catalogs be governed and versioned?
- How should products communicate builder vs visitor identity and per-site permissions in ChatGPT Sites and similar surfaces without adding consent fatigue?
- Which MCP client capabilities (MCP Apps, elicitation, skills over MCP, i18n via SEP-2792) will be widely supported after the end-of-Q1 2027 spec release?
- Can proactive agents (Dots, Duet) calibrate interruptions well enough to avoid the decision fatigue and compulsive checking seen with multi-agent coding workflows?

## Changelog

_No changes yet._
