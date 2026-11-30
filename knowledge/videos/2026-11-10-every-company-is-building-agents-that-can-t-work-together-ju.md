---
title: Every Company Is Building Agents That Can't Work Together - Justin Schroeder,
  Standard Agents
channel: AI Engineer
url: https://www.youtube.com/watch?v=3Krz7Rdd4JI
video_id: 3Krz7Rdd4JI
published: '2026-11-10'
duration: '34:49'
topics:
- agents
- mcp-tools
- coding-agents
- evals
- ux-for-ai
- ai-security
- infra-cost
- agent-memory
relevance: 4
status: active
superseded_by: []
---

# Every Company Is Building Agents That Can't Work Together - Justin Schroeder, Standard Agents

[![Every Company Is Building Agents That Can't Work Together - Justin Schroeder, Standard Agents](../assets/thumbs/3Krz7Rdd4JI.webp)](https://www.youtube.com/watch?v=3Krz7Rdd4JI)

**AI Engineer** · 2026-11-10 · 34:49 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=3Krz7Rdd4JI)

## Summary

Justin Schroeder of Standard Agents argues that businesses keep building their own domain-specific agents (rather than just MCP servers plus skill files) because they need integration, trust and efficacy, but those agents are incompatible one-offs. He announces the open-source Standard Agent Specification, a TypeScript-based agent runtime standard covering models, prompts, tools, sub-agents, parent hooks, effects and sandboxed threads, plus Standard Agent Builder, the first public runtime. The takeaway is that small, model-pinned, tightly scoped agents that can be packaged as NPM modules and composed are more trustworthy and evaluable than giving one frontier model ever more tools.

## Key insights

- Trust comes from capability restriction, not model good behaviour: "if an agent can do anything, it might do anything", so business agents should expose only process-specific tools (e.g. check battery, escalate to lead, ship replacement).
- Narrow, single-purpose agents on cheap models can be eval'd to high pass rates where benchmaxing becomes a positive; he claims a DeepSeek V4.1 Flash Gmail agent beats a Gmail skill on a frontier model, citing the GEPA finding that optimizing prompts beats fine-tuning models.
  - _Relies on:_ DeepSeek V4.1 Flash; Opus 5.5 as the frontier comparison; GEPA paper _(as of 2026-11-10)_
- The Standard Agent Specification defines agents entirely in TypeScript (defineModel, definePrompt, defineAgent, defineEffect) so agents can be packed as NPM packages and written by coding agents without a build step; any runtime language is allowed if it can execute the spec's TypeScript.
  - _Relies on:_ Spec at standardagentspec.org, open source, announced at talk; TypeScript chosen as the agent definition language; Five principles: vendor agnostic, domain-specific, coupled to a model, composable, portable _(as of 2026-11-10)_
- Conversations are modeled as side A and side B, each of which can be a prompt, a human, deterministic code (handler) or a sub-agent; pairing a worker prompt with a reviewer prompt gives built-in QA and reflection (e.g. catching a watermark on a generated image).
  - _Relies on:_ Tools can be a function, a prompt, or a full sub-agent _(as of 2026-11-10)_
- Parent hooks let an installed child sub-agent automatically modify the parent's hooks, so adding e.g. a Gmail agent requires no extra parent-prompt configuration; threads are sandboxes with their own messages, KV store, file system and permissioned code execution.
  - _Relies on:_ Hooks include filter messages, before tool call, after update message; Reference runtime implements threads on Cloudflare Durable Objects _(as of 2026-11-10)_
- Agents should pin a specific model, quantization and provider with fallback to a smarter model, exploiting model jaggedness; Tencent's model was far cheaper and best at generating 3D zen gardens in their Model Zen Garden project.
  - _Relies on:_ Model Zen Garden project; Tencent Y3 (as transcribed '10 cents Y three') _(as of 2026-11-10)_
- In the demo Claude Code built a battery warranty agent from a PDF process in 5 min 21 s; the Agent Builder admin view shows per-thread tool calls, model, cost, tokens, cache hit rate (94%), tools offered and full request body, and the spec mandates HTTP and WebSocket APIs so the same agent can be a website chatbot or an MCP server.
  - _Relies on:_ 5 minutes 21 seconds build time; 94% cache hit rate; Six tools offered to the model; HTTP API and WebSocket API required by spec _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **Standard Agent Specification** (protocol)
- **Standard Agent Builder** (framework)
- **Model Context Protocol (MCP)** (protocol)
- **A2A** (protocol)
- **ACP** (protocol)
- **x402** (protocol)
- **AGENTS.md** (other)
- **DeepSeek V4.1 Flash** 4.1 (model)
- **Claude Opus** 5.5 (model)
- **Claude Code** (product)
- **Nano Banana** (model)
- **TypeScript** (other)
- **Cloudflare Durable Objects** (product)
- **NPM** (product)

## How this applies to AX / design systems

The side A/side B model (prompt, human, handler, sub-agent) is a useful taxonomy for an AI component library: chat transcripts should visually distinguish human, agent, reviewer-agent and deterministic turns. The Agent Builder thread inspector (tool calls offered vs chosen, cost, tokens, cache hit, raw request) is a concrete reference for a supervision/observability component and for an agent detail page in a developer portal. The 'scoped tools = trust' argument suggests surfacing an agent's explicit tool allowlist in delegation and approval UI so users see what it cannot do. Worth an experiment documenting a packaged agent like an API reference page: model pin, tools, sub-agents, hooks, endpoints.

_Relevance 4/5: Its scoped-agent, side A/side B conversation model, admin thread view and trust framing directly inform AX patterns and how agent developer portals document composable agents, though it is mostly a runtime spec rather than UX guidance._

## Best moments

- [4:05](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=245s): Trust argument: 'if an agent can do anything, it might do anything' with the warranty example.
- [21:47](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=1307s): Side A / side B conversation types and built-in reviewer QA.
- [23:26](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=1406s): Parent hooks enabling zero-config composition of sub-agents.
- [30:11](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=1811s): Demo: Claude Code builds a warranty agent in 5:21 and the generated files.
- [31:44](https://www.youtube.com/watch?v=3Krz7Rdd4JI&t=1904s): Agent Builder admin view with tool calls, cost, cache hit and request body.
