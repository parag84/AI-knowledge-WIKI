# Agents

> Agent architectures, planning, memory, multi-agent orchestration, agent frameworks.

_284 active · 0 stale · synthesis updated 2026-11-30_

## Current best understanding

**For AX design (as of late Nov 2026):** the field has converged on *capability restriction plus deterministic enforcement* rather than trusting model behaviour.

- Prompt rules are intent, not enforcement. Approval gates, OS sandboxes (Microsoft MXC) and workflow pause nodes (Google ADK) are what actually stop actions.
- Autonomy is earned on a ladder: observe → propose → act with approval → autonomous. Promotion is based on measured precision (~80–90% for customer-facing actions) or a regret-free merge rate (Factory, Meta L1–L3).
- The human surface is shifting from making decisions to *verifying* them:
  - daily digests with one-tap approvals;
  - proposal cards (Scribant, Claude Duet showing exactly what it will send or pay);
  - provenance on PRs (conversation, screenshots, verification video).
- Tool results and sub-agent handoffs need named states (partial, stale, unknown), because LLM judges trust fluent self-reports over raw tool failures (ZoomInfo).
- Many parallel agents multiply clarifying questions and cause decision fatigue, so present decisions as selectable options.

**Decision models are a new building block for intent-driven UI.** System 1 models (TypeSafe Jev, Cloudflare Clef/Cleric, Nov 2026) return per-option probabilities in one forward pass. Use cases so far:

- Type-ahead intent cards, as in Workday Sana: a central model picks the card and domain teams own the follow-up fields.
- Routing at ~8x lower latency (Glean).
- Receipt-based yes/no judging that beats LLM judges.

The rule of thumb: if the outputs can be listed in advance, use a decision model; otherwise use an LLM.

**Architecture:**

- Start with one agent and add subagents only when the work decomposes.
- Keep the root orchestrator thin and tool-less, and treat agent descriptions as routing contracts (ADK). Wait for all parallel branches before responding.
- Use a strong judging model to orchestrate and cheaper doing models underneath. Examples: Fable 5.2 orchestrating Opus 5.5 threads in Claude Code projects; GPT-5.6 Sol Medium escalating to Astra High.
- Memory needs offline consolidation and strategic forgetting (Managed Agents dreaming; Memento-style context wipes). Long-lived skills and notes rot and need periodic pruning.
- Harnesses should split brains from hands (sandboxes as cattle). Software factories pair forward pressure with back-pressure gates. Massive runs work with minimal primitives: 1,000 Claude agents formalized Fermat's Last Theorem in Lean using only Git and SQL.

## Latest active insights

