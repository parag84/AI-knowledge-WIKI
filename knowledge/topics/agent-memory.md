# Agent memory & context

> Persistent cross-session memory, context compaction and context engineering for agents.

_128 active · 0 stale · synthesis updated 2026-12-14_

## Current best understanding

**For AX design, the key point as of Dec 2026 is that memory is product surface, not plumbing.** Several teams converge on the same pattern:
- Agents write candidate memories in the hot path.
- An offline **dreaming** pass consolidates, deduplicates and fixes them. This is in Anthropic Managed Agents (research preview), LangChain and Databricks.
- Parallel agents propose memories into a branch (Neon branchable Postgres) that is merged only if it generalises.

Design implications for Parag:
- Show memory as a visible, editable list with roughly 10 absolute rules set before the first prompt.
- Expose versions, diffs and audit trails rather than a flat store.
- Make sure 'clear chat' controls actually match what the agent sees.
- Treat portability as a buying criterion. The AAIF's 4-question test (Dec 2026) asks whether memory and traces can be exported, and says most stacks pass only 2 of 4.
- Memory poisoning is real, both from spam email to Gemini and from locked-in wrong facts in Pokémon. Prompt-level memory is a suggestion, not a guarantee, so deterministic gates and linters must stay in place.

**Context engineering is now mostly harness design.** Use a tiny AGENTS.md map (one team caps it at 21 lines) plus markdown plans and task lists on disk. Add skills with three-stage progressive disclosure and progressive MCP tool exposure (Neo4j cut 16 tools to a 6-tool core). Curate and trim context rather than dumping everything in:
- Query-specific excerpts are about 16x cheaper than full pages.
- Pre-aggregated views cut about 150k tokens to about 1k.
- Capping, filtering and folding tool outputs halved per-task cost ($2.42 to $1.10).

Compaction is server-side and RL-trained: OpenAI Responses API `/compact` and Codex, Gemini Managed Agents (Interactions API), and Anthropic's compaction API. The full history is kept server-side for audit. Stateful APIs send only the marginal turn plus a previous response ID; Anthropic 'messages threads' was reportedly announced in Dec 2026. Even so, auto-compaction drops details, as with GPT-Live and OpenAI voice, so apps should persist critical state themselves. Compact before price cliffs, e.g. at 90k tokens for Claude Haiku 5.5, and aim for prompt-cache hit rates of about 90%.

**Long-horizon agents need forgetting as much as remembering.** Context inertia, idea basins and 'desire paths' (casual approvals hardening into precedent) mean compaction alone is not enough. Periodic context wipes that keep environment state work better, as in Anthropic's Memento and Microsoft's Fork and Flush.

Other durable tactics:
- Prune append-only notes with a separate model.
- Keep throwaway migration skills separate from permanent goal-state skills.
- Keep traces as the record of intent: re-read them for PR descriptions and audits instead of trusting a compacted session.
- Split machine state from conversation state: environment IDs, Agent Substrate snapshots and durable workflows (Temporal, Vercel Workflow SDK) let agents suspend for days while waiting on humans.

Memory benefit scales with the model. Sonnet 4.6 barely used memory on CL Bench, while Sonnet 5, Opus 5.5 and Fable 5 wrote tighter, more useful memory.

## Latest active insights

