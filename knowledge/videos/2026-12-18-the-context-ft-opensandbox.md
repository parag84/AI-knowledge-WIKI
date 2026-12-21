---
title: The Context ft. OpenSandbox
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=RJLJ9Uz0x98
video_id: RJLJ9Uz0x98
published: '2026-12-18'
duration: '45:21'
topics:
- ai-security
- mcp-tools
- agents
- infra-cost
- coding-agents
relevance: 3
status: active
superseded_by: []
---

# The Context ft. OpenSandbox

[![The Context ft. OpenSandbox](../assets/thumbs/RJLJ9Uz0x98.webp)](https://www.youtube.com/watch?v=RJLJ9Uz0x98)

**Agentic AI Foundation** · 2026-12-18 · 45:21 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=RJLJ9Uz0x98)

## Summary

A livestream episode of The Context (Agentic AI Foundation) featuring Sky Tao of Alibaba presenting OpenSandbox, an Apache 2.0 open-source sandbox platform for running AI agents safely, now donated to the AAIF. Sky demos Goose with its local shell disabled, using only the OpenSandbox MCP server to create a Python 3.12 container, write and run a web app, expose a port and then kill the sandbox, and explains the architecture: control plane, execd data plane, and egress/credential security. The main takeaway is that agent execution needs isolated, agent-friendly APIs with egress control and a credential vault that keeps secrets out of the sandbox, with the same SDK/MCP API running from local Docker up to Firecracker-based high-density production.

## Key insights

- You can force an agent to act only inside an isolated environment by disabling its built-in local shell/developer extension and exposing only a sandbox MCP server as its toolset. Every file write and command then happens in the container, not on the host.
  - _Relies on:_ Demo used Goose with its built-in developer/shell extension disabled; OpenSandbox MCP server was the only tool available; Sandbox image Python 3.12, app exposed on port 8000 _(as of 2026-12-18)_
- OpenSandbox splits into three parts: a control plane for lifecycle (create, timeout, pools, snapshot), an in-sandbox execd agent binary for commands and file ops plus an ingress gateway, and an outbound security layer. These sit behind documented OpenAPI specs, so runtimes can be swapped without changing agent code.
  - _Relies on:_ Runtime backends: Docker locally, Kubernetes and 'fast sandbox' in production; Built-in execd binary inside sandbox _(as of 2026-12-18)_
- The Firecracker-based fast sandbox tier is reported at about 65 ms P50 creation time, up to 800 sandboxes per node and about 10 MB memory overhead per sandbox. That speed enables auto-pause and auto-resume while an agent waits on a human reply.
  - _Relies on:_ ~65ms P50 creation time; up to 800 sandboxes per node; ~10MB Firecracker memory overhead per sandbox; auto pause / auto resume feature _(as of 2026-12-18)_
- A credential vault keeps tokens outside the sandbox and injects them transparently at the TLS layer. A prompt-injected agent can reach GitHub, Slack or internal APIs but never sees the raw secret.
  - _Relies on:_ Credential vault injects at TLS layer; Per-sandbox egress sidecar enforces FQDN/network policy at L4 and L7, with forward mode to an upstream proxy _(as of 2026-12-18)_
- To manage a flood of AI-written PRs (about 3,700 commits in one three-month period), the project uses AI-assisted review followed by human review of core logic. It also requires an OSEP design proposal for big features and asks contributors to keep PRs under roughly 2,000 lines.
  - _Relies on:_ ~1,000+ commits/month cited by host; ~3,700 commits in a three-month period; PRs encouraged under 2,000 lines; OSEP proposal mechanism _(as of 2026-12-18)_
- Sandbox demand at Alibaba moved from autonomous agents to reinforcement-learning training at scale, and now to 'always on' personal agents. That last shift pushes requirements toward higher density and faster startup.

## Tools, models & APIs mentioned

- **OpenSandbox** 1.3 (framework)
- **Goose** (product)
- **Model Context Protocol (MCP)** (protocol)
- **Firecracker** (other)
- **Docker** (other)
- **Kubernetes** (other)
- **OpenShell** (framework)
- **Claude Code** (product)
- **Codex** (product)

## How this applies to AX / design systems

For AX, the auto-pause/resume pattern implies UI states like 'agent paused awaiting your approval' and resume affordances in approval components. The credential vault suggests trust copy and UI that shows which services an agent can reach without ever displaying secrets. Egress policy and sandbox lifecycle events (created, port exposed, killed) could map to tool-call activity components in an AI component library or a developer portal's agent console. A good experiment is a tool-call timeline component that visualises sandbox lifecycle steps from an MCP log like the Goose demo.

_Relevance 3/5: Useful background on the sandbox and MCP execution layer beneath agentic products, with a few AX-relevant patterns (pause while waiting on a human, secrets never visible to agent), but little direct design guidance._

## Best moments

- [6:18](https://www.youtube.com/watch?v=RJLJ9Uz0x98&t=378s): Why agent workloads differ from CI/microservices: isolation, agent-friendly APIs, egress, portability
- [11:00](https://www.youtube.com/watch?v=RJLJ9Uz0x98&t=660s): Live demo setup: Goose with local shell disabled, only the sandbox MCP server
- [16:47](https://www.youtube.com/watch?v=RJLJ9Uz0x98&t=1007s): Architecture walkthrough of control plane, execd and outbound security
- [19:37](https://www.youtube.com/watch?v=RJLJ9Uz0x98&t=1177s): Fast sandbox benchmarks and auto-pause while waiting on a human
- [21:47](https://www.youtube.com/watch?v=RJLJ9Uz0x98&t=1307s): Credential vault injecting secrets at TLS so the agent never sees them