- To scale human judging, sample annotations toward hard cases and safe-email audits, run each email 3–5 times and check agreement to handle non-determinism, and consider adversarial agents arguing safe vs malicious. Saving and reading agent traces was their single top recommendation. ([Is Your Agent Any Good? Lessons From a Wide and a... - Ethan Lo & Jason Jiang, Adaptive Security](../videos/2026-11-29-is-your-agent-any-good-lessons-from-a-wide-and-a-ethan-lo-ja.md), 2026-11-29, relevance 4/5)
- Agents degrade subtly rather than crash. For example, expired auth to the logging tool caused the agent to creatively answer from Slack and Notion instead, which made outputs worse without any visible failure, so you need monitoring, alerting and modular sub-agents. ([Is Your Agent Any Good? Lessons From a Wide and a... - Ethan Lo & Jason Jiang, Adaptive Security](../videos/2026-11-29-is-your-agent-any-good-lessons-from-a-wide-and-a-ethan-lo-ja.md), 2026-11-29, relevance 4/5)
- Several scorers (a general one, DDRS, language-specific ones and shadow scorers) are combined into one risk score that sets the review tier. Low-risk changes get cheap checks and auto-approval, medium-risk changes get several agents, and high-risk changes get deep review, competing agents and human approval. When multiple agents flag the same defect, that agreement is what justifies blocking the PR. ([Don't Merge That: An Agentic Approach to Catching Outages at 10,000... - Joris Bonnefoy, Datadog](../videos/2026-11-29-don-t-merge-that-an-agentic-approach-to-catching-outages-at.md), 2026-11-29, relevance 3/5)
- Each outage is turned into reliability 'invariants' (for example, 'a flag default must keep the service working with the surrounding code'). These are packaged as YAML 'packs' containing a scope, a set of invariants and review priorities. The same packs drive both agentic PR review and proactive remediation of existing code across the codebase. ([Don't Merge That: An Agentic Approach to Catching Outages at 10,000... - Joris Bonnefoy, Datadog](../videos/2026-11-29-don-t-merge-that-an-agentic-approach-to-catching-outages-at.md), 2026-11-29, relevance 3/5)
- Inject deterministic facts like the current date through a before-model callback, about 10 tokens appended to instructions, rather than a tool round trip. Without it the bot recommended a 2020 article as the top Angular pick in May 2026. ([Multi Agent System for 5,000+ Developers](../videos/2026-11-29-multi-agent-system-for-5-000-developers.md), 2026-11-29, relevance 3/5)
- In parallel ADK agents every branch emits its own final response. Breaking the event loop on the first is_final_response let a fast-failing dev.to branch (404) become the reply for about a year, until a user reported it on Discord. The fix is to wait for all branches before responding. ([Multi Agent System for 5,000+ Developers](../videos/2026-11-29-multi-agent-system-for-5-000-developers.md), 2026-11-29, relevance 3/5)
- The latency of a parallel fan-out is the slowest branch, not the sum, but the synthesizer step can dominate. Here a 5.2s fan-out plus an ~11s synthesis gave ~17s user wait, so caching (including semantic caching) is still needed. ([Multi Agent System for 5,000+ Developers](../videos/2026-11-29-multi-agent-system-for-5-000-developers.md), 2026-11-29, relevance 3/5)
- In Google ADK the agent description works as the routing contract. It tells the orchestrator what the agent does, what it accepts and what it outputs or errors with, so treat it like an API spec rather than a comment. ([Multi Agent System for 5,000+ Developers](../videos/2026-11-29-multi-agent-system-for-5-000-developers.md), 2026-11-29, relevance 3/5)
- Keep the root orchestrator thin with no tools of its own and only sub-agents. If the root LLM has tools, it sometimes answers directly instead of transferring to the right sub-agent. ([Multi Agent System for 5,000+ Developers](../videos/2026-11-29-multi-agent-system-for-5-000-developers.md), 2026-11-29, relevance 3/5)
- Running many agents at once multiplies clarifying questions (e.g., a skill that asks many questions to align with the user), which causes decision fatigue. Respondents running 4+ agents were also more likely to have trouble stopping. ([The True Cost of AI Coding — Scott Tolinski, Syntax](../videos/2026-11-29-the-true-cost-of-ai-coding-scott-tolinski-syntax.md), 2026-11-29, relevance 3/5)
- RDFS domain/range lets you infer types from relations (an 'orders' triple implies Customer and Product), and OWL adds transitive, inverse ('orders'/'orderedBy'), functional properties and owl:sameAs to merge entities; relations can themselves carry provenance metadata. ([Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley](../videos/2026-11-29-ontologies-as-guardrails-for-agents-frank-coyle-uc-berkeley.md), 2026-11-29, relevance 3/5)
- Jump-start ontologies by borrowing terms from existing vocabularies (schema.org for orders/customers, FOAF for social networks, SKOS for concept arrangement, PROV-O for provenance with entities, activities and agents); his OntoExplorer tool suggests relevant ontologies from a domain description. ([Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley](../videos/2026-11-29-ontologies-as-guardrails-for-agents-frank-coyle-uc-berkeley.md), 2026-11-29, relevance 3/5)
- Build semantics as a ladder: agree on a glossary/taxonomy with synonyms first (the 'is a hot dog a sandwich' problem), then an ontology of classes and properties, then a knowledge graph of facts, and only then guardrails enforcing constraints. ([Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley](../videos/2026-11-29-ontologies-as-guardrails-for-agents-frank-coyle-uc-berkeley.md), 2026-11-29, relevance 3/5)
- Treat the agent while-loop as a data flow diagram: branch on the stop reason, and when it is tool use, validate the input shape before calling the tool and validate the output semantics after, which gives two explicit guardrail insertion points. ([Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley](../videos/2026-11-29-ontologies-as-guardrails-for-agents-frank-coyle-uc-berkeley.md), 2026-11-29, relevance 3/5)
- Instead of writing a custom judge prompt per use case, ask the same small set of yes/no questions for every step, each answerable from the receipts. Pair this with one accept/redo/stop choice; the yes/no answers explain why, separate redo from stop, and become the agent's redo feedback. ([Your LLM Judge Is Hallucinating Too — Brian Kennedy, ZoomInfo](../videos/2026-11-28-your-llm-judge-is-hallucinating-too-brian-kennedy-zoominfo.md), 2026-11-28, relevance 4/5)
- LLM judges tend to trust the agent's fluent self-report over the raw tool results. ZoomInfo's judge approved a claimed email send even though the Salesforce tool returned an explicit failure telling the agent not to report success. ([Your LLM Judge Is Hallucinating Too — Brian Kennedy, ZoomInfo](../videos/2026-11-28-your-llm-judge-is-hallucinating-too-brian-kennedy-zoominfo.md), 2026-11-28, relevance 4/5)
- Unlike traditional classifiers, the zero-shot decision model needed no golden dataset or retraining. Adding context to the query shifts the probability, for example "is a fish a pet" (about 50/50) versus "a fish on my plate" (clearly not). It also resisted lexical traps: ML resumes containing "pipeline" scored very low for plumbing. ([Autocomplete for Actions: System One from the UI to the DB — Scott Roberts, Workday](../videos/2026-11-28-autocomplete-for-actions-system-one-from-the-ui-to-the-db-sc.md), 2026-11-28, relevance 5/5)
- Split intent UI into two steps. A central model picks the card (the "front door"), and the domain team that owns each card decides which follow-up questions progressively fill it in to complete the task. ([Autocomplete for Actions: System One from the UI to the DB — Scott Roberts, Workday](../videos/2026-11-28-autocomplete-for-actions-system-one-from-the-ui-to-the-db-sc.md), 2026-11-28, relevance 5/5)
- Move autocomplete from predicting the user's question to predicting their action. As the user types, a fast classifier picks an intent "card" (time off, payslip, book meeting, find person), and the UI renders it on a type-ahead cadence, so the user never has to wait for a full LLM turn. ([Autocomplete for Actions: System One from the UI to the DB — Scott Roberts, Workday](../videos/2026-11-28-autocomplete-for-actions-system-one-from-the-ui-to-the-db-sc.md), 2026-11-28, relevance 5/5)
- In the CI triage demo, a hybrid pipeline used Clef Flash to prune 40 tools down to 10 and Cleric to extract the PR number and the exact error from the logs, with one final LLM call. Compared with five LLM round-trips on GLM 5.3, it ran in 9.2s vs 17.2s and was 72% cheaper with about 94% fewer tokens, reaching the same answer. ([Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare](../videos/2026-11-27-why-cloudflare-became-a-neolab-michelle-chen-cloudflare.md), 2026-11-27, relevance 3/5)
- Cleric is an extraction model that turns unstructured input into typed JSON an agent can act on. It can extract, compute, estimate and forecast values from text or images such as emails, tweets, Slack messages, logs and support tickets. ([Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare](../videos/2026-11-27-why-cloudflare-became-a-neolab-michelle-chen-cloudflare.md), 2026-11-27, relevance 3/5)
- Clef lets agents make routine decisions programmatically without minutes of LLM reasoning or waiting on a human in the loop. That shifts which decisions need human approval in agents that run around the clock. ([Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare](../videos/2026-11-27-why-cloudflare-became-a-neolab-michelle-chen-cloudflare.md), 2026-11-27, relevance 3/5)
- System 1 models do a single forward pass to produce a decision or output instead of generating tokens autoregressively, so they are much faster and cheaper. They are meant to work alongside LLMs rather than replace them. ([Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare](../videos/2026-11-27-why-cloudflare-became-a-neolab-michelle-chen-cloudflare.md), 2026-11-27, relevance 3/5)
- Decision rule: if the output cannot be listed in advance, use a generative LLM. If it can, use a decision model. Fine-tune only when labels are stable and volume is high, because taxonomy changes otherwise force retraining, whereas Jev adapts through prompt changes. ([Stop Paying LLM Prices for Yes-or-No Answers — Chinmay Goyal, Glean](../videos/2026-11-27-stop-paying-llm-prices-for-yes-or-no-answers-chinmay-goyal-g.md), 2026-11-27, relevance 3/5)
- Because a decision model returns a probability for each option rather than just a label, Glean runs self-learning systems that tune thresholds for each customer deployment based on that customer's usage. ([Stop Paying LLM Prices for Yes-or-No Answers — Chinmay Goyal, Glean](../videos/2026-11-27-stop-paying-llm-prices-for-yes-or-no-answers-chinmay-goyal-g.md), 2026-11-27, relevance 3/5)

## Open questions

- How many layers of agents-watching-agents (guardian/supervisor agents) are acceptable before a human must step in?
- Will decision models (Jev, Clef) reliably replace LLM judges and routers, and how should their confidence be surfaced in approval UI?
- How many concurrent agents can one human supervise before decision fatigue and over-production outpace the ability to absorb the output?
- MCP vs CLI vs code mode: what is the right tool-exposure surface for large APIs given context cost and admin per-tool controls?
- How should agent memory forget (dreaming, pruning models, context wipes) without losing user rulings?

## Changelog

_No changes yet._