- Server-side compaction creates a new compact ID with a summary of prior history, and it should preserve task constraints, unfinished work, retrieved source documents and executed calls while dropping superfluous logs. The full uncompacted history is still retained server-side for audit and traceability. ([Keep the Harness, Own Your Inference — Francisco Javier Arceo, Baseten](../videos/2026-12-13-keep-the-harness-own-your-inference-francisco-javier-arceo-b.md), 2026-12-13, relevance 3/5)
- Stateful APIs send only the marginal turn plus a previous response ID instead of the full history, which improves network efficiency and gives hints for KV and prompt caching in long coding sessions. ([Keep the Harness, Own Your Inference — Francisco Javier Arceo, Baseten](../videos/2026-12-13-keep-the-harness-own-your-inference-francisco-javier-arceo-b.md), 2026-12-13, relevance 3/5)
- Mine recurring gate failures (outdated libraries, missing tenant filters, weak mocks) to update repository skill files, but write the deterministic gate first and the skill second, keeping the gate active. ([How to trust your AI coding agents](../videos/2026-12-12-how-to-trust-your-ai-coding-agents.md), 2026-12-12, relevance 3/5)
- Human replies to tagged reviews are written into memory and skills, such as writing-style rules. Swarm size can grow fast as research agents add 3–4 new agents a day, so duplicate agents must be pruned periodically to control token cost. ([What It Takes to Run a Company on Agent Swarms — Karan Vaidya, Composio](../videos/2026-12-12-what-it-takes-to-run-a-company-on-agent-swarms-karan-vaidya.md), 2026-12-12, relevance 4/5)
- Onboarding carries over existing Claude account memory, skills and connected apps. To get past a blank start, it suggests the prompt 'What could you take on for me this week?' ([How to get the most out of Claude Duet](../videos/2026-12-12-how-to-get-the-most-out-of-claude-duet.md), 2026-12-12, relevance 5/5)
- Users can tell the agent what to notify them about and how often, and the agent saves these as notes. Giving reasons along with the rule, such as 'tell me what else it affects', gives it more context for future decisions. ([How to get the most out of Claude Duet](../videos/2026-12-12-how-to-get-the-most-out-of-claude-duet.md), 2026-12-12, relevance 5/5)
- The reasoning traces ran to millions of words, far too much for a person to read. To audit how the discovery happened, the scientist used a second Claude to search all the transcripts for where the agents discussed the new gene family. ([What could AI help us discover?](../videos/2026-12-11-what-could-ai-help-us-discover.md), 2026-12-11, relevance 3/5)
- Sub-agents are given tools to write and execute code, search and download from the internet, and query databases and literature. They also leave shared notes for each other, for example warning other agents not to use a buggy tool. ([What could AI help us discover?](../videos/2026-12-11-what-could-ai-help-us-discover.md), 2026-12-11, relevance 3/5)
- Sessions per developer plateau at each stage of supervision. One or two sessions caps at 2–3 because the human is the feedback loop. Memory plus schedules on always-on remote machines reaches 10–20. Assembly-line pipelines reach 20–40. An orchestrator agent supervising other agents reaches 50+. ([Ship More as a Team of One with Kiro Crew — Doug Clauson, Kiro](../videos/2026-12-11-ship-more-as-a-team-of-one-with-kiro-crew-doug-clauson-kiro.md), 2026-12-11, relevance 3/5)
- Package specialised workflows and scripts as modular skills on disk that are loaded into context only when needed. The video's example is Cloud Run or IAM instructions, which shouldn't be in every run. ([What is loop engineering? A Google engineer explains](../videos/2026-12-11-what-is-loop-engineering-a-google-engineer-explains.md), 2026-12-11, relevance 4/5)
- Fight context rot by giving the agent a concise context map, such as an AGENTS file describing repo structure and where to look, rather than a large manual. Pair it with markdown plans and task lists on disk that record what is done, what failed and what is next. ([What is loop engineering? A Google engineer explains](../videos/2026-12-11-what-is-loop-engineering-a-google-engineer-explains.md), 2026-12-11, relevance 4/5)
- Reading pre-aggregated continuous materialized view counters instead of raw wide-column rows cut per-question context from nearly 150,000 tokens to just over 1,000, a claimed LLM token cost reduction of over 99%. ([Conversational Analytics for Bigtable: Live NoSQL triage to action in under 5 minutes](../videos/2026-12-10-conversational-analytics-for-bigtable-live-nosql-triage-to-a.md), 2026-12-10, relevance 3/5)
- Repo-specific conventions are kept out of the base reviewer and put in a REVIEW.md file to avoid overfitting. By default the tool focuses on bugs that would break production. ([Claude Code Review, explained](../videos/2026-12-10-claude-code-review-explained.md), 2026-12-10, relevance 3/5)
- A curated knowledge loop gathers docs, specs, business decisions, and lessons from past reviews and outages, and feeds them to every agent. This should get coding agents right the first time more often and cut down on review laps. ([Building a Safe Software Factory — Andrew Finch, Sonar](../videos/2026-12-10-building-a-safe-software-factory-andrew-finch-sonar.md), 2026-12-10, relevance 3/5)
- Return query-specific excerpts rather than whole pages. Processing raw pages costs roughly 16x more tokens than a targeted excerpt: the Nobel lithium-ion example needs about 500 characters versus thousands for the full Wikipedia page. Pinner estimates that 10 searches reading 5 pages each at about 16K of HTML per page comes to roughly 860K tokens. ([What Your AI Doesn't Know: The Latest Trends in Agent Searches — Jeffrey Pinner, Exa](../videos/2026-12-10-what-your-ai-doesn-t-know-the-latest-trends-in-agent-searche.md), 2026-12-10, relevance 3/5)
- Page drafting uses the user's memory of past conversations ('use what you know about me') to personalize the first draft, which shifts authorship toward an intent-first prompt. ([Getting started with ChatGPT Space](../videos/2026-12-10-getting-started-with-chatgpt-space.md), 2026-12-10, relevance 4/5)
- Durable execution splits an agent into a deterministic workflow plan and non-deterministic activities (model, tool and API calls). Event history and checkpoints let a new worker resume at the failed step, and worker placement should follow SLOs and cache placement rather than deployment convenience. ([Seriously, whats the difference? Praneeth Kamalaksha Patil, CoreWeave](../videos/2026-12-10-seriously-whats-the-difference-praneeth-kamalaksha-patil-cor.md), 2026-12-10, relevance 3/5)
- An end-of-day voice transcription dump into markdown files, plus a "Grill Me" skill that interviews the user, builds context the agent can query months later. The speaker used it to write his six-month performance review summary in minutes. ([AFK Engineering (Part 1): From Terminal to Remote Agents — Ivan Leo, Google DeepMind](../videos/2026-12-09-afk-engineering-part-1-from-terminal-to-remote-agents-ivan-l.md), 2026-12-09, relevance 4/5)
- Conversation state and machine state are separated. The environment ID returned by the first call can be reused in later requests or by other agents and sub-agents, so files persist across agents while conversation context stays per interaction. ([AFK Engineering (Part 2): Gemini Managed Agents — Philipp Schmid, Google DeepMind](../videos/2026-12-09-afk-engineering-part-2-gemini-managed-agents-philipp-schmid.md), 2026-12-09, relevance 3/5)
- Gemini Managed Agents runs a server-side agent loop in a remote sandbox from a single Interactions API call: you pick an agent (antigravity preview), a model in agent config, an environment set to remote, streaming, and an input. Google Search, code execution and file system tools are built in, and context is compacted automatically. ([AFK Engineering (Part 2): Gemini Managed Agents — Philipp Schmid, Google DeepMind](../videos/2026-12-09-afk-engineering-part-2-gemini-managed-agents-philipp-schmid.md), 2026-12-09, relevance 3/5)
- Repeated workflows can be turned into skills by the agent itself, shown as a reviewable card, kept updated in conversation, and evaluated nightly against past workflows on a schedule, flagging changes that need human review. ([What's new with the Gemini agent: live demos from Google team](../videos/2026-12-09-what-s-new-with-the-gemini-agent-live-demos-from-google-team.md), 2026-12-09, relevance 4/5)
- Long-running proactive agents degrade when actions complete outside connected channels; Terrence fixed his daily chief-of-staff briefing by having Gemini maintain a ledger spreadsheet with human-readable item IDs that he marks done in chat each morning. ([What's new with the Gemini agent: live demos from Google team](../videos/2026-12-09-what-s-new-with-the-gemini-agent-live-demos-from-google-team.md), 2026-12-09, relevance 4/5)
- Lavi recommends configuring memory before the first prompt with around 10 absolute rules (e.g. never write into docs or resolve comments without review), since user anxiety comes from agents doing unexpected things; memory is a visible, editable list in the UI. ([What's new with the Gemini agent: live demos from Google team](../videos/2026-12-09-what-s-new-with-the-gemini-agent-live-demos-from-google-team.md), 2026-12-09, relevance 4/5)
- An autonomous investigation agent can produce a hypothesis tree when an alert fires. In this demo it pinpointed a new synthesizer-agent prompt that exceeded the allowed context window, so the incident was fixed and redeployed within minutes. ([Monitoring & Optimizing Production AI with Datadog & Google Cloud Vertex AI](../videos/2026-12-08-monitoring-optimizing-production-ai-with-datadog-google-clou.md), 2026-12-08, relevance 3/5)
- The Agentic AI Foundation proposes a four-question portability test for any agent stack: can you swap the model, move tools (MCP/A2A), export agent memory, and export traces. It says most stacks score 2 of 4 and advises buyers to put memory and trace export into contracts. ([AI Engineer Sydney 2026 Keynote Livestream | Day 2](../videos/2026-12-08-ai-engineer-sydney-2026-keynote-livestream-day-2.md), 2026-12-08, relevance 4/5)

## Open questions

- Stateless resend vs stateful marginal-turn APIs (Responses previous_response_id, Anthropic messages threads): which will become the default, and how does it change what 'clear chat' or 'forget' means in the UI?
- Should compaction be left entirely to RL-trained models, given that one harness summarization shunt lost 16 accuracy points and auto-compaction is known to drop critical details?
- How much user visibility and control over dreaming and memory consolidation is right (editable lists, diffs, merge approvals) before it becomes review overhead?
- Will memory and trace export become a real standard (AAIF portability test), or will memory stay locked into each vendor's managed-agents stack?
- Can periodic context wipes and pruning be governed safely when self-authored skills and memories accrue conflicting fixes over months?

## Changelog

_No changes yet._
