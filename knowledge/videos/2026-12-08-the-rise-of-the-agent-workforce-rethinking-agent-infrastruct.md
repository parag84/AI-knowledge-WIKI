---
title: 'The Rise of the Agent Workforce: Rethinking Agent Infrastructure — Ankit Mathur,
  Databricks'
channel: AI Engineer
url: https://www.youtube.com/watch?v=1KedACPCONk
video_id: 1KedACPCONk
published: '2026-12-08'
duration: '17:05'
topics:
- agents
- agent-memory
- infra-cost
- ai-security
- coding-agents
- evals
relevance: 3
status: active
superseded_by: []
---

# The Rise of the Agent Workforce: Rethinking Agent Infrastructure — Ankit Mathur, Databricks

[![The Rise of the Agent Workforce: Rethinking Agent Infrastructure — Ankit Mathur, Databricks](../assets/thumbs/1KedACPCONk.webp)](https://www.youtube.com/watch?v=1KedACPCONk)

**AI Engineer** · 2026-12-08 · 17:05 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=1KedACPCONk)

## Summary

Ankit Mathur of Databricks presents the infrastructure Databricks is building for teams of agents that explore many solution paths in parallel. He argues that agents need faithful, isolated copies of the real world, and he walks through making every primitive branchable: conversation state, memory, file systems and sandboxes, all built on Neon's copy-on-write Postgres. His takeaway is that branchable infrastructure lowers the cost of agent mistakes, so agents can run hands-off instead of being slowed by humans acting as an approval layer.

## Key insights

- Databricks branches the entire data platform (tables, compute and governance) so agents can test about 10 hypotheses in parallel on broken data pipelines without risking production. The goal is to move from AI-assisted text suggestions to fully hands-off fixes.
  - _Relies on:_ Databricks hosts tens of thousands of data pipelines; Around 10 ideas investigated in parallel per incident _(as of 2026-12-08)_
- When agents merge many PRs a minute, a PR branch is already out of date when it is created. Mathur suggests moving verification to post-merge and simulating production reality instead of writing hundreds or thousands of unit tests.
- Shared team memory is consolidated offline by a separate 'dreaming' agent that flags conflicts and merges ad hoc notes, which prevents stale or conflicting memories from degrading the team's work.
  - _Relies on:_ Used in Databricks Slack agents and parallel investigation agents _(as of 2026-12-08)_
- Agents propose memories into a branch of the memory database rather than writing them to shared memory directly, and the branch is merged back only if the memory generalizes. Without this, memory quality dropped significantly as parallelism increased.
  - _Relies on:_ Memory store built on the Neon branchable Postgres database _(as of 2026-12-08)_
- Branched agents performed worse when they started without the parent's files (notes, plans, scripts). Databricks therefore built a branchable sandbox whose file system syncs a local cache with a remote cache, which cuts branching latency while keeping normal agent performance acceptable.
  - _Relies on:_ Neon separates Postgres compute from storage and branches via copy-on-write _(as of 2026-12-08)_
- In security incident response, the agent first assembles an incident timeline. It is then branched into isolated copies of conversation, memory and storage so that competing theories, such as a new integration from a recent deployment versus a compromised identity, can be investigated in parallel without a human approval layer.

## Tools, models & APIs mentioned

- **Neon** (product)
- **Databricks** (product)
- **Postgres** (other)

## How this applies to AX / design systems

Branching changes the supervision model for agentic UX: instead of approving each step, users review and merge the outcomes of parallel branches. That suggests a 'branch comparison / merge result' component, similar to a PR review, in the AI component library. The 'proposed memory' pattern also points to a memory-review UI where users can accept, reject or scope memories an agent suggests. For developer portals, Neon's branching documentation is a useful model for explaining copy-on-write branching to agent builders.

_Relevance 3/5: This is mostly backend infrastructure, but its claim that branching can replace step-by-step human approval, plus the idea of agents proposing memories, bears on how Parag designs delegation, supervision and review UX._

## Best moments

- [0:00](https://www.youtube.com/watch?v=1KedACPCONk&t=0s):
