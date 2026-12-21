---
title: The latest from our biology team
channel: Anthropic
url: https://www.youtube.com/watch?v=mY9lemOtqmU
video_id: mY9lemOtqmU
published: '2026-12-17'
duration: '9:40'
topics:
- agents
- ux-for-ai
- evals
- startups-product
relevance: 3
status: active
superseded_by: []
---

# The latest from our biology team

[![The latest from our biology team](../assets/thumbs/mY9lemOtqmU.webp)](https://www.youtube.com/watch?v=mY9lemOtqmU)

**Anthropic** · 2026-12-17 · 9:40 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=mY9lemOtqmU)

## Summary

An Inside Anthropic podcast update in which producer Larissa Anderson checks in with Anthropic's life sciences team about how Claude agents are now generating scientific leads from public genome databases. Agents run around the clock across public databases and raw sequencing traces, other agents critique and research the leads, and the strongest ones are posted to the team in Slack, rated by Claude on a 1–5 significance scale and refined into 'conjectures'. The main takeaway is that agent output volume (hundreds of high-rated leads a day) has outrun human vetting capacity, so the team has had to build triage, adversarial review, naming and explainer workflows to cope.

## Key insights

- The team moved from mission-scoped agents (e.g. 'look for enzymes in this family') to agents running 24/7 with open-ended exploration across public databases. The result was a daily feed of hundreds of findings.
  - _Relies on:_ Agents run continuously over public genome databases curated by Matt Durant; Hundreds of findings per morning _(as of 2026-12-17)_
- To handle the overload, they added a second layer of agents that 'poke holes' in leads and research them further. Only the top-ranked leads are sent to humans via Slack, which is an adversarial-review filter before human attention.
  - _Relies on:_ Critic/research agents filter leads; Top leads delivered to the team via Slack _(as of 2026-12-17)_
- Claude rates each lead from 1 to 5 on two parallel scales: fundamental-biology significance and tool/medical significance. The higher of the two scores is used. A 4 means a contender for discovery of the year and a 5 means Nobel-level; there are hundreds of 4s and no 5s so far.
  - _Relies on:_ 1–5 scale; Two scales, max taken; Hundreds of 4s, zero 5s _(as of 2026-12-17)_
- The team deliberately named vetted outputs 'conjectures', not discoveries or hypotheses, to signal that each one is well supported but unproven and would be significant if true. This vocabulary calibrates trust in agent outputs.
  - _Relies on:_ Term: conjectures _(as of 2026-12-17)_
- Humans interact with the leads by asking for clarification and pushing back on agent claims. Agents also tag specific scientists they expect to be interested, and a biologist asked Claude for a video explainer, which is what made a confusing finding 'click'.
  - _Relies on:_ Claude tags individuals (e.g. Nick Perry); Claude produced a video explainer on request _(as of 2026-12-17)_
- Claude analyses raw sequencing instrument traces (optical color signals per base), not just called sequences, and infers additional information from them.
  - _Relies on:_ Raw optical traces for A/C/T/G base calls _(as of 2026-12-17)_
- Anthropic plans to publish the conjectures and offer grants to external scientists to test them in the lab.
  - _Relies on:_ Conjectures published on anthropic.com; Grant program for lab validation _(as of 2026-12-17)_

## Tools, models & APIs mentioned

- **Claude** (model)
- **Slack** (product)
- **Google Hangouts** (product)
- **CRISPR** (other)

## How this applies to AX / design systems

This is a strong reference case for an 'agent findings inbox' pattern in AX: an always-on agent feed filtered by critic agents, with each item carrying a significance rating and a confidence-state label (conjecture vs discovery). That suggests concrete components such as a finding card with a dual-axis score badge, a push-back/clarify action, and @-mention routing to the relevant person. It also supports offering 'explain this as a video or diagram' as an on-demand comprehension affordance. The naming lesson applies too: define a status vocabulary in the design system that conveys how well-supported an agent output is.

_Relevance 3/5: This is not about design systems or portals, but it is a concrete real-world case of supervising high-volume autonomous agents, with triage, ranking, push-back and explainer patterns that inform AX design._

## Best moments

- [0:42](https://www.youtube.com/watch?v=mY9lemOtqmU&t=42s): Shift to waking up to a feed of hundreds of agent findings
- [2:15](https://www.youtube.com/watch?v=mY9lemOtqmU&t=135s): Critic agents filter leads, then Slack delivery and human push-back loop
- [2:45](https://www.youtube.com/watch?v=mY9lemOtqmU&t=165s): Why the team calls them 'conjectures' rather than discoveries or hypotheses
- [3:48](https://www.youtube.com/watch?v=mY9lemOtqmU&t=228s): Dual-scale 1–5 significance rating rubric
- [8:28](https://www.youtube.com/watch?v=mY9lemOtqmU&t=508s): Claude tags individuals and makes a video explainer that makes a finding click
