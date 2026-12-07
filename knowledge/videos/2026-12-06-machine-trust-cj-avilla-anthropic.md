---
title: Machine Trust — CJ Avilla, Anthropic
channel: AI Engineer
url: https://www.youtube.com/watch?v=_uyN-ie7L9g
video_id: _uyN-ie7L9g
published: '2026-12-06'
duration: '26:12'
topics:
- ai-security
- agents
- ux-for-ai
- mcp-tools
- evals
- infra-cost
relevance: 4
status: active
superseded_by: []
---

# Machine Trust — CJ Avilla, Anthropic

[![Machine Trust — CJ Avilla, Anthropic](../assets/thumbs/_uyN-ie7L9g.webp)](https://www.youtube.com/watch?v=_uyN-ie7L9g)

**AI Engineer** · 2026-12-06 · 26:12 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=_uyN-ie7L9g)

## Summary

A talk by CJ Avilla (Anthropic) at AI Engineer on how to build trustworthy-by-default agent systems once agents operate beyond what humans can verify. He grounds trust in sociology and organizational research, then proposes four layers (model, bound, watch, respond) illustrated with Claude Managed Agents features such as vaulted credentials, MCP tunnels, YAML policies with human-signed ceilings, auto mode, offline session reviews and OTel. The main takeaway is to design for appropriate rather than greater trust: let evidence from watching and responding grow or shrink each agent's permissions between a base policy and a human-signed ceiling.

## Key insights

- Agent permissions are a three-tier policy model: a base policy with the minimum every agent needs, a human-signed ceiling with the maximum allowed system-wide, and per-session policies in between. Agents can request access that grows their policy up to, but never past, the ceiling.
  - _Relies on:_ Policies defined as YAML covering domains, paths, HTTP methods, executables and descriptions; Reference implementation uses NVIDIA Open Shell with Claude Managed Agents; Open Shell quick start ships a Docker image _(as of 2026-12-06)_
- Permissions should shrink based on evidence. Access an agent repeatedly requests can be promoted at the agent level, and unused access can be pruned back to base, for example GitHub access unused for two weeks.
- Asking users to click "allow" on tool calls doesn't work. The speaker recommends auto mode or an automated approval system, backed by online classifiers and offline checks.
  - _Relies on:_ Auto mode supported in Claude Managed Agents and Claude Code; Online checks are probes and classifiers run per request on the inference provider side _(as of 2026-12-06)_
- Credentials can be vaulted so they stay out of both the agent loop and the sandbox and are injected only at the egress point. MCP tunnels can keep MCP traffic off the public internet, alongside self-hosted sandboxes.
  - _Relies on:_ Claude Managed Agents credential vault with injection at egress; MCP tunnels available through the Claude platform _(as of 2026-12-06)_
- Enterprises can pre-screen every request through inference hooks, which send a webhook to the customer's own infra before a request reaches inference (for example, to block credit card numbers). Managed Agents doesn't have inference hooks yet, but setting tool policies to "always ask" and adding your own classifier gives a similar mechanism.
  - _Relies on:_ Inference hooks available for Claude Enterprise; Claude Managed Agents lacks inference hooks as of the talk _(as of 2026-12-06)_
- Offline session reviews check exported sessions against a policy describing expected behavior and flag deviations for humans, who then adjust ceilings. OTel export following the GenAI semantic conventions can be enabled from the Claude dashboard and routed to tools like Sentry for alerting.
  - _Relies on:_ Cookbook: managed-agents-cma-agent-security-review; Works with Claude Managed Agents and Agent SDK sessions; OTel export follows GenAI spec standards _(as of 2026-12-06)_
- To limit the blast radius, keep a global way to interrupt all agents, revoke keys, and sign a narrower ceiling policy, such as removing all network access, that applies across every agent. Managed Agents can pause complex multi-agent flows and resume them where they left off.
  - _Relies on:_ "managed agents secure" skill in the Claude API skill for Claude Code produces a security report _(as of 2026-12-06)_

## Tools, models & APIs mentioned

- **Claude Managed Agents** (product)
- **NVIDIA Open Shell** (framework)
- **Claude Code** (product)
- **Claude Agent SDK** (sdk)
- **Inference hooks (Claude Enterprise)** (api)
- **MCP tunnels** (protocol)
- **OpenTelemetry** (protocol)
- **Sentry** (product)
- **Claude Opus** 5.5 (model)

## How this applies to AX / design systems

The base / session / ceiling policy model maps naturally to a permission-scope UI component: a meter or range showing what the agent currently has against what the human signed. It would pair with "request access" and "promote" or "prune" actions, which could be prototyped as a Lit component. Because per-call "allow" prompts are said to fail, AX work should shift approval UI toward policy authoring, signing ceilings, and reviewing flagged sessions rather than per-tool-call dialogs. For developer portals, the talk outlines a doc structure (model / bound / watch / respond) and an onboarding path built on YAML policy examples and the security-review cookbook.

_Relevance 4/5: The talk is a concrete trust and delegation framework for agents. Its claim that "click allow" approval prompts don't work, plus the grow/shrink policy model, directly shapes how Parag would design supervision and approval UX, though it is infrastructure-heavy rather than UI-focused._

## Best moments

- [16:55](https://www.youtube.com/watch?v=_uyN-ie7L9g&t=1015s): Introduces base policy, human-signed ceiling and per-session grow/shrink.
- [19:19](https://www.youtube.com/watch?v=_uyN-ie7L9g&t=1159s): Argues that clicking allow doesn't work and recommends auto mode.
- [20:25](https://www.youtube.com/watch?v=_uyN-ie7L9g&t=1225s): Inference hooks, and a workaround using always-ask tool policies.
- [21:25](https://www.youtube.com/watch?v=_uyN-ie7L9g&t=1285s): Offline session security reviews and OTel export.
- [23:31](https://www.youtube.com/watch?v=_uyN-ie7L9g&t=1411s): Responding to incidents: interrupt, revoke keys, sign a narrower ceiling.
