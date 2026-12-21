---
title: Multiplayer Software Factories — Patrick Debois, Tessl
channel: AI Engineer
url: https://www.youtube.com/watch?v=jff02Et8VvA
video_id: jff02Et8VvA
published: '2026-12-14'
duration: '32:19'
topics:
- coding-agents
- agents
- ux-for-ai
- infra-cost
- evals
- agent-memory
relevance: 4
status: active
superseded_by: []
---

# Multiplayer Software Factories — Patrick Debois, Tessl

[![Multiplayer Software Factories — Patrick Debois, Tessl](../assets/thumbs/jff02Et8VvA.webp)](https://www.youtube.com/watch?v=jff02Et8VvA)

**AI Engineer** · 2026-12-14 · 32:19 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=jff02Et8VvA)

## Summary

Patrick Debois (Tessl) gives a conference talk on 'multiplayer software factories', where many people and their coding agents share one main branch, one CI pipeline and one ticket board. He maps the emerging patterns for the technical side (splitting ownership, freezing agent context, negotiating scope, intent-aware merges, speculative merge queues) and the human side (chat-based intake with agents, options instead of open questions, decision ledgers, risk-tiered automation, factory summaries for non-engineers). The takeaway is that concurrency is the new normal: teams need new infra plus deliberate design for handoffs, risk and factory maintenance, and the job of a 'factory engineer' is emerging.

## Key insights

- When several people run coding agents against one main branch, the costs that get underestimated are CI cost and CI latency. Every merged PR forces the others to rebase and re-test, so the pipeline becomes the new bottleneck and credit spend rises.
- Conflicts can be prevented at planning time by assigning agents explicit ownership at some granularity: directory/domain, file or function. Each agent records a 'claim' on the ticket listing the files it will touch before it starts.
- PR review should check whether the combined intent of concurrent merges still holds, not just whether each PR passes tests. Example: one agent changes total() to return cents while another builds an invoice page assuming dollars; both PRs pass, but the invoice displays wrong values.
- Speculative merge queues test combinations of pending PRs ahead of time, so only the conflicting teams have to do the costly rebase and rebuild. Debois sees this as part of a new infra layer in which Git, PRs and planning boards are being reimagined for agent concurrency.
- When agents need human input they should offer choices (A, B, C or other) rather than open-ended questions. One pattern he cites goes further: instead of a Slack message, the agent opens a fully pre-configured IDE session for the human to pair in, then returns to async mode.
- Decide the level of automation by risk, not only by the likelihood of errors. Risk can be inferred from paths and code owners (e.g. docs/ vs authentication/), with low-risk changes auto-shipped, medium-risk ones canaried and high-risk ones kept with a human. Fully 'dark factories' 'could be suicide' for some businesses.
- Multiplayer factories need a searchable, global decision ledger (who decided what, and why) beyond tickets or local markdown skills. They also need audience-specific digests ('today the factory did this') for engineering, sales and support so people don't fall out of the loop.

## Tools, models & APIs mentioned

- **Tessl** (product)
- **Devin** (product)
- **Git** (other)
- **GitHub** (product)
- **CircleCI** (product)
- **Slack** (product)
- **Notion** (product)
- **Kubernetes** (framework)
- **Subversion** (other)
- **Model Context Protocol (MCP)** (protocol)

## How this applies to AX / design systems

For an AI component library, this argues for a few new components. One is an 'agent question' component that always renders structured options plus an 'other' field. Another is a risk-tier badge with approval gating driven by the touched paths or code owners. A third is a 'claim/ownership' chip showing which files an agent has locked. A decision-ledger view and audience-specific digest cards (engineering, sales, support) are worth prototyping as AX patterns for supervising many agents. For developer portals, documenting the escalation handoff from async agent to live IDE pairing, and showing the combined intent of concurrent changes, would make a concrete experiment.

_Relevance 4/5: It isn't about UI components, but it names concrete agentic UX patterns that map directly onto AX design work: options over open questions, escalation into a pre-configured IDE, decision ledgers, risk tiers and digest summaries._

## Best moments

- [4:19](https://www.youtube.com/watch?v=jff02Et8VvA&t=259s): Agent incidents and factory maintenance as new ticket types
- [10:32](https://www.youtube.com/watch?v=jff02Et8VvA&t=632s): Dollars-vs-cents example of intent conflict across valid PRs
- [12:05](https://www.youtube.com/watch?v=jff02Et8VvA&t=725s): Speculative merge queues and the new infra layer
- [16:16](https://www.youtube.com/watch?v=jff02Et8VvA&t=976s): Agent opens a pre-configured IDE for human help; options over open questions
- [18:51](https://www.youtube.com/watch?v=jff02Et8VvA&t=1131s): Risk-tiered automation, canaries and critique of the dark factory
