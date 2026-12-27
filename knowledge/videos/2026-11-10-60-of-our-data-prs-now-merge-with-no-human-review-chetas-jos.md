---
title: 60% of Our Data PRs Now Merge With No Human Review - Chetas Joshi, Robinhood
channel: AI Engineer
url: https://www.youtube.com/watch?v=MQiojLnK-E0
video_id: MQiojLnK-E0
published: '2026-11-10'
duration: '28:00'
topics:
- agents
- evals
- coding-agents
- ux-for-ai
- ai-security
- infra-cost
- mcp-tools
- agent-memory
- startups-product
relevance: 4
status: active
superseded_by: []
---

# 60% of Our Data PRs Now Merge With No Human Review - Chetas Joshi, Robinhood

[![60% of Our Data PRs Now Merge With No Human Review - Chetas Joshi, Robinhood](../assets/thumbs/MQiojLnK-E0.webp)](https://www.youtube.com/watch?v=MQiojLnK-E0)

**AI Engineer** · 2026-11-10 · 28:00 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=MQiojLnK-E0)

## Summary

Chetas Joshi from Robinhood's data platform team presents a hybrid AI reviewer for data pipeline PRs (schema changes, pipeline code, config, access grants) that AI coding assistants now open at machine speed. The design splits duties three ways: deterministic scripts check facts against sources of truth (schema registry, catalog, lineage, staging perf tests), an agent with repo-only tools judges what scripts can't see and scores risk, and humans own protected calls like sensitive grants, intent-changing migrations and low-confidence verdicts. The result is about 60% of PRs merging without human review, around 132 engineering hours saved a month and about 30% fewer incidents, with lessons to prove facts cheaply, 'flag, never clear' scary changes, and count false escalations as a real cost.

## Key insights

- Use a layered review. Deterministic scripts answer anything with an authoritative source of truth and block CI on failure. The agent's rules are told what layer 1 already covers, so it only spends judgment, and cost, on what scripts can't check.
  - _Relies on:_ Layer 1 checks: data contracts vs schema registry, required tags (owner, PII labels) vs catalog, lineage blast radius, staging performance test at production data volume with mock data; Merge requires passing layer 1 checks AND an approving review (agent or human) _(as of 2026-11-10)_
- The agent found a real breakage that every registered check missed. A column was widened from INT to BIGINT, and an unregistered job wrote it into a downstream table where it was still INT. The agent found it by walking pipeline definitions and access grants in the repo, then escalated with the full chain in its review comment.
  - _Relies on:_ Agent tools are repository-only: read, search, list files; Agent cannot query live catalog, lineage tool or production state; Lineage misses occur because each query engine must publish its own lineage _(as of 2026-11-10)_
- The agent is required to state the limits of its search honestly. It must say 'none found in the places it searched' rather than claim no downstream consumers exist, because ad hoc queries and dashboards are invisible to a repo search.
- Some categories are 'flag, never clear': the agent may only surface risk and reasoning, and a human always decides. These are grants touching sensitive data, migrations that change data meaning rather than mechanics, and any verdict the agent itself isn't confident in.
- Evaluate the reviewer on a 2x2 confusion matrix and track false escalations as a cost alongside misses. A gate that escalates everything doesn't reduce load. Misses mostly came from rule gaps rather than judgment failures, and each one becomes a new rule.
  - _Relies on:_ Miss rate about 2% as of August 31, 2026; No clean single false-escalation number; dominant cause is missing context _(as of 2026-11-10)_
- The feedback loop is manual. Humans reply agree or disagree with reasons on the agent's review comments, replies are collected daily, and the on-call engineer updates the rules by hand weekly. Nothing retrains automatically.
  - _Relies on:_ Daily collection, weekly manual rule update by on-call; Incident-investigation agent to assist is proposed, not built _(as of 2026-11-10)_
- Reported results and admitted design mistakes. The two layers run in parallel with no shared runtime state and no automatic fallback. A proposed fix routes the whole PR through a classifier and exposes layer 1 checks to the agent as callable tools.
  - _Relies on:_ About 60% of data pipeline PRs merged without human review; About 75% less manual review effort; About 132 engineering hours saved per month; Incidents tied to these PRs down about 30%; Results as of August 31, 2026 _(as of 2026-11-10)_

## How this applies to AX / design systems

The 'flag, never clear' categories and the escalation payload give a concrete spec for an agent approval or escalation component in an AI component library. The payload is line-anchored comments with reasoning, a risk score, and a verdict that stays honest about its scope. Parag could design a 'scope-of-search' disclosure pattern ('none found in: repo pipelines, grants') as a reusable citation or transparency token. The agree/disagree-with-reason reply loop suggests a structured feedback affordance on agent outputs rather than thumbs up/down. For developer portals, documenting which checks are deterministic and which are agent judgment mirrors how teams should explain agent review to API consumers.

_Relevance 4/5: This is a concrete production case of agent-human delegation boundaries, escalation with reasoning, and feedback loops, which are core AX patterns Parag designs for, though the domain is data-pipeline code review rather than UI._

## Best moments

- [3:39](https://www.youtube.com/watch?v=MQiojLnK-E0&t=219s): Three duties, three owners: scripts, agent, people
- [12:04](https://www.youtube.com/watch?v=MQiojLnK-E0&t=724s): Agent finds the unregistered downstream job that registered lineage missed
- [14:13](https://www.youtube.com/watch?v=MQiojLnK-E0&t=853s): 'None found is not the same as none exist': honesty about search scope
- [16:49](https://www.youtube.com/watch?v=MQiojLnK-E0&t=1009s): Categories where the agent can never approve
- [20:05](https://www.youtube.com/watch?v=MQiojLnK-E0&t=1205s): Miss vs false escalation matrix and 2% miss rate
