---
title: Closing the Agentic Loop — Kent C. Dodds
channel: AI Engineer
url: https://www.youtube.com/watch?v=Zo4hSRXD1Ww
video_id: Zo4hSRXD1Ww
published: '2026-12-02'
duration: '1:02:59'
topics:
- coding-agents
- agents
- ux-for-ai
- ai-security
- agent-memory
- rag
- infra-cost
relevance: 4
status: active
superseded_by: []
---

# Closing the Agentic Loop — Kent C. Dodds

[![Closing the Agentic Loop — Kent C. Dodds](../assets/thumbs/Zo4hSRXD1Ww.webp)](https://www.youtube.com/watch?v=Zo4hSRXD1Ww)

**AI Engineer** · 2026-12-02 · 1:02:59 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=Zo4hSRXD1Ww)

## Summary

Kent C. Dodds' AI Engineer workshop-talk on how he runs a solo 1.5-million-line product (Kody) as an autonomous 'software factory' using coding agents. He frames trust-building around three pillars — getting agents to produce good PRs (primitives catalog, ADRs, a 21-line AGENTS.md, a structured PR template), review and verification (a deterministic Ship PR loop with risk-based merges), and limiting blast radius (feature flags, tested backups, error and feedback wiring). The takeaway is that humans should move up the abstraction ladder to intent, product decisions and system design, while agents handle implementation, verification and even self-reported friction fixes.

## Key insights

- Maintain a machine-readable primitives catalog (YAML grouped by surfaces, auth, assistant, runtime, storage, component library) that links each primitive to its code, docs and ADRs, so planning agents can find what exists, what to extend, combine or delete without crawling a huge codebase.
  - _Relies on:_ Primitives file is YAML to allow deterministic checks; Codebase is ~1.5 million lines; ~3 million shipped with about as many removed _(as of 2026-12-02)_
- Keep AGENTS.md tiny and enforce it with a static test that fails the build if it exceeds 21 lines; it should only state the project purpose, local verification and a docs map, relying on progressive disclosure for the rest.
  - _Relies on:_ Build fails if AGENTS.md > 21 lines _(as of 2026-12-02)_
- A PR template for agents should include intent, a two-way vs one-way door classification, explicit cleanup (none / deferred via GitHub issue with deletion conditions / done), why, summary, manual verification and a system-changes section listing primitives touched plus a diagram; filling it in prompts agents to self-correct and simplify.
  - _Relies on:_ Deferred cleanup is tracked as GitHub issues reviewed by a weekly agent; System diagrams generated via a 'visual recap' skill _(as of 2026-12-02)_
- Replace long procedural skills with a deterministic 'Ship PR' script the agent calls on each tick to get the single next step (mark ready, wait for CI, address AI review, merge, verify health endpoint), mixing in a cheap model only for classification such as whether a comment is a real review.
  - _Relies on:_ Ship PR runs per-tick and returns the next action; Post-merge check hits the production health endpoint _(as of 2026-12-02)_
- Use risk-based merge policy: low and medium risk auto-merge once CI is green, while high risk (auth, secrets, billing, data migrations, destructive changes, one-way doors) waits for explicit human approval.
- Have agents file 'friction logs' after shipping (what slowed them, unnecessary context, unrelated bugs noticed); a nightly agent clusters these and dispatches fixes, which is where most of his PRs come from and keeps docs like the primitives map from going stale.
  - _Relies on:_ Idea credited to an open source project he recalls as 'Frog' _(as of 2026-12-02)_
- Limit blast radius with feature flags and tested, separately stored backups: he cites Pocket OS, where a Cursor agent on Opus 4.8 grabbed a production token from another file and dropped the production volume that also held backups.
  - _Relies on:_ Incident: Pocket OS, April, Cursor with Opus 4.8; Backups were on the same volume and recovery was never tested _(as of 2026-12-02)_

## Tools, models & APIs mentioned

- **Kody** (product)
- **kcd-skills autopilot CLI** (other)
- **AGENTS.md** (other)
- **Cursor** (product)
- **Devin** (product)
- **GitHub** (product)
- **Cloudflare Workers** (product)
- **Sentry** (product)
- **Opus** 4.8 (model)
- **Chopin** (product)
- **Grokbot** (product)
- **Discord** (product)
- **MCP server** (protocol)

## How this applies to AX / design systems

The PR template is effectively a delegation contract UI: an AX approval card could surface intent, door type (reversible vs not), risk tier and primitives touched, with auto-approve for two-way/low-risk and a hard stop for one-way/high-risk. The primitives YAML is a strong pattern for a design system: a machine-readable component/token catalog linked to docs and decision records that agents can query, plus a developer-portal page explaining it. Try a size-capped AGENTS.md for the Lit component library and a friction-log issue template so agents report doc and API gaps in the developer portal.

_Relevance 4/5: Not about UI directly, but it is a concrete model of delegation, supervision and trust between a human and agents (intent declaration, one-way/two-way doors, risk-tiered approvals, summary reports) that maps directly onto AX patterns and design-system governance._

## Best moments

- [8:29](https://www.youtube.com/watch?v=Zo4hSRXD1Ww&t=509s): Three pillars of earning agent trust: good PRs, verification, limiting blast radius
- [26:20](https://www.youtube.com/watch?v=Zo4hSRXD1Ww&t=1580s): Primitives YAML catalog walkthrough and why a map beats crawling
- [40:18](https://www.youtube.com/watch?v=Zo4hSRXD1Ww&t=2418s): PR template: intent and two-way vs one-way doors driving auto-merge
- [50:31](https://www.youtube.com/watch?v=Zo4hSRXD1Ww&t=3031s): Deterministic Ship PR loop and risk-based merge policy
- [54:30](https://www.youtube.com/watch?v=Zo4hSRXD1Ww&t=3270s): Friction logs: making agents complain to improve the workflow
