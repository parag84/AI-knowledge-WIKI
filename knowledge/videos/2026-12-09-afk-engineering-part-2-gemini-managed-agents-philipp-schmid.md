---
title: 'AFK Engineering (Part 2): Gemini Managed Agents — Philipp Schmid, Google DeepMind'
channel: AI Engineer
url: https://www.youtube.com/watch?v=8y9S9nh60zQ
video_id: 8y9S9nh60zQ
published: '2026-12-09'
duration: '40:02'
topics:
- agents
- ai-security
- mcp-tools
- agent-memory
- coding-agents
- infra-cost
- evals
relevance: 3
status: active
superseded_by: []
---

# AFK Engineering (Part 2): Gemini Managed Agents — Philipp Schmid, Google DeepMind

[![AFK Engineering (Part 2): Gemini Managed Agents — Philipp Schmid, Google DeepMind](../assets/thumbs/8y9S9nh60zQ.webp)](https://www.youtube.com/watch?v=8y9S9nh60zQ)

**AI Engineer** · 2026-12-09 · 40:02 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=8y9S9nh60zQ)

## Summary

A workshop segment where Philipp Schmid (Google DeepMind) shows how to build a remote GitHub pull-request reviewer using Gemini Managed Agents, the API counterpart of the Antigravity agent harness. He walks through API key and GitHub OAuth setup, calling the Interactions API with a managed sandbox, defining a custom agent with system instructions, AGENTS.md and skills, and attaching a remote GitHub MCP server. The main takeaway is the Credentials API: an egress proxy swaps dummy tokens for real secrets only for allow-listed domains, so agents can call external services without ever holding credential values.

## Key insights

- Gemini Managed Agents runs a server-side agent loop in a remote sandbox from a single Interactions API call: you pick an agent (antigravity preview), a model in agent config, an environment set to remote, streaming, and an input. Google Search, code execution and file system tools are built in, and context is compacted automatically.
  - _Relies on:_ Interactions API; agent ID: anti-gravity preview agent; model: Gemini 4 Carbon (also 3.8 Flash mentioned); sandbox: Ubuntu, 4 vCPUs, 16 GB memory (later stated as eight and 16 GB); native tools: Google Search, code execution, file system; automatic context compaction _(as of 2026-12-09)_
- Conversation state and machine state are separated. The environment ID returned by the first call can be reused in later requests or by other agents and sub-agents, so files persist across agents while conversation context stays per interaction.
  - _Relies on:_ environment ID returned per request; environments API for downloading artifacts; one environment = one instance, no horizontal scaling; multiple agents can share one environment _(as of 2026-12-09)_
- Custom agents are created with your own ID (e.g. a PR reviewer) on top of a base agent, with system instructions, tools, and a scaffolded environment. An uploaded .agents folder works as in the IDE: AGENTS.md is injected into every request, and each skill's name and description go into the system prompt so the agent can load the full skill when needed.
  - _Relies on:_ AGENTS.md always included in every request; skill name + description added to system instructions _(as of 2026-12-09)_
- The Credentials API keeps secrets out of the sandbox. The agent sees a dummy token, and an egress proxy substitutes the real value only on requests to the domains on each credential's network allow list. A prompt-injected exfiltration request to another URL therefore gets nothing usable.
  - _Relies on:_ Credentials API; egress proxy managed by Google; credential types: environment variables, auth configurations, bearer tokens; per-credential network allow list required _(as of 2026-12-09)_
- Credential values can never be read back or updated after creation, only used, listed or deleted. Rotation happens by creating a new credential and changing the reference, without touching the agent environment, which suits policies such as rotating a GitHub token every 7 days.
  - _Relies on:_ credentials are write-once, non-readable; rotation via new credential reference _(as of 2026-12-09)_
- Remote MCP servers declared in tools can reference credentials, so tool calls to the GitHub MCP server go through the proxy with the real token injected. The OAuth broker step (sign in with GitHub, get a token, store it as a credential) is still the developer's job; there is no built-in connect UI or agent identity service yet.
  - _Relies on:_ GitHub MCP server; no native connect-button UI or agent identity service currently _(as of 2026-12-09)_
- During preview the sandbox compute is free and you pay only for model tokens. There are no native traces in AI Studio yet, but the stream exposes every step, so it can be piped into LangSmith or other tracing tools.
  - _Relies on:_ sandbox compute free during preview; no native AI Studio traces for managed agents yet; LangSmith integration via stream _(as of 2026-12-09)_

## Tools, models & APIs mentioned

- **Gemini Managed Agents** (api)
- **Interactions API** (api)
- **Credentials API** (api)
- **Antigravity** (product)
- **Gemini 4 Carbon** (model)
- **Gemini Flash** 3.8 (model)
- **GitHub MCP server** (product)
- **Model Context Protocol** (protocol)
- **Google AI Studio** (product)
- **LangSmith** (product)
- **GitHub OAuth Apps** (other)

## How this applies to AX / design systems

The dummy-token and allow-list model gives Parag a clear mental model for an AX 'connections' component. It could show each connected service with its allowed domains, a non-revealable credential state, and rotate/delete actions instead of edit, which mirrors the write-once API semantics. Since Google leaves the OAuth connect UI to developers, a reusable Lit 'connect service' plus step-stream timeline component (showing each streamed agent action and tool call) is a concrete design-system experiment. For developer portals, the separation of environment state vs conversation state and the AGENTS.md/skills loading rules are worth documenting visually on agent-platform doc pages.

_Relevance 3/5: Mostly backend agent infrastructure, but the credential, OAuth-connect and step-streaming patterns bear directly on how Parag would design connect/approval flows and developer-portal docs for agent platforms._

## Best moments

- [5:15](https://www.youtube.com/watch?v=8y9S9nh60zQ&t=315s): Architecture of managed agents: sandbox specs, server-side loop and the minimal API call shape
- [6:54](https://www.youtube.com/watch?v=8y9S9nh60zQ&t=414s): Conversation state vs machine/environment state and reusable environment IDs
- [21:18](https://www.youtube.com/watch?v=8y9S9nh60zQ&t=1278s): How AGENTS.md and skills are loaded into every request
- [28:46](https://www.youtube.com/watch?v=8y9S9nh60zQ&t=1726s): Credentials API and egress proxy explained: why tokens don't belong in the sandbox
- [33:55](https://www.youtube.com/watch?v=8y9S9nh60zQ&t=2035s): End-to-end flow from GitHub OAuth sign-in to credential-backed remote MCP tool calls
