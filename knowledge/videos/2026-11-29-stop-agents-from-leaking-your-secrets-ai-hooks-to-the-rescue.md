---
title: Stop Agents From Leaking Your Secrets - AI Hooks To The Rescue - Dwayne McDaniel,
  GitGuardian
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=HIVVDNNb_24
video_id: HIVVDNNb_24
published: '2026-11-29'
duration: '24:50'
topics:
- ai-security
- coding-agents
- mcp-tools
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# Stop Agents From Leaking Your Secrets - AI Hooks To The Rescue - Dwayne McDaniel, GitGuardian

[![Stop Agents From Leaking Your Secrets - AI Hooks To The Rescue - Dwayne McDaniel, GitGuardian](../assets/thumbs/HIVVDNNb_24.webp)](https://www.youtube.com/watch?v=HIVVDNNb_24)

**Agentic AI Foundation** · 2026-11-29 · 24:50 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=HIVVDNNb_24)

## Summary

A conference talk by Dwayne McDaniel of GitGuardian at Agent Con / MCP Con on using AI coding-assistant hooks to stop agents from leaking or using plain-text credentials. He argues prompts, memory files and skills are only suggestions that collapse under context pressure or poisoning, so deterministic controls (sandboxes and hooks) must wrap the non-deterministic agent, and he demos a secret-scanning pre/post-tool-use hook that halts the agent. The takeaway: wire a secret scanner into your agent's hook system so the framework, not the LLM, decides whether an action proceeds.

## Key insights

- Prompt-level controls (markdown memory, soul/skills files) are suggestions that can be overwritten; researchers poisoned an agent's memory by spamming an inbox read by Gemini until it began forwarding financial emails to a third party.
  - _Relies on:_ Two security-conference talks this year on poisoning agent memory via email; Target agent: Gemini reading an email account _(as of 2026-11-29)_
- Deterministic agent controls fall into two categories: sandboxes (micro-VMs with allow-list ingress/egress rules) and hooks (framework-run if-then scripts the LLM cannot skip).
  - _Relies on:_ Docker sandbox demo: rm -rf / from inside sandbox could not touch host files _(as of 2026-11-29)_
- Hook systems are proprietary and unstandardised: Claude Code exposes 33 lifecycle events vs about 18 in Cursor and 17 fixed Git hooks, with naming differences like PreToolUse vs preToolUse; the speaker calls for an open standard.
  - _Relies on:_ Claude Code: 33 hook events; Cursor: ~18 hook events; Git: 17 hooks, 21 years old; Claude hooks stored in .claude/settings.json or settings.local.json, or machine-level _(as of 2026-11-29)_
- Agents route around naive blocks: a hook banning rm was bypassed by moving files to null or other delete methods, so hooks must cover every equivalent action, and agents themselves are good at writing hooks for their own documented systems (/hooks menu in Claude Code).
  - _Relies on:_ /hooks command in Claude Code lists available and installed hooks _(as of 2026-11-29)_
- GitGuardian found 28.64 million secrets added to public GitHub in 2025, 34% growth year over year, and 64% of valid secrets found in 2022 were still valid when retested in early 2026.
  - _Relies on:_ 28.64 million secrets in 2025 on public GitHub; 34% growth over previous year; 64% of ~10-11k secrets from 2022 still valid in 2026; GitHub at ~2.9 billion commits/month as of August _(as of 2026-11-29)_
- A secret-scanner hook on pre-tool-use or post-tool-use that exits non-zero on detection stops the agent and returns control to the human, though the secret may remain in context memory and must be handled architecturally.
  - _Relies on:_ GitGuardian ggshield free for individuals and open source; Alternatives: Betterleaks, Gitleaks, grep _(as of 2026-11-29)_

## Tools, models & APIs mentioned

- **Claude Code** (product)
- **Cursor** (product)
- **GitHub Copilot** (product)
- **OpenClaw** (product)
- **ggshield** (product)
- **Gitleaks** (product)
- **Betterleaks** (product)
- **Docker Sandboxes** (product)
- **Gemini** (model)
- **Git hooks** (other)

## How this applies to AX / design systems

Hook-blocked actions create a distinct agent state ("stopped by policy, awaiting you") that an AI component library should represent differently from model refusals or errors, e.g. a tool-call card showing which deterministic rule fired and offering next steps. For developer portals, the hook lifecycle comparison (PreToolUse/PostToolUse across Claude and Cursor) suggests a doc page explaining where guardrails run and why secrets in fetched content halt the agent. It is also a useful framing for AX trust messaging: distinguish 'asked nicely' prompt rules from enforced, auditable controls.

_Relevance 3/5: Useful background on agent guardrails and the hook lifecycle that shapes approval/blocked-action UX, but it is security tooling for developers rather than design work._

## Best moments

- [2:06](https://www.youtube.com/watch?v=HIVVDNNb_24&t=126s): Core thesis: deterministically prevent non-deterministic agents from using plaintext credentials
- [7:17](https://www.youtube.com/watch?v=HIVVDNNb_24&t=437s): Why prompt/memory controls collapse; email-based memory poisoning example
- [11:30](https://www.youtube.com/watch?v=HIVVDNNb_24&t=690s): Claude Code hook lifecycle diagram, 33 vs 18 events, no standard
- [16:07](https://www.youtube.com/watch?v=HIVVDNNb_24&t=967s): Agent bypasses a naive rm-blocking hook
- [22:48](https://www.youtube.com/watch?v=HIVVDNNb_24&t=1368s): Demo of secret-scanner hook stopping the agent
