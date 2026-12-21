---
title: 'Warning: This Pull Request Contains Graphic Content — Stephen Chin & Cassandra
  Chin'
channel: AI Engineer
url: https://www.youtube.com/watch?v=8DEN90VhnRo
video_id: 8DEN90VhnRo
published: '2026-12-15'
duration: '25:32'
topics:
- coding-agents
- agent-memory
- evals
- infra-cost
- agents
- rag
- ux-for-ai
relevance: 3
status: active
superseded_by: []
---

# Warning: This Pull Request Contains Graphic Content — Stephen Chin & Cassandra Chin

[![Warning: This Pull Request Contains Graphic Content — Stephen Chin & Cassandra Chin](../assets/thumbs/8DEN90VhnRo.webp)](https://www.youtube.com/watch?v=8DEN90VhnRo)

**AI Engineer** · 2026-12-15 · 25:32 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=8DEN90VhnRo)

## Summary

Stephen Chin (Neo4j) and Cassandra Chin present Tracetoon, an open-source tool that reconstructs coding-agent session traces to write accurate pull request descriptions (plus optional comics), and Relate, a new embedded Rust graph database for agents. They argue AI-written PRs hallucinate test claims and ordering because the coding agent's compressed context forgets what happened, so Tracetoon re-imports raw Claude/Codex logs, builds a deterministic evidence graph and feeds a compact brief to a writer plus parallel reviewers. The takeaway: structured, graph-built evidence briefs let a Sonnet-class writer plus cheap Haiku-class parallel reviewers produce higher-quality PRs at roughly 31–41% lower cost.

## Key insights

- PRs written by the same coding agent that did the work hallucinate because context compaction during the session loses details. Tracetoon instead re-imports the agent's raw Claude/Codex logs scoped to the branch and distills them into fresh context for drafting.
  - _Relies on:_ Tracetoon scopes traces to the branch; sources: Claude and Codex agent logs _(as of 2026-12-15)_
- Common PR failures are wrong command attribution and stale test claims. In one example, cwd handling after a cd was misattributed. In others, a PR claims checks passed even though the checks ran before the latest edit, or ran in parallel (bun test alongside bun x tsc), so the true order is unclear.
  - _Relies on:_ Tracetoon PR #8 used as example; bun test and bun x tsc run in parallel _(as of 2026-12-15)_
- A research → draft → review → revise loop is required. Even Opus produces factual errors and overstatements in PRs without a reviewer step, despite having the right context.
  - _Relies on:_ Opus cited as still making PR errors without review _(as of 2026-12-15)_
- Models below Sonnet class write poor prose (bolded procedural lists). The optimal mix was a Sonnet-class writer plus two Haiku-class reviewers in parallel, each focused on a separate concern: accuracy and completeness.
  - _Relies on:_ Haiku and 'Luna' judged too weak for writing; Sonnet-class writer + 2 parallel Haiku-class reviewers _(as of 2026-12-15)_
- Relate, a new open-source embedded graph database written in Rust, runs in-process or in the browser via Wasm. Tracetoon uses it to deterministically build an evidence brief from graph neighborhoods (code, rationale, checks) and community grouping (Louvain), with no LLM calls in that front end.
  - _Relies on:_ Relate: open source, Rust, embedded, Wasm/browser capable; relatedb.ai; algorithms: neighborhood, Louvain community grouping _(as of 2026-12-15)_
- On a 20-PR benchmark judged by LLM judges, the graph version scored about 2 points higher (out of 100) with Claude and 4.4 points higher with Codex. Cost dropped about 31–38% on Claude and 41% on Codex.
  - _Relies on:_ 20 PRs benchmark; +2 quality Claude, +4.4 Codex on 1–100 scale; cost −31%/38% Claude, −41% Codex _(as of 2026-12-15)_
- Tracetoon reads the target project's contribution rules and suppresses comic images when the project disallows media in PRs. Comics can also be turned off.

## Tools, models & APIs mentioned

- **Tracetoon** (product)
- **Relate** (framework)
- **Show Tail** (product)
- **Claude Opus** (model)
- **Claude Sonnet** (model)
- **Claude Haiku** (model)
- **Codex** (product)
- **Claude Code** (product)
- **Hermes agent** (product)
- **Bun** (other)
- **WebAssembly** (other)

## How this applies to AX / design systems

The "what changed / why / what was checked / on which version" evidence pack is a strong pattern for an agent-run summary or receipt component in an AI component library. Give each claim a provenance link and a freshness marker showing whether a check ran before or after the last edit. Parag could prototype a Lit web component for an evidence card or PR brief that renders claims with linked trace evidence and stale-check warnings. Relate running in the browser via Wasm is also worth noting for client-side provenance graphs in developer portals.

_Relevance 3/5: Mostly a dev-workflow and cost story, but its evidence-brief and provenance patterns (what was changed, what was checked, in what order) map directly onto trust and verification UI for agent output._

## Best moments

- [2:14](https://www.youtube.com/watch?v=8DEN90VhnRo&t=134s): Origin in Show Tail; why context compaction makes AI PR summaries hallucinate
- [7:56](https://www.youtube.com/watch?v=8DEN90VhnRo&t=476s): Stale test claims: checks run before the latest change
- [14:28](https://www.youtube.com/watch?v=8DEN90VhnRo&t=868s): Evidence brief anatomy: run, edits, request, rationale, fresh receipt
- [15:40](https://www.youtube.com/watch?v=8DEN90VhnRo&t=940s): Writer/reviewer model mix with parallel focused reviewers
- [19:22](https://www.youtube.com/watch?v=8DEN90VhnRo&t=1162s): Benchmark quality and cost results
