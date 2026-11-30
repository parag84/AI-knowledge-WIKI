---
title: Are We Ready? Dexter Horthy, Allie Howe, Andrew Becherer & Scott Johnston
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=gEiM4HBtPAU
video_id: gEiM4HBtPAU
published: '2026-11-26'
duration: '26:12'
topics:
- ux-for-ai
- ai-security
- mcp-tools
- agents
- infra-cost
relevance: 4
status: active
superseded_by: []
---

# Are We Ready? Dexter Horthy, Allie Howe, Andrew Becherer & Scott Johnston

[![Are We Ready? Dexter Horthy, Allie Howe, Andrew Becherer & Scott Johnston](../assets/thumbs/gEiM4HBtPAU.webp)](https://www.youtube.com/watch?v=gEiM4HBtPAU)

**Agentic AI Foundation** · 2026-11-26 · 26:12 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=gEiM4HBtPAU)

## Summary

A panel debate from the Agentic AI Foundation (moderated by Allie Howe of Keycard, with Dex Horthy, Andrew Becherer of Socket, Scott Johnston of Fly.io and a Keycard colleague) on whether we are ready, security-wise, for a headless future where agents call APIs and MCP servers directly. Panelists argue the UI won't disappear but will shift from driving actions to verifying agent behavior, while security must move to per-task runtime authorization, blast-radius containment, revocation and accountability via consent. The takeaway is that we are 'as ready as we'll ever be': the last indispensable UI is a well-timed, comprehensible consent point where a human takes ownership, designed to avoid consent fatigue and policy sprawl.

## Key insights

- In a headless world UI shifts from making decisions to verifying them: humans will need reports or verification views showing whether the agent did what it was supposed to, and visual representations beat text for helping humans understand high-stakes outcomes like PRs or bulk operations.
- Some MCP providers deliberately omit destructive operations; Sentry's MCP server was cited as leaving out project deletion so users must go to the UI, a pattern of keeping irreversible actions behind human-facing UI.
  - _Relies on:_ David Cramer (Sentry) said Sentry's MCP intentionally excludes delete-project _(as of 2026-11-26)_
- Design for failure, not just permissions: constrain the problem scope and contain the blast radius (e.g., read-only vs read-write), and ensure you can observe and revoke an agent's access. The CISO frames readiness as: can I fire the agent, do I know what it's doing, who owns the outcome, can I stop it.
  - _Relies on:_ Agent Baseline (agent-baseline.org) open-source reference architecture lists six outcomes, two being constrain an agent and respond/revoke access _(as of 2026-11-26)_
- Consent screens need calibration: too many cause fatigue (likened to Windows Vista UAC prompts) and approvals become meaningless, while having users set the destination (like pilots entering autopilot destinations) increases trust through a sense of ownership.
- Human-curated agent policies degrade into unreadable sprawl (10 policies become 300), so one proposed alternative is a supervisory 'guardian' agent enforcing a natural-language security posture continuously, though others question how many layers of agents-watching-agents before a human must step in.
  - _Relies on:_ Royal Hansen (Google) cited as predicting agents watching agents _(as of 2026-11-26)_
- Accountability may be the lasting reason for UI: a human-facing step that says 'it is by my authority' creates legal ownership, but rich observability logs in agent software factories may also become a liability under regimes like the EU AI Act.
  - _Relies on:_ EU AI Act mentioned _(as of 2026-11-26)_
- Bot traffic now dominates parts of the web, framing the headless shift as already underway.
  - _Relies on:_ Vercel reported about 58% of its network traffic is bot-originated _(as of 2026-11-26)_

## Tools, models & APIs mentioned

- **Model Context Protocol** (protocol)
- **Sentry MCP server** (product)
- **Codex** (product)
- **Agent Baseline** (framework)
- **Vercel** (product)
- **Terraform** (product)

## How this applies to AX / design systems

Use this as framing for an AX approval/consent component family: tiered approval cards that only interrupt for irreversible or high-blast-radius actions, with plain-language summaries of what's being authorized to fight consent fatigue. Add a 'verification report' or post-run review pattern (what the agent did, diffs, revoke/stop controls) to the AI component library alongside tool-call UI. For developer portals, document MCP tool scopes, destructive-operation exclusions and revocation flows visibly, and consider a readable policy-review view that summarizes accumulated agent permissions.

_Relevance 4/5: Directly addresses what UI remains in agentic systems (verification surfaces, consent screens, approval fatigue, policy readability), which is core AX design territory, though it's a debate rather than concrete patterns._

## Best moments

- [2:35](https://www.youtube.com/watch?v=gEiM4HBtPAU&t=155s): UI moves to verifying agent behavior rather than driving it
- [6:07](https://www.youtube.com/watch?v=gEiM4HBtPAU&t=367s): CISO's 'can I fire/stop the agent' readiness checklist
- [17:16](https://www.youtube.com/watch?v=gEiM4HBtPAU&t=1036s): Consent fatigue and the autopilot destination-entry trust analogy
- [19:39](https://www.youtube.com/watch?v=gEiM4HBtPAU&t=1179s): Policy sprawl: 10 policies become 300 unreadable ones
- [20:11](https://www.youtube.com/watch?v=gEiM4HBtPAU&t=1211s): UI as the accountability point where a human takes authority
