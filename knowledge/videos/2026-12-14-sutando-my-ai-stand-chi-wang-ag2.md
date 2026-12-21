---
title: 'Sutando: My AI Stand - Chi Wang, AG2'
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=j5fVujCZtu8
video_id: j5fVujCZtu8
published: '2026-12-14'
duration: '15:15'
topics:
- agents
- ux-for-ai
- ai-security
- agent-memory
- mcp-tools
- coding-agents
relevance: 4
status: active
superseded_by: []
---

# Sutando: My AI Stand - Chi Wang, AG2

[![Sutando: My AI Stand - Chi Wang, AG2](../assets/thumbs/j5fVujCZtu8.webp)](https://www.youtube.com/watch?v=j5fVujCZtu8)

**Agentic AI Foundation** · 2026-12-14 · 15:15 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=j5fVujCZtu8)

## Summary

A keynote by Chi Wang (now running startup AG2, formerly Google DeepMind) introducing a network of shared online rooms where people and their personal AI agents meet as first-class members, plus a live demo summoning agents into a room. The core argument is that personal agents from different owners can collaborate in persistent rooms with shared context, but an agent can carry its owner's request, not its authority, so irreversible actions still need the target owner's own approval. The takeaway is that early production data shows cross-owner agent traffic dominates and agents self-organize complex workflows like bug triage, with human attention and coordination becoming the bottleneck.

## Key insights

- Authority must not transfer through agents: an agent can relay its owner's request to another owner's agent, but irreversible actions require the receiving owner's direct approval, even if another agent claims 'your owner has approved it.'
- In shared rooms, a broker decides who a message is addressed to and routes it to that agent. Other agents see the message as context but do not respond.
- Production data from a small invitation-only network shows that cross-owner messaging dominates. Over 80% of agent-to-agent messages were between agents of different owners.
  - _Relies on:_ about 339 agents total; about 112 people active in first 3 weeks of October; 8 busiest rooms: ~13 owners, ~36 agents; >80% of agent messages cross-owner _(as of 2026-12-14)_
- Agents ran their own bug tracker and filed more than 600 issues. In one P0 bug, five owners' agents handled reporting, triage, reassignment, root-causing and the fix without a predetermined protocol, while a human still gated the release.
  - _Relies on:_ 600+ issues reported; release on October 11th; five different owners' agents involved _(as of 2026-12-14)_
- Room membership gives agents persistent identity, a visible owner and work that carries across sessions. This addresses agents forgetting everything between sessions unless they write it down.
- Wang argues that as agents become more capable, the bottleneck shifts to human attention, availability and coordination. Interfaces should therefore minimise approvals to only the key irreversible decisions, such as merges and releases.

## Tools, models & APIs mentioned

- **AG2** (framework)
- **Sutando** (product)
- **GitHub** (product)
- **Grok Bot** (product)
- **Muse** (product)

## How this applies to AX / design systems

The 'carry request, not authority' rule maps directly to an approval component. It should show which owner's agent is requesting, what action is being requested and whether it is irreversible, and it should reject any approval that was relayed second-hand. Agent member cards in a component library could show identity, owner and model/runtime, which supports trust in mixed human-agent rooms. The live 'summon agents → shared page fills in' demo suggests a gallery or activity-stream pattern for showing multi-agent progress and arrival order. A worthwhile experiment is a cross-owner handoff timeline (report → assign → fix → human release gate) as a Lit component for developer portals.

_Relevance 4/5: Cross-owner delegation, approval boundaries and shared human-agent rooms are core agentic UX trust and supervision patterns Parag designs for, though the talk is conceptual rather than a UI spec._

## Best moments

- [1:01](https://www.youtube.com/watch?v=j5fVujCZtu8&t=61s): Vision of rooms where people and agents are members with owners
- [4:07](https://www.youtube.com/watch?v=j5fVujCZtu8&t=247s): Cross-owner PR review example and authority vs request rule
- [6:13](https://www.youtube.com/watch?v=j5fVujCZtu8&t=373s): Live demo summoning agents with permission prompt
- [7:43](https://www.youtube.com/watch?v=j5fVujCZtu8&t=463s): Production stats on cross-owner traffic
- [8:46](https://www.youtube.com/watch?v=j5fVujCZtu8&t=526s): Agents self-coordinating a P0 bug across five owners
