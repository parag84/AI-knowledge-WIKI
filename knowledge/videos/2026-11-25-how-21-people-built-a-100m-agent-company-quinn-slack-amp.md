---
title: How 21 People Built a $100M+ Agent Company — Quinn Slack, Amp
channel: AI Engineer
url: https://www.youtube.com/watch?v=Xyb1Bn_L2U4
video_id: Xyb1Bn_L2U4
published: '2026-11-25'
duration: '18:01'
topics:
- coding-agents
- startups-product
- agents
- ux-for-ai
- evals
- mcp-tools
relevance: 3
status: active
superseded_by: []
---

# How 21 People Built a $100M+ Agent Company — Quinn Slack, Amp

[![How 21 People Built a $100M+ Agent Company — Quinn Slack, Amp](../assets/thumbs/Xyb1Bn_L2U4.webp)](https://www.youtube.com/watch?v=Xyb1Bn_L2U4)

**AI Engineer** · 2026-11-25 · 18:01 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=Xyb1Bn_L2U4)

## Summary

A conference talk by Quinn Slack, CEO of Amp (spun out of Sourcegraph), on how a 21-person team that couldn't hire for a year organized itself around a coding agent. He describes running everything in agent threads, shipping tiny monitored pushes, having agents prove their work, a closed bug-report loop that fixes issues and proactively emails affected users, and building an in-house CRM instead of Salesforce. The takeaway is that small, high-ownership teams with no PMs and one meeting a week can run 40–50x more efficiently, and he urges listeners to 'get out of the cage' of traditional orgs.

## Key insights

- Amp runs the whole company inside agent threads, including team communication and bug fixing. Threads are shareable, so a teammate can be pulled into a thread when someone is in over their head, which a local laptop-only agent can't support.
  - _Relies on:_ Amp calls agent sessions 'threads'; Amp team uses no Jira/task tracker and no support system _(as of 2026-11-25)_
- Ship many tiny pushes instead of big releases to reduce risk. Add logging first to verify the agent's understanding, let the agent monitor each change for about an hour, and run shadow systems side by side to confirm identical results.
- Ask agents to 'irrefutably prove' their work with checks no human would have the patience for. One example is comparing every rendered frame visually to remove UI jitter on load.
- Instead of iterating one small change at a time and waiting on the agent, have it generate many variants at once. He did this with nine-plus styles of the Amp dictation waveform.
- Amp's bug loop has four steps: an agent fixes the reported bug, the reporter gets an apology email with free credits, logs are searched for everyone else who hit the same error, and those users are proactively notified. Slack says this builds a self-perpetuating feedback cycle.
  - _Relies on:_ Example cited: 17 other affected users; Example apology credit: $10 _(as of 2026-11-25)_
- Once agents use tools directly, many SaaS products lose their value. Amp built its own CRM covering the roughly 2% of Salesforce features it needs plus another ~2% for integrations, rather than adopting Salesforce.
  - _Relies on:_ ~2% + ~2% of Salesforce feature subset _(as of 2026-11-25)_
- Slack claims Amp is profitable, has more than $100M ARR with 21 people, no PMs and one meeting per week, and is 40–50x more efficient than traditional companies on a dollar-in, dollar-out basis.
  - _Relies on:_ 21 people; $100M+ ARR; 40-50x efficiency claim; one meeting per week; could not hire for one year after spin-out _(as of 2026-11-25)_

## Tools, models & APIs mentioned

- **Amp** (product)
- **Claude Code** (product)
- **Codex** (product)
- **Sourcegraph** (product)
- **Salesforce** (product)
- **Jira** (product)

## How this applies to AX / design systems

Shareable agent threads that teammates can join mid-task are a concrete AX pattern worth adding as a 'collaborative thread / handoff' component in an AI component library. The 'agent proves its work' idea maps to verification UI, such as frame-diff or test-evidence panels attached to agent output, which builds supervision and trust. For design systems, having agents generate many variants in parallel suggests a review surface for comparing and selecting variants. The org and CRM content is mostly background.

_Relevance 3/5: Mostly org and business strategy for an agent company, but it has a few concrete agent workflow patterns (shared threads, proof-of-work, parallel variants, dictation) that touch AX and design process._

## Best moments

- [6:59](https://www.youtube.com/watch?v=Xyb1Bn_L2U4&t=419s): Everything happens in the agent: shared threads and no task tracker
- [7:32](https://www.youtube.com/watch?v=Xyb1Bn_L2U4&t=452s): Tiny monitored pushes and shadow systems to reduce risk
- [8:32](https://www.youtube.com/watch?v=Xyb1Bn_L2U4&t=512s): Agents irrefutably proving work, frame comparison, generating many design variants
- [9:35](https://www.youtube.com/watch?v=Xyb1Bn_L2U4&t=575s): Closed bug-report loop that proactively notifies affected users
- [12:09](https://www.youtube.com/watch?v=Xyb1Bn_L2U4&t=729s): Building their own CRM instead of Salesforce and what it means for SaaS
