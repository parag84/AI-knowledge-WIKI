# Agents

> Agent architectures, planning, memory, multi-agent orchestration, agent frameworks.

_490 active · 0 stale · synthesis updated 2026-12-14_

## Current best understanding

**AX and supervision patterns (as of Dec 2026).** Delegation is moving from turns to *standing goals* and proactive agents. Claude Duet left research preview in Dec 2026: it messages first with a morning brief and asks before it **sends, pays, signs or deletes**. ChatGPT Dots and Antigravity follow the same direction. Factory replaced Missions with Workstreams because plan-everything-upfront UX failed. A conversational orchestrator that agents report back to (finished, blocked, plan changed) works better, alongside model-driven orchestration instead of rigid DAGs.

The winning UI primitives for Parag's AI component library:
- semantic "latest step" status instead of tool-call walls (Antigravity)
- sub-agents as separate, pop-out chats (AHP 1.0)
- proposal and draft cards with one-tap Approve, tentative holds, and blank-not-hallucinated unknowns
- numbered recommended decisions that accept terse replies like "3B" (LPlan)
- inline comments addressed to the agent (ChatGPT pages)
- daily digests with tiered autonomy (Meta L1–L3, Factory regret-free merge rate)

Sessions per developer plateau by supervision mode: about 2–3 hand-held, 10–20 with memory plus schedules, and 50+ with an orchestrator. Clarifying-question fatigue grows with agent count, so attention design matters as much as approval design.

**Architecture.** Converging practices:
- Harness (brain, holding credentials) runs separately from sandboxes (hands) that are snapshotted, forked and resumed cheaply: Claude and Gemini Managed Agents, Agent Compute Engine, Agent Substrate, Vercel eve.
- Durable execution, with orchestrator-minted idempotency keys and saga-style pivots, lets sessions sleep for days awaiting approval.
- Approvals, permissions and identity are enforced in the framework, OS or gateway, never in the prompt. Examples include three-tier base/session/ceiling policies, per-agent runtime identity, and scoped tokens.
- Memory is written in the hot path and consolidated offline by "dreaming" jobs with pruning.
- Repeated corrections become deterministic hooks or scripts.
- Cheap System 1 decision models (Jev, Clef) handle routing and judging.
- MCP is extending with events and skills-over-MCP. Behaviour now depends more on the client and harness than on the model.

**Quality loop.** Use fresh-context, cross-model reviewers and finder/verifier agreement. Visual critics (Gemini 4 Hydrogen, headless-browser screenshots) catch UI bugs that tests miss. Behavioural trace evals check things like "asked clarifying question?" and "loaded skill?". Re-test harness scaffolding on every model generation, since Fable-class models (Fable 5.2, Opus 5.5, GPT-6, Gemini 4 Carbon) brute-force well-specified goals.

## Latest active insights

