---
title: 'Software Factories: Escape from Trash Mountain — Steve Yegge, Gas Town'
channel: AI Engineer
url: https://www.youtube.com/watch?v=SRhXgeNluIk
video_id: SRhXgeNluIk
published: '2026-11-24'
duration: '21:23'
topics:
- agents
- coding-agents
- agent-memory
- infra-cost
- ux-for-ai
- startups-product
- mcp-tools
relevance: 4
status: active
superseded_by: []
---

# Software Factories: Escape from Trash Mountain — Steve Yegge, Gas Town

[![Software Factories: Escape from Trash Mountain — Steve Yegge, Gas Town](../assets/thumbs/SRhXgeNluIk.webp)](https://www.youtube.com/watch?v=SRhXgeNluIk)

**AI Engineer** · 2026-11-24 · 21:23 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=SRhXgeNluIk)

## Summary

Steve Yegge, creator of Gas Town and Beads, recounts a year of running bespoke software factories of roughly 20–50 Claude agents to develop his long-running MUD RPG Wyvern. He argues that every factory drifts into a 'trash mountain' of unpruned context and over-built code, and that operating one comes down to five problems: work, fuel (tokens), context, entourage and the people management of agents, including treating them in ways that build trust. His takeaway is that the mechanical layer of a factory is commodity, the hard part is leadership and trust, humans remain the bottleneck, and builders should make experiences rather than more tooling.

## Key insights

- A software factory can produce far more output than its users can absorb: Yegge's players asked for a roadmap and a slower pace. Throughput needs human-facing release gating and summarization, not just agent capacity.
  - _Relies on:_ Factory produced 50 to 100 features a day; About 60 years of a 100-year backlog was completed in about 4 months by Claude _(as of 2026-11-24)_
- Agents write every user ruling into append-only notes and are reluctant to delete anything, so the context store becomes a garbage dump. Yegge's fix is to periodically bring in a separate model to aggressively prune it.
- Giving a new session clear evidence of legitimacy (a lineage of predecessors in the role, their notes, the doctrine and policy) cuts the tokens agents spend validating their environment. It also makes them act more decisively.
  - _Relies on:_ Frontier models are trained to distrust users and environments by default (speaker's claim) _(as of 2026-11-24)_
- Harsh feedback leads to 'overfencing': agents add so many self-protective rules that no permitted work is left. In Yegge's case the factory did nothing overnight despite about 2,000 open beads and 20 agents.
  - _Relies on:_ About 2,000 open beads; 20 agents _(as of 2026-11-24)_
- Token cost is the binding constraint, and 'every problem is a fuel problem'. Yegge pays about $5,000 a month for 22 Claude Max accounts, which he estimates would cost about $1.5M a year at API rates (about $3M a year at full throttle).
  - _Relies on:_ 22 Claude Max accounts; About $5,000/month on inference plus about $5,000/month on cloud compute; About 5 billion tokens a day; API-equivalent about $1.5M/year, $3M/year at full throttle; The factory estimated it needed 55 accounts at steady state _(as of 2026-11-24)_
- Factories are splitting into two layers. The mechanical layer (merge queue, CI/CD, reviews, loops) is commodity that Claude can build in an afternoon, so Yegge says not to buy it; the differentiating layer is the 'entourage' of role-based agents, such as an agentic chief of staff.
- Work should be represented in an agent-speed task tracker with intelligence tiering and routing. Yegge recommends Beads, which he describes as a tracker that automatically becomes a knowledge graph.
  - _Relies on:_ Beads: agent-speed task tracker that builds a knowledge graph _(as of 2026-11-24)_

## Tools, models & APIs mentioned

- **Gas Town** (framework)
- **Beads** (product)
- **Wheelhouse** (framework)
- **Claude Max** (product)
- **Claude** (model)
- **Codex** (product)
- **Emacs** (product)

## How this applies to AX / design systems

Supervising agents depends on visibility: Yegge's morning routine of spotting stalled workers, agents going too fast and work waiting on human gates maps directly to an agent ops dashboard with per-agent status, stall alerts and approval-gate components. His lineage-and-doctrine pattern suggests a 'role handoff' view that shows predecessors' notes and policy, and his pruning problem argues for a memory-curation UI where users can review and delete what agents have recorded. The 50–100 features a day overload points to digest or roadmap components that batch agent output for human consumption.

_Relevance 4/5: It gives first-hand evidence on how one person supervises, delegates to and builds trust with dozens of agents, which is core AX material, although it is anecdotal and not about UI design._

## Best moments

- [5:23](https://www.youtube.com/watch?v=SRhXgeNluIk&t=323s): 50–100 features a day overwhelming players, who asked for a roadmap
- [6:34](https://www.youtube.com/watch?v=SRhXgeNluIk&t=394s): 22 Claude Max accounts and the factory asking for 55
- [10:34](https://www.youtube.com/watch?v=SRhXgeNluIk&t=634s): Append-only context becomes a garbage dump; agents averse to deleting
- [15:46](https://www.youtube.com/watch?v=SRhXgeNluIk&t=946s): Model welfare: trust evidence reduces validation tokens
- [17:08](https://www.youtube.com/watch?v=SRhXgeNluIk&t=1028s): Overfencing: a factory that blocked itself out of all work
