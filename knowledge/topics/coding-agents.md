# Coding agents

> AI coding assistants and agents (Claude Code, Codex, Gemini CLI, etc.), dev workflows.

_264 active · 0 stale · synthesis updated 2026-12-07_

## Current best understanding

**Review and supervision UX is now the bottleneck, and it is the design problem that matters most for Parag (Dec 2026).** Agent PR volume keeps multiplying. Examples include 4x at a 9-person team, 30k+ changes/day at Anthropic and ~11k PRs/month at Grok Bot. Median AI PRs now exceed 600 lines, past the ~400-line point where review quality collapses.

Teams converge on a common set of patterns:
- **Risk-tiered lanes:** low-risk changes auto-approve, medium-risk changes get human review, and high-risk changes also need spec and plan review, with unknown treated as high.
- **Explainable risk:** risk is split into blast radius, behavioural complexity and potential damage. It is scored in a separate session from the one that wrote the code, and presented like a senior reviewer with a one-line rationale per dimension and a ready "lower my risk" prompt.
- **Evidence-first review:** video walkthroughs, semantic diffs grouped by logic, HTML summaries at ~70% of a run, and bulk async review inboxes that live where people already work (Slack). Human comments increasingly concern *decisions* rather than bugs.

**Encode corrections deterministically, not in prose.** Turn repeated review comments into lint/Oxlint rules, AST checks or invariant packs (promoted via shadow mode). Ban nuance-heavy APIs such as useEffect, and keep AGENTS.md/CLAUDE.md tiny (one team fails the build above 21 lines). Back this with hooks (Claude Code: 33 events; PreToolUse, and exit code 2 sends Claude back to fix) and sandboxes. Cloud sandboxes beat git worktrees beyond ~30–50 parallel agents.

For design-system work, the Codex in-app browser annotations API and plugin extensions (sidebar, composer injection of component context) let components be selected and edited directly. Agent Plugins (launched Aug 2026 with Codex, VS Code, Cursor and Kiro) is a cross-client package format for skills plus MCP. Skills use progressive disclosure.

**Model defaults as of late Nov/Dec 2026:**
- Claude Code: Opus 5.5 on medium effort; Fable 5.2 (2x Opus price) as judge/orchestrator.
- OpenAI: GPT-6.2 Astra at the frontier, Sol as the daily driver, Ultrafast for UI iteration.
- Google: Gemini 4 Hydrogen as the fast tier in Antigravity.

Current advice is to let models self-compact, but long runs may still need periodic context wipes.

## Latest active insights

