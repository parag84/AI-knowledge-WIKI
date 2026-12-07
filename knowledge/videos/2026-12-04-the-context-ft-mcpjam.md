---
title: The Context ft. MCPJam
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=aRFozqX4Adw
video_id: aRFozqX4Adw
published: '2026-12-04'
duration: '29:34'
topics:
- mcp-tools
- evals
- ux-for-ai
- agents
- ai-security
- coding-agents
- infra-cost
relevance: 4
status: active
superseded_by: []
---

# The Context ft. MCPJam

[![The Context ft. MCPJam](../assets/thumbs/aRFozqX4Adw.webp)](https://www.youtube.com/watch?v=aRFozqX4Adw)

**Agentic AI Foundation** · 2026-12-04 · 29:34 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=aRFozqX4Adw)

## Summary

An episode of The Context livestream from the Agentic AI Foundation featuring Prathmesh Patel, CEO of MCPJam, on testing MCP servers across clients like ChatGPT, Claude, Gemini, Muse and Copilot. He argues that MCP servers fail in production because the protocol is an integration boundary: server logs can't show whether the user actually got value. He then demos MCPJam's side-by-side multi-client playground, OAuth debugger, a 'Can I use'-style client capability matrix, and MCP-specific evals. The main takeaway is that client and harness differences, not the model, now drive MCP server behavior, so teams should verify against real client profiles and run their own experiments rather than rely on fast-aging best practices.

## Key insights

- Identical server-side logs (same tool calls, latency, sessions) can come from conversations where one user got what they wanted and another didn't. Server telemetry alone can't measure MCP success, so you need end-to-end evals that start from a user prompt.
  - _Relies on:_ Example used Asana get-project-status tool call logs _(as of 2026-12-04)_
- Patel frames MCP quality as a 'user value chain' with stages you test one by one: connection/auth, tool discovery, tool selection, argument passing, response usability, and error recovery by the agent.
- Client environment means three layers: model, agent harness and host application. Products that share a harness can still differ at the host layer, for example ChatGPT, ChatGPT desktop and Codex sharing the OpenAI runtime but exposing different capabilities.
  - _Relies on:_ ChatGPT work, ChatGPT work desktop and Codex share the same agent harness per speaker _(as of 2026-12-04)_
- MCPJam publishes an open-source 'Can I use'-style capability matrix for MCP clients. It shows per-capability adoption percentages (elicitation, MCP Apps, MCP events, tasks, skills over MCP, pagination following), so you can check whether to build a feature before relying on it.
  - _Relies on:_ Claude Code announced beta support for skills over MCP; MCP spec moving to a 6-month release cadence, next release end of Q1; Claude supports elicitations and MCP tasks _(as of 2026-12-04)_
- MCPJam's OAuth debugger presents the MCP OAuth flow as an explicit step-by-step state machine across protocol versions and client registration methods. Each failed step (for example, the protected resource metadata request) comes with a fix prompt you can paste into a coding agent.
  - _Relies on:_ Supports testing client registration methods incl. CIMD; Supports stdio and streamable HTTP transports _(as of 2026-12-04)_
- Patel says clients are converging on core spec capabilities but diverging on extensions such as MCP events, skills over MCP, tasks, code mode and progressive tool search. Behavior now depends more on client and harness than on model, so 'try it yourself' beats generic best-practice lists.
  - _Relies on:_ OpenCode uses code mode; Claude uses search-and-call (tool search) per Darren _(as of 2026-12-04)_
- MCPJam's playground is free with your own provider keys at app.mcpjam.com. Evals come with free credits and then consumption-based pricing.
  - _Relies on:_ app.mcpjam.com; Playground free; evals consumption-based after free credits _(as of 2026-12-04)_

## Tools, models & APIs mentioned

- **MCPJam** (product)
- **Model Context Protocol** (protocol)
- **MCP Inspector** (product)
- **MCP Apps** (protocol)
- **ChatGPT** (product)
- **Claude** (product)
- **Claude Code** (product)
- **Codex** (product)
- **OpenCode** (product)
- **Asana MCP server** (product)

## How this applies to AX / design systems

The 'Can I use for MCP clients' matrix is a strong pattern to borrow for a developer portal: a capability-support table showing which clients support elicitation, MCP Apps UI, tasks and skills, linked from each API doc page. The side-by-side multi-client trace view, with per-span latency and token usage, is a reference design for an AI component library's trace or tool-call inspector component. The OAuth debugger's state-machine UI with copy-to-agent fix prompts is a concrete pattern for portal onboarding and troubleshooting flows. Approval and elicitation UI components should also be designed to degrade gracefully, since client support for these varies widely.

_Relevance 4/5: The client capability matrix, the user value chain and the cross-client trace comparison map directly onto how Parag would design developer-portal docs and testing UX for MCP integrations and agentic tool-call UI._

## Best moments

- [9:47](https://www.youtube.com/watch?v=aRFozqX4Adw&t=587s): Identical server logs vs divergent user outcomes example
- [11:51](https://www.youtube.com/watch?v=aRFozqX4Adw&t=711s): Model / harness / host application layering diagram
- [13:12](https://www.youtube.com/watch?v=aRFozqX4Adw&t=792s): User value chain: the request-flow stages to test
- [15:29](https://www.youtube.com/watch?v=aRFozqX4Adw&t=929s): Demo: one prompt across three clients side by side with traces
- [19:07](https://www.youtube.com/watch?v=aRFozqX4Adw&t=1147s): Can I use-style MCP client capability matrix
