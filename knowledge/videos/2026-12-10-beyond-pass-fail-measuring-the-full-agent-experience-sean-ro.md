---
title: 'Beyond Pass/Fail: Measuring the Full Agent Experience - Sean Roberts, Netlify'
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=3wXJbjV6YAE
video_id: 3wXJbjV6YAE
published: '2026-12-10'
duration: '28:18'
topics:
- evals
- mcp-tools
- ux-for-ai
- agents
- coding-agents
- rag
- infra-cost
relevance: 5
status: active
superseded_by: []
---

# Beyond Pass/Fail: Measuring the Full Agent Experience - Sean Roberts, Netlify

[![Beyond Pass/Fail: Measuring the Full Agent Experience - Sean Roberts, Netlify](../assets/thumbs/3wXJbjV6YAE.webp)](https://www.youtube.com/watch?v=3wXJbjV6YAE)

**Agentic AI Foundation** · 2026-12-10 · 28:18 · relevance 5/5 · [Watch on YouTube](https://www.youtube.com/watch?v=3wXJbjV6YAE)

## Summary

Sean Roberts, VP of Applied AI at Netlify, presents a talk on measuring agent experience (AX) beyond pass/fail evals, using MCP servers as the main example. He introduces Axis, Netlify's free open-source tool that runs real agents (e.g., Claude Code, Codex, Goose) against defined scenarios with prompts, rubrics and variants, then scores runs on goal achievement, environment, service and agent, plus per-tool-call trace analysis. The takeaway is that AX decisions (MCP vs CLI vs skills, tool counts, OpenAPI-generated MCPs) should be tested programmatically rather than made on hype and hunches, especially since MCP is Netlify's top sign-up-to-paid channel.

## Key insights

- Pass/fail evals hide the agent's journey: a pass can mask that the MCP server was never called, that excess turns were taken, or that errors were recovered. A fail can come from the environment or the agent rather than your service. Score each run on goal achievement, environment, service and agent so you can tell what you actually control.
  - _Relies on:_ Four AX dimensions: goal achievement, environment quality, service quality, agent decision-making _(as of 2026-12-10)_
- Axis scenarios are defined by a prompt, judging criteria, and variants. Variants are permutations of what the agent has access to: MCP only, MCP plus CLI plus skills, an older version, or docs only. Assertions can cover the whole trace, not just the output, for example 'expected the MCP server to be called, not the raw API'.
  - _Relies on:_ Axis is a free, open-source tool from Netlify; Axis ships with dozens of agents out of the box; Command: axis run _(as of 2026-12-10)_
- In Netlify's test, a 5-tool focused MCP was compared with a 500-tool MCP and a CLI-only control across three agents. Because the agents now filter and reduce tools before adding them to context, more tools performed fine and did not meaningfully grow context size.
  - _Relies on:_ Test compared a 5-tool focused list, a 500-tool full MCP, and a CLI control; Example prompt: deploy the site to production and write the live URL to a file _(as of 2026-12-10)_
- Generating an MCP server directly from an OpenAPI spec can cause ambiguity failures. Netlify found a field simply named 'account' could mean a user, a team, or something else, and it only surfaced through scenario testing.
  - _Relies on:_ OpenAPI/Swagger-to-MCP generation _(as of 2026-12-10)_
- Agents change faster than models, with agent repos shipping hundreds of changes a week, so measure against agents rather than models. Agents now tend to web-search before web-fetching even when given a docs URL, which makes docs content a leading indicator of AX quality.
  - _Relies on:_ Agents reach for web search more than web fetch _(as of 2026-12-10)_
- Good developer experience can create a false sense of good agent experience. Practices like CLI auto-update help humans but break autonomous agent flows.
- Run AX evals in CI on a recurring schedule and for high-risk changes, not on every commit, because suites with hundreds of scenarios get expensive. Per-dimension breakdowns let you attribute a regression to the agent vendor, for example a Codex-specific failure that Netlify escalated to OpenAI.
  - _Relies on:_ MCP is Netlify's highest-converting sign-up-to-paid channel; Netlify reports hundreds of millions of MCP tool calls _(as of 2026-12-10)_

## Tools, models & APIs mentioned

- **Axis** (framework)
- **Model Context Protocol** (protocol)
- **MCP Tasks API** (api)
- **Claude Code** (product)
- **Codex** (product)
- **Goose** (product)
- **OpenAPI / Swagger** (other)
- **Netlify** (product)

## How this applies to AX / design systems

The four-dimension model (goal, environment, service, agent) gives Parag a ready framework for an AX quality rubric his team could adopt or publish on the developer portal. Treat docs, the CLI, MCP and skills as variants to test, and optimise docs content for agent web search, not just human navigation. Audit portal and API naming for ambiguous fields like 'account', and flag DX conveniences such as auto-updates or interactive prompts that block autonomous agents. A concrete experiment is running Axis against the portal's 'implement X from this docs page' tasks, comparing docs-only, MCP and skills variants.

_Relevance 5/5: It frames agent experience (AX) as a measurable discipline with a concrete four-dimension framework, which bears directly on how Parag designs AX and agent-facing developer portals and docs._

## Best moments

- [1:35](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=95s): Defines AX and the DoorDash courier analogy
- [10:14](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=614s): Explains the Axis approach and the four judging dimensions
- [16:02](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=962s): Walks through a config example: 5 vs 500 tools vs CLI variants
- [19:08](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=1148s): OpenAPI-generated MCP ambiguity, and agents changing faster than models
- [20:10](https://www.youtube.com/watch?v=3wXJbjV6YAE&t=1210s): Agents prefer web search over fetch; DX habits that break agents
