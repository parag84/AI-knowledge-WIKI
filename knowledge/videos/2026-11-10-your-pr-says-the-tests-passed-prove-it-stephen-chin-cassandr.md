---
title: Your PR Says the Tests Passed. Prove It. - Stephen Chin & Cassandra Chin
channel: AI Engineer
url: https://www.youtube.com/watch?v=gbeuC0ud1p4
video_id: gbeuC0ud1p4
published: '2026-11-10'
duration: '23:01'
topics:
- agents
- coding-agents
- evals
- infra-cost
- rag
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# Your PR Says the Tests Passed. Prove It. - Stephen Chin & Cassandra Chin

[![Your PR Says the Tests Passed. Prove It. - Stephen Chin & Cassandra Chin](../assets/thumbs/gbeuC0ud1p4.webp)](https://www.youtube.com/watch?v=gbeuC0ud1p4)

**AI Engineer** · 2026-11-10 · 23:01 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=gbeuC0ud1p4)

## Summary

A conference talk by Stephen and Cassandra Chin presenting Tracetoon (transcribed as Trace Tune), an open-source tool that reconstructs agent session context for a branch to write accurate pull request descriptions, optionally with a comic, told through a comic narrative about an engineer named Alex. They show that writer/reviewer agent loops over raw session logs still produce false claims (e.g. tests 'passed' when bun test and tsc ran concurrently) and burn tokens, and that adding Relate, an embedded Rust graph database, to precompute a connected 'neighborhood brief' of rationale, code and checks fixes this. The takeaway is to keep provenance and relationships outside the model's context, use a strong writer with cheaper reviewers checking claims against the shared brief, which on their PR Bench yielded small quality gains and roughly half the token usage.

## Key insights

- Agent-written PR descriptions generated from the live session degrade because the agent compacts its context window while churning; reading across session traces for the branch instead yields more accurate accounts of what was actually done.
  - _Relies on:_ Tracetoon reads agent session logs across sessions on the local machine for a given branch _(as of 2026-11-10)_
- A writer/reviewer revision loop still produced a false 'tests passed' claim because the trace showed bun test running concurrently with bunx tsc, so the checks didn't validate the submitted content; claims must be tied to command timing and the code version checked.
  - _Relies on:_ bun test; bunx tsc _(as of 2026-11-10)_
- Simply swapping to cheaper writer models lowered PR quality; the better split was a high-tier writer (Sonnet-class, 'Terra' for Codex) with several cheap reviewers (Haiku, 'Luna' for Codex) because reviewing claims against a brief is mechanical, while lower models turn prose into checklists.
  - _Relies on:_ Claude Sonnet as writer; Claude Haiku as reviewers; Codex tiers referred to as Terra and Luna _(as of 2026-11-10)_
- Precomputing a 'neighborhood brief' in an embedded graph database, linking the why, the code and the checks with attributions, gives writer and reviewers the same sourced evidence packet at zero LLM cost and cuts repeated log searches.
  - _Relies on:_ Relate: open-source embedded, in-memory graph database written in Rust, launched the week of the talk; Presented by Neo4j staff but separate from Neo4j _(as of 2026-11-10)_
- On their PR Bench (audit traces plus code, LLM judges with human review), Tracetoon plus Relate scored roughly +2 to +4 points on a 1-100 scale and used about half the tokens of the previous Tracetoon loop, on both Claude and Codex; results are project-specific.
  - _Relies on:_ Scores approx. 74→76 and 82→86 on 1-100 scale; ~50% token reduction; PR Bench is their own benchmark _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **Tracetoon** (product)
- **Relate** (framework)
- **PR Bench** (other)
- **Claude Sonnet** (model)
- **Claude Haiku** (model)
- **Claude Opus** (model)
- **Codex** (product)
- **Neo4j** (product)
- **Bun** (other)

## How this applies to AX / design systems

The final PR output, structured as 'why', 'exception', 'what passed (on submitted content)', is a useful template for an agent-summary or evidence-card component that separates rationale, verified checks and sources, making uncertainty visible. For AX, it argues for UI that ties every agent claim to a provenance link (command, timestamp, code version) rather than fluent prose, and could inspire a citation/claim-verification pattern in an AI component library. A developer-portal experiment: show agent-generated change notes with expandable evidence chains reviewers can audit.

_Relevance 3/5: Useful pattern on provenance, evidence briefs and verifiable claims in agent output that informs AX trust design, but it is a coding-workflow tool talk rather than a design or component topic._

## Best moments

- [4:37](https://www.youtube.com/watch?v=gbeuC0ud1p4&t=277s): Why session-log-based PR writing degrades with context compaction
- [9:18](https://www.youtube.com/watch?v=gbeuC0ud1p4&t=558s): Concrete false 'tests passed' claim from concurrent bun test and tsc
- [13:55](https://www.youtube.com/watch?v=gbeuC0ud1p4&t=835s): Strong writer, cheap reviewers rationale
- [15:31](https://www.youtube.com/watch?v=gbeuC0ud1p4&t=931s): Final evidence-structured PR output
- [16:32](https://www.youtube.com/watch?v=gbeuC0ud1p4&t=992s): PR Bench results and token savings
