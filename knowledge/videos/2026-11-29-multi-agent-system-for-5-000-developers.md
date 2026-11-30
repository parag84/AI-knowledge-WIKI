---
title: Multi Agent System for 5,000+ Developers
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=aHcf51UADUY
video_id: aHcf51UADUY
published: '2026-11-29'
duration: '30:59'
topics:
- agents
- mcp-tools
- infra-cost
- ux-for-ai
- evals
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# Multi Agent System for 5,000+ Developers

[![Multi Agent System for 5,000+ Developers](../assets/thumbs/aHcf51UADUY.webp)](https://www.youtube.com/watch?v=aHcf51UADUY)

**Agentic AI Foundation** · 2026-11-29 · 30:59 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=aHcf51UADUY)

## Summary

A conference talk at AGNTCon + MCPCon NA 2026 by a software architect who runs a Discord community bot built on Google ADK, with one root orchestrator and 16 sub-agents serving about 5,000+ developers. He walks through the architecture (thin orchestrator, sequential and parallel workflow agents, Python function tools instead of MCP, before-model callbacks for PII redaction and date injection) and the deployment cost story from Cloud Run to an E2 micro VM. The main takeaway is a production bug where a `break` on the first final response in the event loop let a failing parallel branch (dev.to 404) become the user-facing answer, plus a still-open problem where the slowest branch wins.

## Key insights

- Keep the root orchestrator thin with no tools of its own and only sub-agents. If the root LLM has tools, it sometimes answers directly instead of transferring to the right sub-agent.
  - _Relies on:_ Google Agent Development Kit (ADK); sub_agents array on root agent; transfer_to_agent used for routing _(as of 2026-11-29)_
- In Google ADK the agent description works as the routing contract. It tells the orchestrator what the agent does, what it accepts and what it outputs or errors with, so treat it like an API spec rather than a comment.
  - _Relies on:_ Google ADK agent description field _(as of 2026-11-29)_
- The latency of a parallel fan-out is the slowest branch, not the sum, but the synthesizer step can dominate. Here a 5.2s fan-out plus an ~11s synthesis gave ~17s user wait, so caching (including semantic caching) is still needed.
  - _Relies on:_ Stack Overflow branch 5.2 s; synthesizer ~10–11 s; total ~17 s _(as of 2026-11-29)_
- In parallel ADK agents every branch emits its own final response. Breaking the event loop on the first is_final_response let a fast-failing dev.to branch (404) become the reply for about a year, until a user reported it on Discord. The fix is to wait for all branches before responding.
  - _Relies on:_ is_final_response check per branch; break cancels the asyncio task group / GeneratorExit; dev.to branch failed in 1.3 s _(as of 2026-11-29)_
- Inject deterministic facts like the current date through a before-model callback, about 10 tokens appended to instructions, rather than a tool round trip. Without it the bot recommended a 2020 article as the top Angular pick in May 2026.
  - _Relies on:_ ADK before_model_callback; also before/after agent callbacks; PII sanitizer and tool cache implemented as callbacks _(as of 2026-11-29)_
- Skip MCP when you own both ends of every call; use plain function tools. Use MCP only when crossing an organizational boundary or serving clients you don't control.
  - _Relies on:_ 0 MCP servers in production; Python function tools in ADK _(as of 2026-11-29)_
- A long-lived websocket Discord bot fits Cloud Run poorly. It needed min-instances 1, max-instances 1 and no CPU throttling, which switched to instance-based billing at about $47/month. Moving the same Docker image to an always-free E2 micro VM cut it to about $3–4/month.
  - _Relies on:_ Cloud Run no-cpu-throttling → instance-based billing; ~$47/month on Cloud Run; E2 micro VM ~$3–4/month _(as of 2026-11-29)_

## Tools, models & APIs mentioned

- **Google Agent Development Kit (ADK)** (framework)
- **Gemini** 2.5 Flash (model)
- **Model Context Protocol** (protocol)
- **Google Cloud Run** (product)
- **Google Compute Engine E2 micro** (product)
- **Discord** (product)
- **ADK web debugging tool** (product)
- **Google Antigravity CLI** 2.0 (product)
- **Google Cloud Logging** (product)

## How this applies to AX / design systems

The first-branch-wins bug is a design lesson for AX: a multi-agent answer UI should show per-branch status (running, failed, done) instead of only the final synthesized text. That suggests a fan-out progress or tool-call status component in the AI component library. The gap between the ADK dev view, which shows all branches, and the Discord user view, which shows only the final output, also argues for a progressive-disclosure 'show agent trace' pattern so users can spot degraded answers. For developer portal docs, the 'description is the contract' framing and the guidance on when to use MCP versus function tools make good explainer content.

_Relevance 3/5: Mostly backend agent architecture and ops, but the parallel-branch failure surfacing as a user-facing reply and the hidden-versus-visible branch output are directly relevant to how AX should show partial failures and multi-agent progress._

## Best moments

- [6:07](https://www.youtube.com/watch?v=aHcf51UADUY&t=367s): Agent tree: root plus sub-agents, mixing workflow and LLM agents
- [9:53](https://www.youtube.com/watch?v=aHcf51UADUY&t=593s): Parallel fan-out latency math and the synthesizer bottleneck
- [17:02](https://www.youtube.com/watch?v=aHcf51UADUY&t=1022s): Date injection via a before-model callback instead of a tool
- [22:31](https://www.youtube.com/watch?v=aHcf51UADUY&t=1351s): Root cause of the break-on-first-final-response bug
- [27:09](https://www.youtube.com/watch?v=aHcf51UADUY&t=1629s): Open problem where the slowest branch wins; dev UI vs user UI
