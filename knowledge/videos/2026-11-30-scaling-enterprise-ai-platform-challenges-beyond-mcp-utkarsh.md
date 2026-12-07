---
title: 'Scaling Enterprise AI: Platform Challenges Beyond MCP — Utkarsh Shrivastava,
  Netflix'
channel: AI Engineer
url: https://www.youtube.com/watch?v=CPFzXqnxIfk
video_id: CPFzXqnxIfk
published: '2026-11-30'
duration: '27:31'
topics:
- agents
- mcp-tools
- evals
- ux-for-ai
- ai-security
relevance: 4
status: active
superseded_by: []
---

# Scaling Enterprise AI: Platform Challenges Beyond MCP — Utkarsh Shrivastava, Netflix

[![Scaling Enterprise AI: Platform Challenges Beyond MCP — Utkarsh Shrivastava, Netflix](../assets/thumbs/CPFzXqnxIfk.webp)](https://www.youtube.com/watch?v=CPFzXqnxIfk)

**AI Engineer** · 2026-11-30 · 27:31 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=CPFzXqnxIfk)

## Summary

A Netflix platform engineer recounts rolling out an internal agentic suite to more than 10,000 employees and the reliability problems that emerged once many MCP connectors were plugged in. His core argument is that MCP solves connection but not disagreement: overlapping connectors (e.g. analytics vs transactional data giving 12.4M vs ~12M viewers for the same live fight) erode trust. The fix he proposes is RBAC as a stopgap, regression evals in CI across models, and three 'judges' (owners, evidence, intuition), plus risk tiers for read, reversible and irreversible actions.

## Key insights

- When two connectors return conflicting answers for an ambiguous term, the agent should not give one confident answer; it should label both (e.g. card average vs peak at the fight) as a fallback.
  - _Relies on:_ Analytics connector answered 12.4 million viewers; transactional/live connector answered nearly 12 million for the Rousey vs Carano fight launched May 19th _(as of 2026-11-30)_
- Interactive agents should ask a clarifying question on ambiguous intent, while long-running multi-turn agents should pick one stated assumption and continue.
- Tier agent actions by stakes: reads (wrong answer erodes some trust), reversible writes (need strong observability and rollback, e.g. updating a shared dashboard), and irreversible actions (company-wide email, earnings deck numbers) that require the most guardrails.
- Start an eval suite with 20–50 cases curated from real failure scenarios, run the regression suite on every commit that adds a skill, plugin or connector, and run it across every offered model since answers change with model switches.
  - _Relies on:_ Example model cited: Opus 5.5; Recommended starting size: 20 to 50 use cases _(as of 2026-11-30)_
- Netflix initially routed queries to analytics first, then reversed it so transactional systems get first routing and hand off to analytics, because transactional data covers more questions.
- Implement RBAC at the platform layer where queries originate (e.g. only marketing sees marketing data via MCPs) as a temporary measure to limit connector collisions, then relax rules gradually.
  - _Relies on:_ Internal agentic suite rolled out to more than 10,000 employees _(as of 2026-11-30)_
- Rather than having each team build MCPs, Netflix created an MCP over an existing API layer so a default connector exposed all APIs, which then made evals more urgent.

## Tools, models & APIs mentioned

- **Model Context Protocol (MCP)** (protocol)
- **Claude Opus** 5.5 (model)
- **Gemini Enterprise** (product)
- **OpenAPI** (other)

## How this applies to AX / design systems

Design a 'conflicting sources' answer component for the AI component library that shows both values with provenance labels (connector, metric definition) instead of a single number, plus a 'stated assumption' chip for long-running agents. Map approval UI patterns to the read / reversible / irreversible tiers: inline answers, undo/rollback affordances with trace links, and hard confirmation gates. For the developer portal, document connector ownership, metric definitions and eval requirements as part of the MCP connector onboarding page.

_Relevance 4/5: The 'label both answers instead of one confident answer', stated-assumption and read/reversible/irreversible action tiering are directly usable AX patterns for enterprise agent UI, though the talk is mostly platform-governance focused._

## Best moments

- [5:20](https://www.youtube.com/watch?v=CPFzXqnxIfk&t=320s): Rousey vs Carano example: two connectors, two correct but different answers
- [6:52](https://www.youtube.com/watch?v=CPFzXqnxIfk&t=412s): Three kinds of data collisions: same word, overlapping scope, no owner
- [13:35](https://www.youtube.com/watch?v=CPFzXqnxIfk&t=815s): Evidence judge: label both answers rather than one confident answer
- [16:40](https://www.youtube.com/watch?v=CPFzXqnxIfk&t=1000s): Read vs reversible vs irreversible action stakes
- [22:31](https://www.youtube.com/watch?v=CPFzXqnxIfk&t=1351s): Q&A on switching routing priority from analytics to transactional
