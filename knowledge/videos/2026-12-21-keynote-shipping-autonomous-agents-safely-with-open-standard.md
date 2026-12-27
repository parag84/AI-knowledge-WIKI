---
title: 'Keynote: Shipping Autonomous Agents Safely with Open Standards,... - Rao Surapaneni,
  Google'
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=7vnPC2dtgNc
video_id: 7vnPC2dtgNc
published: '2026-12-21'
duration: '6:57'
topics:
- agents
- ai-security
- evals
- mcp-tools
- agent-memory
- infra-cost
- model-releases
relevance: 3
status: active
superseded_by: []
---

# Keynote: Shipping Autonomous Agents Safely with Open Standards,... - Rao Surapaneni, Google

[![Keynote: Shipping Autonomous Agents Safely with Open Standards,... - Rao Surapaneni, Google](../assets/thumbs/7vnPC2dtgNc.webp)](https://www.youtube.com/watch?v=7vnPC2dtgNc)

**Agentic AI Foundation** · 2026-12-21 · 6:57 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=7vnPC2dtgNc)

## Summary

A short AGNTCon + MCPCon NA 2026 keynote by Google Cloud VP Rao Surapaneni on moving enterprise agents from pilots into production with more autonomy. He argues that governance (identity, registry, policy, observability, evals, and a gateway-based data plane with a kill switch) built on open standards is what unblocks autonomy, and he announces Google's agent compute engine and enhanced agent governance capabilities. The main takeaway is a 'swap drill': an organization is agent-ready if it can quickly swap a model, harness or agent while retaining user memory and context.

## Key insights

- Enterprise agent governance is framed as five components: identity (agent, user, and user-delegated-to-agent), a registry for skills, plugins and agents, vendor-neutral enterprise policy, runtime observability including evals and cost metrics, and a data plane where every agent action goes through an agent gateway.
  - _Relies on:_ Components: identity, registry, policy, observability, data plane via agent gateway _(as of 2026-12-21)_
- Routing all agent actions through a secure agent gateway enables a kill switch when an agent 'goes rogue'. That makes gateway-level enforcement the recommended place for policy.
- The proposed readiness test is a 'swap drill': can you quickly swap a model, a harness or an agent while retaining the memory and human-in-the-loop context users have built up? Passing it shows organizational resiliency.
- Google announced an agent compute engine for long-running agents that sit dormant and then burst. It is described as a secure, sandboxed micro VM with sub-second hydration running on Google infrastructure.
  - _Relies on:_ Agent compute engine: micro VM, sub-second hydration, sandboxed; Announced by Google Cloud at AGNTCon + MCPCon NA 2026 _(as of 2026-12-21)_
- Google claims to be the only hyperscaler offering all three frontier models plus many open-weight models in one place, after adding GPT-6 to Model Garden.
  - _Relies on:_ GPT-6 available on Google Cloud Model Garden _(as of 2026-12-21)_
- Closing best practices: demand standard interfaces, give developers agent traces, federate identity across systems, own agent policies and enforce them via a gateway, and run evals for everything.
  - _Relies on:_ Protocols cited in description: MCP, A2A, OpenTelemetry _(as of 2026-12-21)_

## Tools, models & APIs mentioned

- **Agent compute engine** (product)
- **Google Cloud Model Garden** (product)
- **GPT-6** (model)
- **Gemini** (model)
- **MCP** (protocol)
- **A2A** (protocol)
- **OpenTelemetry** (protocol)

## How this applies to AX / design systems

The governance components map directly to AX surfaces Parag could design: a delegation and identity indicator that shows when an agent acts on a user's behalf, a registry browser for skills, plugins and agents in the developer portal, and a visible kill-switch or pause control backed by the gateway. The swap drill suggests memory and context should be presented as user-owned, portable objects that survive a model or agent swap. That is worth exploring as a 'context/memory panel' component in an AI component library. Trace viewers and policy-explanation UI are also candidates for the design system.

_Relevance 3/5: Useful background on the enterprise agent governance stack (identity delegation, registries, kill switch, traces) that AX and developer portal designs need to surface, but it is a high-level keynote with no UX specifics._

## Best moments

- [2:32](https://www.youtube.com/watch?v=7vnPC2dtgNc&t=152s): Agent compute engine announcement: micro VM with sub-second hydration for bursty long-running agents
- [3:37](https://www.youtube.com/watch?v=7vnPC2dtgNc&t=217s): Breakdown of agent governance: identity delegation, registry, policy, observability
- [4:38](https://www.youtube.com/watch?v=7vnPC2dtgNc&t=278s): Agent gateway data plane and kill switch for rogue agents
- [5:00](https://www.youtube.com/watch?v=7vnPC2dtgNc&t=300s): Swap drill homework: swap model, harness or agent while retaining memory
- [6:11](https://www.youtube.com/watch?v=7vnPC2dtgNc&t=371s): Closing best practices: standard interfaces, traces, federated identity, gateway policy, evals