- Agent-optimized kernels often don't speed up the model end to end. Durable gains come from workload profiling, correctness and end-to-end checks, kernel fusion, programmatic dependent launch (PDL) and host-loop minimization via graphs. ([Inference Engineering for Coding Agents — Philip Kiely, Baseten](../videos/2026-12-06-inference-engineering-for-coding-agents-philip-kiely-baseten.md), 2026-12-06, relevance 2/5)
- Let the model do its own context compaction rather than using deterministic or harness-driven summarization. Frontier models are trained on compaction in their RL environments. ([Inference Engineering for Coding Agents — Philip Kiely, Baseten](../videos/2026-12-06-inference-engineering-for-coding-agents-philip-kiely-baseten.md), 2026-12-06, relevance 2/5)
- Baseten's coding-agent router routes on the ratio of a predicted success advantage to a predicted per-task cost advantage, not on either alone. Cost is measured per task rather than per million tokens, because a model using 10x tokens at 10x cheaper prices costs the same per task. ([Inference Engineering for Coding Agents — Philip Kiely, Baseten](../videos/2026-12-06-inference-engineering-for-coding-agents-philip-kiely-baseten.md), 2026-12-06, relevance 2/5)
- The full F1 demo pipeline (two Fivetran connectors written by Codex via the connector SDK skill, BigQuery, dbt, Gemini agent) took about 5 hours to build, and in use the agent does reconnaissance queries and asks clarifying questions before writing large multi-join SQL. ([The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran](../videos/2026-12-05-the-new-job-of-the-data-team-is-providing-context-to-ai-geor.md), 2026-12-05, relevance 3/5)
- Antigravity's product feedback loop relies on shipping internally to over 100,000 Google employees, close to frontier model research. ([Judgement Is the Last Job — Ishaan Dey, Google DeepMind](../videos/2026-12-05-judgement-is-the-last-job-ishaan-dey-google-deepmind.md), 2026-12-05, relevance 4/5)
- Merge risk is not the only gate: auto-approval eligibility also depends on whether other findings (including security) were addressed, even when risk levels match. ([Should This Merge? — Itamar Friedman, Qodo](../videos/2026-12-04-should-this-merge-itamar-friedman-qodo.md), 2026-12-04, relevance 4/5)
- Use three lanes: low risk auto-approves (even 30% of PRs yields big throughput), medium requires human review of PR or work package, and high additionally requires review of specs and plans; treat 'unknown' as high risk. ([Should This Merge? — Itamar Friedman, Qodo](../videos/2026-12-04-should-this-merge-itamar-friedman-qodo.md), 2026-12-04, relevance 4/5)
- Run risk estimation as an independent, composable step separate from findings review so a change can be mitigated and re-scored repeatedly; scoring in the same agent session that wrote the code introduces compliance bias. ([Should This Merge? — Itamar Friedman, Qodo](../videos/2026-12-04-should-this-merge-itamar-friedman-qodo.md), 2026-12-04, relevance 4/5)
- Risk output should read like a senior reviewer: an overall level, one sentence per dimension, a next step, links to a full report, plus a ready prompt an agent can use to lower risk (e.g. medium to low). ([Should This Merge? — Itamar Friedman, Qodo](../videos/2026-12-04-should-this-merge-itamar-friedman-qodo.md), 2026-12-04, relevance 4/5)
- Size is not complexity: small algorithm, concurrency or ordering changes can be highly complex and harder for both humans and AI to review, so they warrant different handling. ([Should This Merge? — Itamar Friedman, Qodo](../videos/2026-12-04-should-this-merge-itamar-friedman-qodo.md), 2026-12-04, relevance 4/5)
- Merge risk should be decomposed into three orthogonal signals—blast radius (reach), behavioral complexity, and potential damage (business criticality)—rather than a single score, because separate signals are actionable and explainable. ([Should This Merge? — Itamar Friedman, Qodo](../videos/2026-12-04-should-this-merge-itamar-friedman-qodo.md), 2026-12-04, relevance 4/5)
- Keep core, muscle-memory actions stable and use generative UI for long-tail tailored workflows; A2UI fits high-trust cases, while from-scratch generated widgets (e.g., Antigravity's codebase dependency visualization) fit high-tolerance cases. ([Generative UI with A2UI](../videos/2026-12-04-generative-ui-with-a2ui.md), 2026-12-04, relevance 5/5)
- MCPJam's OAuth debugger presents the MCP OAuth flow as an explicit step-by-step state machine across protocol versions and client registration methods. Each failed step (for example, the protected resource metadata request) comes with a fix prompt you can paste into a coding agent. ([The Context ft. MCPJam](../videos/2026-12-04-the-context-ft-mcpjam.md), 2026-12-04, relevance 4/5)
- Cloud sandboxes scale better than git worktrees beyond roughly 30 to 50 parallel agents. Worktrees hit port conflicts, memory exhaustion and noisy performance measurements, while each sandbox agent gets a pre-baked template image with the repo checked out. ([Stop Prompting, Start Delegating — Ross Cefalu & Dex Horthy, Factory](../videos/2026-12-04-stop-prompting-start-delegating-ross-cefalu-dex-horthy-facto.md), 2026-12-04, relevance 4/5)
- Repeated human review comments should be turned into skills or Oxlint rules via a periodic automation, creating a self-improving loop. Factory bans useEffect through a lint rule because agents can easily write around it. ([Stop Prompting, Start Delegating — Ross Cefalu & Dex Horthy, Factory](../videos/2026-12-04-stop-prompting-start-delegating-ross-cefalu-dex-horthy-facto.md), 2026-12-04, relevance 4/5)
- The first Workstreams version had no built-in PR review and produced many unmerged draft PRs. The review UI now layers a product-change walkthrough, a code-architecture view, a semantic diff grouped logically rather than alphanumerically, and for UI changes a validation video of the running app. ([Stop Prompting, Start Delegating — Ross Cefalu & Dex Horthy, Factory](../videos/2026-12-04-stop-prompting-start-delegating-ross-cefalu-dex-horthy-facto.md), 2026-12-04, relevance 4/5)
- Suggested starting point: mine your last 1,000 review comments, take the top 20 and have an agent write them as CI checks that run on every change. ([Fighting Slop — Ankit Jain, Aviator](../videos/2026-12-04-fighting-slop-ankit-jain-aviator.md), 2026-12-04, relevance 4/5)
- Results after a year: PR volume went 4x, median time to merge fell from 2.1 days to 3.4 hours, there were fewer threads per PR and fewer reverts, and auditability improved through captured evidence. The first month of rollout is double work. ([Fighting Slop — Ankit Jain, Aviator](../videos/2026-12-04-fighting-slop-ankit-jain-aviator.md), 2026-12-04, relevance 4/5)
- Swap heavyweight specs for intent plus acceptance criteria, borrowed from BDD and captured from existing agent sessions. Then let an agent turn the acceptance criteria into a plan, spin up a server and collect evidence such as screenshots, request/response captures, network activity, test runs and traces. ([Fighting Slop — Ankit Jain, Aviator](../videos/2026-12-04-fighting-slop-ankit-jain-aviator.md), 2026-12-04, relevance 4/5)
- Mine historical review comments and distill them into English 'invariants' with five fields: rule, scope, verified-by, provenance and owner. One scan produced 64 rules from 200 candidates, and 19 of those were converted into deterministic checks such as an AST grep requiring timeouts on requests. The conversion path is shadow mode, where the model check and the script run side by side, followed by promotion. ([Fighting Slop — Ankit Jain, Aviator](../videos/2026-12-04-fighting-slop-ankit-jain-aviator.md), 2026-12-04, relevance 4/5)
- Run a coding agent and a separate review agent with opposing goals before a PR exists: the coding agent holds its ground and the reviewer hunts for defects. Write down every disagreement with its resolution status (accepted risk, fixed, follow-up) so the decisions don't get lost in sessions. ([Fighting Slop — Ankit Jain, Aviator](../videos/2026-12-04-fighting-slop-ankit-jain-aviator.md), 2026-12-04, relevance 4/5)
- Reviewing diffs no longer scales. Review quality drops sharply beyond 400 lines, according to a 2006 study, while the median AI-generated PR is now over 600 lines. A 2013 Microsoft study found 44% of people say they review to find bugs, but only 14% of comments were actually bugs. ([Fighting Slop — Ankit Jain, Aviator](../videos/2026-12-04-fighting-slop-ankit-jain-aviator.md), 2026-12-04, relevance 4/5)
- After adding an AI reviewer, the team found that most remaining human review comments were about decisions, not bugs. In one sample, 8 of 14 threads were bug threads but only 1 was a real bug, 3 were repeated rules and 2 were genuine decisions. ([Fighting Slop — Ankit Jain, Aviator](../videos/2026-12-04-fighting-slop-ankit-jain-aviator.md), 2026-12-04, relevance 4/5)
- Named production users are Yelp for reservations and food orders, Speak for live language lessons, Fin for customer support, and Cognition, which is adding voice to Devin. ([Meet GPT-Live](../videos/2026-12-04-meet-gpt-live.md), 2026-12-04, relevance 4/5)
- Agent Plugins defines a common package structure so one plugin bundling skills and MCP servers can be published to multiple agent clients. It launched with four initial implementers who committed before release. ([Lessons from Creating Agent Plugins - Jonathan Hefner, Vercel](../videos/2026-12-03-lessons-from-creating-agent-plugins-jonathan-hefner-vercel.md), 2026-12-03, relevance 3/5)

## Open questions

- Should risk be one combined score (Datadog-style blended scorers) or three orthogonal, explainable signals, and how should either be visualised for approvers?
- Model-driven compaction versus periodic context wipes (Memento, Fork and Flush): which actually prevents long-run 'idea basins'?
- Will Agent Plugins and an open hook standard converge, or will Claude Code, Codex and Antigravity extension models stay fragmented?
- With median agent turns of ~63 s and P90 runs of 14+ min, what interaction patterns preserve flow (status reporting, async inboxes, voice) without encouraging compulsive check-ins?
- As humans stop reading code, how do teams guard against skill erosion and hidden design decisions, e.g. via human-owned spec layers or intent and acceptance criteria?

## Changelog

_No changes yet._