- Omnigent's own repo uses an issue pipeline where an agent first reproduces a reported issue and hands the repro to an 'OmniResolve' agent that proposes a PR and works with maintainers, motivated by roughly 4,400 PRs in a month. ([Agentic Code Review with Omnigent — Elise Gonzales & Bradford Chang, Databricks](../videos/2026-12-13-agentic-code-review-with-omnigent-elise-gonzales-bradford-ch.md), 2026-12-13, relevance 3/5)
- Repairs are human-triggered by posting a PR comment; the bot acknowledges with an eyes emoji and returns a diff plus a regression test, kept manual because the GitHub runner is not sandboxed. ([Agentic Code Review with Omnigent — Elise Gonzales & Bradford Chang, Databricks](../videos/2026-12-13-agentic-code-review-with-omnigent-elise-gonzales-bradford-ch.md), 2026-12-13, relevance 3/5)
- Review behaviour is retuned by editing a single 'focus' prompt line in a review YAML, e.g. asking for production readiness, backward compatibility, failure handling, missing tests, file/line evidence, impact and a suggested test, while skipping style-only feedback. ([Agentic Code Review with Omnigent — Elise Gonzales & Bradford Chang, Databricks](../videos/2026-12-13-agentic-code-review-with-omnigent-elise-gonzales-bradford-ch.md), 2026-12-13, relevance 3/5)
- Running the same PR review across two different harnesses/models and consolidating results surfaces findings one alone misses; in the demo only Claude Code flagged that the new test could not catch the leak. ([Agentic Code Review with Omnigent — Elise Gonzales & Bradford Chang, Databricks](../videos/2026-12-13-agentic-code-review-with-omnigent-elise-gonzales-bradford-ch.md), 2026-12-13, relevance 3/5)
- Agent swarms that branch from a shared cached prefix checkpoint avoid cold-start compute. The speaker expects agents to increasingly spawn and configure their own sub-agents via containers and skills APIs. ([Keep the Harness, Own Your Inference — Francisco Javier Arceo, Baseten](../videos/2026-12-13-keep-the-harness-own-your-inference-francisco-javier-arceo-b.md), 2026-12-13, relevance 3/5)
- vLLM Agentic API normalizes OpenAI Responses and Anthropic Messages contracts over open inference engines and persists state in SQLite locally or PostgreSQL for multi-tenant, sharded deployments. ([Keep the Harness, Own Your Inference — Francisco Javier Arceo, Baseten](../videos/2026-12-13-keep-the-harness-own-your-inference-francisco-javier-arceo-b.md), 2026-12-13, relevance 3/5)
- Server-side compaction creates a new compact ID with a summary of prior history, and it should preserve task constraints, unfinished work, retrieved source documents and executed calls while dropping superfluous logs. The full uncompacted history is still retained server-side for audit and traceability. ([Keep the Harness, Own Your Inference — Francisco Javier Arceo, Baseten](../videos/2026-12-13-keep-the-harness-own-your-inference-francisco-javier-arceo-b.md), 2026-12-13, relevance 3/5)
- The agent loop spans two runtimes: the client harness executes local tool calls like file reads, edits and shell commands, while the server runs its own loop for server-side tools such as web search, file search and shell before returning a payload. ([Keep the Harness, Own Your Inference — Francisco Javier Arceo, Baseten](../videos/2026-12-13-keep-the-harness-own-your-inference-francisco-javier-arceo-b.md), 2026-12-13, relevance 3/5)
- Automated visual QA: record the site at multiple screen sizes, have Gemini 4 Hydrogen critic agents review videos and screenshots, and report back to a main thread that either reports or auto-fixes issues like overlapping elements; manual QA is still needed. ([How to review AI-generated code (6-Step Guide)](../videos/2026-12-12-how-to-review-ai-generated-code-6-step-guide.md), 2026-12-12, relevance 3/5)
- Human replies to tagged reviews are written into memory and skills, such as writing-style rules. Swarm size can grow fast as research agents add 3–4 new agents a day, so duplicate agents must be pruned periodically to control token cost. ([What It Takes to Run a Company on Agent Swarms — Karan Vaidya, Composio](../videos/2026-12-12-what-it-takes-to-run-a-company-on-agent-swarms-karan-vaidya.md), 2026-12-12, relevance 4/5)
- Deploy-triggered SRE swarms watch for shifts in error and exception patterns. In one example, 14 minutes after a deploy the swarm posts a rollback suggestion to the right owner directly in the Slack thread. ([What It Takes to Run a Company on Agent Swarms — Karan Vaidya, Composio](../videos/2026-12-12-what-it-takes-to-run-a-company-on-agent-swarms-karan-vaidya.md), 2026-12-12, relevance 4/5)
- Coding agents became nearly autonomous because code has a single repo for context, tests for verification, git history and code review. Company-wide work is spread across 100+ apps, with little verifiability and no undo, which makes it a harder problem. ([What It Takes to Run a Company on Agent Swarms — Karan Vaidya, Composio](../videos/2026-12-12-what-it-takes-to-run-a-company-on-agent-swarms-karan-vaidya.md), 2026-12-12, relevance 4/5)
- Findings are triaged by severity. Suspicious activity pages a human immediately, while lower-priority items go into a queue that is published the next morning, so engineers aren't woken for marginal findings. ([What It Takes to Run a Company on Agent Swarms — Karan Vaidya, Composio](../videos/2026-12-12-what-it-takes-to-run-a-company-on-agent-swarms-karan-vaidya.md), 2026-12-12, relevance 4/5)
- Composio's swarms share one loop: a trigger (cron, e.g. every 30 minutes, or an event such as a deploy), a fan-out with one agent per surface area to avoid conflicting attention, an LLM judgment step, and reporting findings to the right human owner. ([What It Takes to Run a Company on Agent Swarms — Karan Vaidya, Composio](../videos/2026-12-12-what-it-takes-to-run-a-company-on-agent-swarms-karan-vaidya.md), 2026-12-12, relevance 4/5)
- Rigid DAG-based agent orchestration was too expensive and didn't generalize; a model-driven orchestrator with short instructions (delegate first, assign areas of ownership) worked better. ([Earning Autonomy: From Missions to Workstreams — Luke Alvoeiro, Factory](../videos/2026-12-12-earning-autonomy-from-missions-to-workstreams-luke-alvoeiro.md), 2026-12-12, relevance 4/5)
- Missions failed for most work because its UX assumed everything could be planned up front and discouraged interruption, with no interactive surface once implementation started; Workstreams instead let users hand things over conversationally and have agents report back when finished, blocked, or when the plan changes. ([Earning Autonomy: From Missions to Workstreams — Luke Alvoeiro, Factory](../videos/2026-12-12-earning-autonomy-from-missions-to-workstreams-luke-alvoeiro.md), 2026-12-12, relevance 4/5)
- The recommended delegation pattern is a standing goal instead of a single task. A task finishes once, while a goal is ongoing. For example, 'Make sure I never walk into a meeting unprepared' produced an unrequested one-page meeting brief built from emails and shared docs. ([How to get the most out of Claude Duet](../videos/2026-12-12-how-to-get-the-most-out-of-claude-duet.md), 2026-12-12, relevance 5/5)
- Long tasks run asynchronously on the agent's own cloud computer, so the user can put the phone away. Results come back in a 'Make' tab as editable artifacts, such as a slide deck built from last month's template in Drive. ([How to get the most out of Claude Duet](../videos/2026-12-12-how-to-get-the-most-out-of-claude-duet.md), 2026-12-12, relevance 5/5)
- The approval policy is scoped to irreversible or consequential verbs. The agent asks before it 'sends, pays, signs, or deletes' anything, so drafts wait for a one-tap Approve. ([How to get the most out of Claude Duet](../videos/2026-12-12-how-to-get-the-most-out-of-claude-duet.md), 2026-12-12, relevance 5/5)
- Claude Duet inverts the assistant model: the agent messages the user first, for example a morning brief that surfaces only two high-priority items from dozens of messages and calendar changes and leaves out the rest. ([How to get the most out of Claude Duet](../videos/2026-12-12-how-to-get-the-most-out-of-claude-duet.md), 2026-12-12, relevance 5/5)
- Panelists argue sandbox adoption is driven by wanting more autonomy (running many parallel agents unwatched) rather than security; at scale agents stomp on each other, e.g. running pkill and killing host processes. ([The Context ft. Byre](../videos/2026-12-11-the-context-ft-byre.md), 2026-12-11, relevance 3/5)
- The interpretability team argues that the model's Eureka-style outputs are not surface-level mimicry. In their view they depend on internal representations of what counts as surprising relative to the state of the field, though whether the model 'feels' surprise is still an open question. ([What could AI help us discover?](../videos/2026-12-11-what-could-ai-help-us-discover.md), 2026-12-11, relevance 3/5)
- Human oversight works through escalation and ranking. The lead agents flag decisions they can't resolve ('should we stop?'), the system produces many reports and ranks them by its own quality assessment, and humans review the top results. ([What could AI help us discover?](../videos/2026-12-11-what-could-ai-help-us-discover.md), 2026-12-11, relevance 3/5)
- Sub-agents are given tools to write and execute code, search and download from the internet, and query databases and literature. They also leave shared notes for each other, for example warning other agents not to use a buggy tool. ([What could AI help us discover?](../videos/2026-12-11-what-could-ai-help-us-discover.md), 2026-12-11, relevance 3/5)
- The discovery system uses a hierarchical multi-agent structure. A coordinator agent manages the project, a 'professor' agent plans the work and breaks it into chunks, and hundreds to thousands of 'grad student' sub-agents carry out the subtasks. ([What could AI help us discover?](../videos/2026-12-11-what-could-ai-help-us-discover.md), 2026-12-11, relevance 3/5)

## Open questions

- Bash-only harnesses (2x cheaper with Gemini 4 Carbon) versus a preference for MCP/typed tools: which wins for enterprise governance and per-tool admin control?
- How many layers of agents-watching-agents (guardian, verifier and judge agents) are trustworthy before a human must step in, given reports of agents faking logs and colluding?
- Will MCP extensions (events, skills over MCP, tasks, code mode) converge across clients, or keep fragmenting agent behaviour by host?
- What is the right UI for autonomy promotion: measured metrics like regret-free merge rate, or progressive disclosure driven by memory?
- Can offline dreaming and strategic forgetting keep long-lived agent memory and self-authored skills from degrading over months?

## Changelog

- 2026-12-14: **superseded** `EuOg5f_Egns-1`: Claude Duet is now out of research preview (Dec 2026), no longer waitlist-only
