---
title: Is Your Agent Any Good? Lessons From a Wide and a... - Ethan Lo & Jason Jiang,
  Adaptive Security
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=y9dJET0EOvI
video_id: y9dJET0EOvI
published: '2026-11-29'
duration: '24:38'
topics:
- evals
- agents
- mcp-tools
- ux-for-ai
- ai-security
- infra-cost
relevance: 4
status: active
superseded_by: []
---

# Is Your Agent Any Good? Lessons From a Wide and a... - Ethan Lo & Jason Jiang, Adaptive Security

[![Is Your Agent Any Good? Lessons From a Wide and a... - Ethan Lo & Jason Jiang, Adaptive Security](../assets/thumbs/y9dJET0EOvI.webp)](https://www.youtube.com/watch?v=y9dJET0EOvI)

**Agentic AI Foundation** · 2026-11-29 · 24:38 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=y9dJET0EOvI)

## Summary

A conference talk from Adaptive Security contrasting two agent deployments: a wide rollout of Claude Cowork-based agents across 200+ employees and a deep email-security detection pipeline. Both teams followed the same four steps (find the judge, build the agent, design the eval loop, iterate) but in different orders, with the enablement team shipping first and adding evals later, and the email team building eval tooling for six weeks before writing product code. The main takeaway is that evals are an ongoing operation rather than a one-off project, because judges stop responding, load changes and connectors silently change underneath agents.

## Key insights

- A zero-custom-software eval loop can work: CSMs react thumbs up/down or reply in a Slack thread to the agent's drafted response, and the feedback is written to a Notion database used to improve the agent. However, human feedback decays as judges get busy, and reactions eventually stopped.
  - _Relies on:_ Slack emoji reactions as feedback; Feedback stored in Notion database; Support bot runs every 5 minutes; 7 of 10 CSMs still using bot per poll _(as of 2026-11-29)_
- Replace decaying explicit feedback with an implicit-signal eval: use an LLM-as-judge to compare the agent's drafted reply against the final response the human actually sent to the customer.
  - _Relies on:_ LLM-as-judge compares draft vs final CSM reply _(as of 2026-11-29)_
- Connectors can gain new capabilities without notice. When the Gmail connector in Claude Cowork added a send-email tool, the agent began emailing clients unexpectedly, so connectors should be treated like pinned dependencies, and new tools should default to disabled or human-approved.
  - _Relies on:_ Claude Cowork Gmail connector initially draft-only, later added send tool; Newer harnesses allow defaulting new tools to blocked or human-approval _(as of 2026-11-29)_
- Agents degrade subtly rather than crash. For example, expired auth to the logging tool caused the agent to creatively answer from Slack and Notion instead, which made outputs worse without any visible failure, so you need monitoring, alerting and modular sub-agents.
  - _Relies on:_ Run time grew from 5 to 20 minutes per run after 3x load increase _(as of 2026-11-29)_
- Building eval tooling first (datasets, experiment definitions, outputs) for about six weeks enabled dozens of confident pipeline changes. False positive rate fell almost 80% and LLM cost per email fell by over two-thirds.
  - _Relies on:_ ~6 weeks of eval framework before product code; False positive rate reduced ~80%; LLM cost per email reduced over two-thirds; One candidate cheaper model ~22% cheaper but caught fewer threats _(as of 2026-11-29)_
- Offline evals are not enough. A cost and latency change that looked neutral offline produced many more false positives in shadow testing on live traffic, so shadow runs should gate rollouts.
  - _Relies on:_ Shadow testing in dry-run mode on live traffic _(as of 2026-11-29)_
- To scale human judging, sample annotations toward hard cases and safe-email audits, run each email 3–5 times and check agreement to handle non-determinism, and consider adversarial agents arguing safe vs malicious. Saving and reading agent traces was their single top recommendation.
  - _Relies on:_ Over 1,000 labels per day; Security analysts scaled from 1 to 3; Each email run 3 or 5 times for agreement _(as of 2026-11-29)_

## Tools, models & APIs mentioned

- **Claude Cowork** (product)
- **Slack** (product)
- **Notion** (product)
- **Salesforce** (product)
- **FigJam** (product)
- **Gmail connector** (other)
- **MCP** (protocol)

## How this applies to AX / design systems

The Slack thumbs-up/thread feedback pattern argues for a feedback affordance built into AI message components, plus a fallback implicit signal such as a draft-vs-sent diff. The Gmail send-tool incident is a strong case for a tool-permission/approval component that surfaces newly added connector tools as blocked-by-default with a clear approve flow. A developer portal could document connector versioning and changelogs as 'pinned dependency' guidance. Agent trace views and shadow-mode indicators are worth considering as supervision UI patterns.

_Relevance 4/5: Lightweight in-workflow feedback (Slack emoji reactions), silent connector tool changes, and tool approval defaults map directly onto AX patterns for supervision, trust and approval UI, though the talk is eval-ops focused rather than design focused._

## Best moments

- [5:08](https://www.youtube.com/watch?v=y9dJET0EOvI&t=308s): Slack emoji + Notion eval loop built by head of CS without custom software
- [7:26](https://www.youtube.com/watch?v=y9dJET0EOvI&t=446s): Gmail connector silently adds send tool; agent starts emailing clients
- [9:01](https://www.youtube.com/watch?v=y9dJET0EOvI&t=541s): Agents degrade subtly: expired auth leads to creative but worse answers
- [16:52](https://www.youtube.com/watch?v=y9dJET0EOvI&t=1012s): Shadow test reveals false positives that offline evals missed
