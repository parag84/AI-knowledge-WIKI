---
title: Agent Governance Lives in the OS - Alexander Sklar & Roberth Karman, Microsoft
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=QcRXgSNsgb4
video_id: QcRXgSNsgb4
published: '2026-11-26'
duration: '23:22'
topics:
- ai-security
- agents
- mcp-tools
relevance: 3
status: active
superseded_by: []
---

# Agent Governance Lives in the OS - Alexander Sklar & Roberth Karman, Microsoft

[![Agent Governance Lives in the OS - Alexander Sklar & Roberth Karman, Microsoft](../assets/thumbs/QcRXgSNsgb4.webp)](https://www.youtube.com/watch?v=QcRXgSNsgb4)

**Agentic AI Foundation** · 2026-11-26 · 23:22 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=QcRXgSNsgb4)

## Summary

A Microsoft Windows team talk at an Agentic AI Foundation event arguing that agent governance must be enforced by the operating system rather than by prompts, protocols or permission dialogs. The speakers walk through a flow where an admin policy reaches the endpoint, the OS denies an overly broad sandbox request, the agent sees the denial and re-requests a narrower scope, and they introduce MXC (Microsoft Execution Containers), a cross-platform sandbox runtime built on bubblewrap, seatbelt and Windows containers. The takeaway is that agents may choose how they work but not where policy applies, which requires non-spoofable agent+user identity, immutable and non-broadening sandbox permissions, and policy that comes from outside the agent.

## Key insights

- Treat prompt instructions like "don't read my SSH keys" as intent, not enforcement. An admin-set ceiling enforced by the OS at process creation and file, network and process access is what actually blocks the read, even if the agent's chosen workspace accidentally includes the keys.
- The proposed flow is a negotiation loop. The agent requests a sandbox, the OS evaluates it against admin policy and returns a denial with the reason, and the agent retries with a narrower scope (for example, read-only access to Documents) that the OS then approves.
- Agent identity should be the combination of agent type and the human it acts for, such as Claude acting for Robert. It must be non-spoofable and must carry across process boundaries so that policy can differ per agent and per user and actions can be attributed.
  - _Relies on:_ Examples given: Claude, Codex, Copilot _(as of 2026-11-26)_
- Sandbox permissions are fixed for the sandbox's lifetime and can never broaden, and child processes inherit the same restrictions. Needing more authority means going back to the originator to create a new sandbox rather than escalating in place.
- The agent's own process must also be sandboxed, because an agent can read a file directly instead of spawning bash or PowerShell, and policy has to apply regardless of execution route.
  - _Relies on:_ MXC = Microsoft Execution Containers, cross-platform (macOS, Linux, Windows); Backends: bubblewrap (Linux), seatbelt (macOS); Windows offers process container and session container _(as of 2026-11-26)_
- Call to action by role: OS vendors provide the enforcement primitives, AI gateways use them, agent vendors request least scope and adapt to denials, tool vendors declare their minimum required resources up front, and IT admins inventory needs before writing policy.

## Tools, models & APIs mentioned

- **MXC (Microsoft Execution Containers)** (framework)
- **bubblewrap** (other)
- **seatbelt** (other)
- **Claude** (model)
- **Codex** (product)
- **Copilot** (product)
- **Windows** (product)

## How this applies to AX / design systems

The deny-then-narrow loop suggests a tool-call/approval component state for 'blocked by policy' that names the admin rule and shows the narrowed retry. This is distinct from a user-approval prompt, so the component library could separate 'agent asked', 'policy denied' and 'user approved' as different tokens and variants. Delegation identity (agent plus the human it acts for) argues for an attribution badge in activity logs and supervision views. For developer portals, the 'tool vendors declare minimum resources' ask could become a documented manifest field and doc page explaining sandbox scopes.

_Relevance 3/5: This is mainly OS-level security infrastructure, but its deny-then-narrow loop, admin-versus-agent authority split and identity attribution shape how AX should show permissions, denials and supervision to people._

## Best moments

- [2:37](https://www.youtube.com/watch?v=QcRXgSNsgb4&t=157s): Frames governance as three questions: what the agent did, what it was allowed to do, and what it could not do.
- [6:21](https://www.youtube.com/watch?v=QcRXgSNsgb4&t=381s): Walkthrough of the admin policy → OS denial → narrowed sandbox request flow.
- [11:02](https://www.youtube.com/watch?v=QcRXgSNsgb4&t=662s): Agent identity as the agent plus the user it acts for, and why it must be non-spoofable.
- [14:42](https://www.youtube.com/watch?v=QcRXgSNsgb4&t=882s): Introduces MXC and its cross-platform backends.
- [18:20](https://www.youtube.com/watch?v=QcRXgSNsgb4&t=1100s): Role-by-role call to action for OS, gateway, agent and tool vendors and IT admins.
