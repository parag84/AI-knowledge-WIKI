---
title: AAIF First Anniversary Party - LIVE from San Francisco
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=1w44xzGvPtc
video_id: 1w44xzGvPtc
published: '2026-12-10'
duration: '1:25:19'
topics:
- mcp-tools
- agents
- coding-agents
- ai-security
- startups-product
- evals
relevance: 3
status: active
superseded_by: []
---

# AAIF First Anniversary Party - LIVE from San Francisco

[![AAIF First Anniversary Party - LIVE from San Francisco](../assets/thumbs/1w44xzGvPtc.webp)](https://www.youtube.com/watch?v=1w44xzGvPtc)

**Agentic AI Foundation** · 2026-12-10 · 1:25:19 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=1w44xzGvPtc)

## Summary

A livestreamed first-anniversary event for the Agentic AI Foundation (AAIF) in San Francisco, featuring a keynote by executive director Mazin Gilbert, a panel with AWS, OpenAI and Block, audience Q&A, and closing remarks from Workato's CTO. The keynote reviews growth metrics and the 10-project stack (MCP, A2A, Agent Gateway, Agent Skills, AGENTS.md, Goose, Open Responses, OpenEnv, Open Sandbox and more), while the panel argues standards are now adoption-driven rather than designed by committee and discusses open-source maintenance under AI-generated PR floods. The main takeaway is that year two is about execution: trust, identity, safety, governance and multi-agent deployment are the open gaps the community is working on.

## Key insights

- AAIF's flagship MCP has become a de facto standard. 86% of the foundation's survey respondents say they deploy or use it, and it reports over 5 billion downloads, 4.5 billion of them in the past year.
  - _Relies on:_ 86% of AAIF survey respondents deploy/use MCP; MCP >5 billion downloads, ~4.5 billion in past year; MCP celebrated two-year anniversary (open sourced Nov 2024) _(as of 2026-12-10)_
- MCP announced two extensions. 'Skills over MCP' lets agents discover and load shareable workflows, and 'events' lets agents react to triggers without a user prompt, which opens up proactive, event-driven agent behaviour.
  - _Relies on:_ MCP extension: skills over MCP; MCP extension: events _(as of 2026-12-10)_
- OpenAI says it converged on MCP instead of pushing its 2023 plugins format, because one MCP server working everywhere beats per-vendor plugins. It now backs MCP, MCP Apps, agent skills, agent plugins, AGENTS.md and Open Responses, and experiments with extensions internally before proposing them to the community.
  - _Relies on:_ ChatGPT plugins announced 2023; OpenAI supports MCP, MCP Apps, Agent Skills, agent plugins, AGENTS.md, Open Responses _(as of 2026-12-10)_
- James Ward recommends that spec authors ship a compliance/conformance test kit, which can be agent-generated from a prose spec. With the spec and test kit together, an agent can produce a consistent implementation in about 10 minutes, which bootstraps an ecosystem.
  - _Relies on:_ Harbor's ATIF (Agentic Trajectory Interchange Format); Compliance kit generated in Lean by an agent _(as of 2026-12-10)_
- To handle AI-driven PR floods, the panel recommends three things. Embed skills directly in the repo so any agent follows the project's conventions, use agent 'software factories' with guardrails to triage maintenance, and give passionate core contributors maintainer permissions.
  - _Relies on:_ Goose embeds skills in its repo; James Ward runs 50+ OSS projects through an agent software factory _(as of 2026-12-10)_
- Block's Open Intelligence Kit breaks Goose into a Rust library for building custom agents, with ACP capability built in. Block's Spiral also offers rolling one-year grants of about $100,000 for open intelligence projects.
  - _Relies on:_ Open Intelligence Kit is a Rust library; Spiral grants typically $100,000 for one year; Spiral core Goose team ~20 people _(as of 2026-12-10)_
- The panel and audience named agent identity, safety and governance as the unsolved gaps. AAIF answers these through working groups (identity, authorization, observability, agentic commerce) and recommends using its sandbox and gateway projects to contain agents.
  - _Relies on:_ AAIF has 8 working groups; Open Sandbox (contributed by Alibaba) saw 50x contribution growth; Agent Gateway >100 million image pulls since January _(as of 2026-12-10)_

## Tools, models & APIs mentioned

- **Model Context Protocol (MCP)** (protocol)
- **MCP Apps** (protocol)
- **Agent2Agent (A2A)** (protocol)
- **Goose** (product)
- **Open Intelligence Kit** (sdk)
- **AGENTS.md** (protocol)
- **Agent Skills** (protocol)
- **Open Responses** (api)
- **Agent Gateway** (product)
- **Open Sandbox** (product)
- **OpenEnv** (framework)
- **Agent Client Protocol (ACP, Zed)** (protocol)
- **ATIF (Harbor)** (protocol)
- **PR Agent** (product)
- **Mesh LLM** (product)
- **Buzz** (product)
- **Workato Enterprise MCP** (product)
- **ChatGPT** (product)

## How this applies to AX / design systems

MCP Apps, skills over MCP and MCP events signal where agent UI surfaces are heading. Event-triggered agents need notification and approval patterns in an AI component library, not just chat turns. For a developer portal, the 'compliance test kit alongside the spec' idea and the 'embed skills in the repo' tip suggest publishing agent-readable skills and conformance suites next to the API docs. The trust, identity and governance gaps named by the panel are design opportunities for supervision and audit UI, and the AAIF working groups are worth following.

_Relevance 3/5: Useful ecosystem background on the agent standards (MCP, MCP Apps, skills, plugins, ACP) that shape the agentic UX and developer portals Parag designs, but there's little direct UX or design-system content._

## Best moments

- [20:02](https://www.youtube.com/watch?v=1w44xzGvPtc&t=1202s): Keynote walk-through of the AAIF stack and what each project covers
- [22:06](https://www.youtube.com/watch?v=1w44xzGvPtc&t=1326s): MCP extensions (skills over MCP, events) and growth numbers
- [46:52](https://www.youtube.com/watch?v=1w44xzGvPtc&t=2812s): Shift from design-by-committee to adoption-driven standards
- [53:11](https://www.youtube.com/watch?v=1w44xzGvPtc&t=3191s): Agent-generated compliance test kits to bootstrap ecosystems
- [1:08:20](https://www.youtube.com/watch?v=1w44xzGvPtc&t=4100s): Software factory approach to OSS maintenance and repo-embedded skills
