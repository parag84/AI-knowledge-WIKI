---
title: The One Thing Every AI Agent Framework Agrees On - Mislav Ivanda, Daytona
channel: AI Engineer
url: https://www.youtube.com/watch?v=WWIFiQi9U4w
video_id: WWIFiQi9U4w
published: '2026-11-09'
duration: '15:36'
topics:
- ai-security
- agents
- mcp-tools
- coding-agents
- ux-for-ai
- infra-cost
- evals
- startups-product
relevance: 3
status: active
superseded_by: []
---

# The One Thing Every AI Agent Framework Agrees On - Mislav Ivanda, Daytona

[![The One Thing Every AI Agent Framework Agrees On - Mislav Ivanda, Daytona](../assets/thumbs/WWIFiQi9U4w.webp)](https://www.youtube.com/watch?v=WWIFiQi9U4w)

**AI Engineer** · 2026-11-09 · 15:36 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=WWIFiQi9U4w)

## Summary

A talk by Mislav Ivanda, a developer experience engineer at Daytona, who integrated Daytona's sandboxes into many agent frameworks and noticed they all reduce to the same three operations: create a sandbox, run code in it, delete it. He compares three ways to run agent-generated code: allow lists and approval prompts, embedded runtimes like V8 or QuickJS, and a separate sandboxed VM. He argues only the separate VM keeps a compromised step from compromising the app, and shows frameworks deleting their local-execution alternatives. His takeaway is that frameworks, models, prompts and even sandbox providers are swappable, but the execution boundary shapes your architecture, so choose it before choosing a framework.

## Key insights

- Approval prompts and allow lists define what the model should use, not what it can use. Approving a single command like `python -c` gives the agent arbitrary socket, filesystem and code-execution power, and users mostly click yes without reading.
  - _Relies on:_ allow-list approach approves commands such as `python -c`; Claude approval prompts cited as an example _(as of 2026-11-09)_
- Embedded runtimes (V8, QuickJS) isolate only the glue code the agent writes. Tool calls made from inside the runtime, such as query database, send email or delete database, still execute on the host, so a malicious agent can act through those tools.
  - _Relies on:_ V8; QuickJS _(as of 2026-11-09)_
- Running agent code in a separate VM controlled through an API means 'a compromised sandbox is not a compromised app'. You can throw the sandbox away and spin up a new one without touching the host's network or filesystem.
- Major frameworks are deleting their local-execution options in favour of sandboxes rather than just adding sandbox support.
  - _Relies on:_ CrewAI removed its code interpreter tool in April 2026 and now points to dedicated sandbox services; AG2 retired its local coding executors in favour of a new sandbox code tool class that requires an explicit environment; Claude Agent SDK sandboxes by default using process-level isolation (like bubblewrap on Linux); OpenAI Agents SDK has a sandbox agent with native provider and Docker support, and still allows local execution with its flaws transparently listed; Mastra takes a similar approach to the OpenAI Agents SDK _(as of 2026-11-09)_
- Sandbox usage has evolved in three stages. It started with short-lived on-demand code runs, moved to running the whole agent inside the sandbox, and now includes thousands of concurrent sandboxes for reinforcement learning, post-training, benchmarks and parallel sub-agents.
- Frameworks, models, prompts, missing features (evals, tracing, memory) and sandbox providers are all swappable, often by a coding-agent refactor. The exceptions are durable execution and the execution boundary, because tools written to assume host access are hard to retrofit later.
  - _Relies on:_ durable execution named as the hard-to-replicate framework feature _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **Daytona** (product)
- **LangChain** (framework)
- **LangGraph** (framework)
- **Google ADK** (framework)
- **CrewAI** (framework)
- **AG2** (framework)
- **OpenAI Agents SDK** (sdk)
- **Claude Agent SDK** (sdk)
- **Mastra** (framework)
- **V8** (other)
- **QuickJS** (other)
- **bubblewrap** (other)
- **Docker** (product)

## How this applies to AX / design systems

The critique of approval prompts is directly useful for AX: tool-approval UI should show the real capability being granted (for example, that `python -c` means arbitrary execution and network access), not just the command text. An AI component library could add an execution-context indicator to tool-call cards (local, embedded runtime or sandbox) so users understand the blast radius before approving. For developer portals, documentation could include an 'execution boundary' decision page that comes before the framework quickstarts, matching the talk's advice to choose the boundary first.

_Relevance 3/5: The talk is mainly agent-infrastructure security, but its critique of approval prompts and its point about where code runs inform how Parag would design supervision and approval UX and how a developer portal should document execution boundaries._

## Best moments

- [1:03](https://www.youtube.com/watch?v=WWIFiQi9U4w&t=63s): Every framework integration reduces to the same three calls: create sandbox, run, delete
- [4:12](https://www.youtube.com/watch?v=WWIFiQi9U4w&t=252s): Why allow lists and approval prompts fail, and why users just click yes
- [5:13](https://www.youtube.com/watch?v=WWIFiQi9U4w&t=313s): Embedded runtimes still run tool calls on the host
- [7:50](https://www.youtube.com/watch?v=WWIFiQi9U4w&t=470s): Evidence that frameworks are deleting local execution: CrewAI, AG2, the Claude and OpenAI SDKs
- [12:56](https://www.youtube.com/watch?v=WWIFiQi9U4w&t=776s): Why the execution boundary is the one choice you can't easily swap later
