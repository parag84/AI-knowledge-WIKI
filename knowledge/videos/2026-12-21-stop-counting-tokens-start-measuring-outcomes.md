---
title: Stop Counting Tokens. Start Measuring Outcomes
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=RAUrxkxI_Qw
video_id: RAUrxkxI_Qw
published: '2026-12-21'
duration: '5:03'
topics:
- infra-cost
- agents
- startups-product
relevance: 2
status: active
superseded_by: []
---

# Stop Counting Tokens. Start Measuring Outcomes

[![Stop Counting Tokens. Start Measuring Outcomes](../assets/thumbs/RAUrxkxI_Qw.webp)](https://www.youtube.com/watch?v=RAUrxkxI_Qw)

**Agentic AI Foundation** · 2026-12-21 · 5:03 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=RAUrxkxI_Qw)

## Summary

A five-minute keynote by J.R. Storment of the Tokenomics Foundation (Linux Foundation) introducing 'tokenomics' as the discipline of AI economics, from energy and chips through consumption to business value. He argues that token counts and even cost per token are the wrong metrics: cost per task, cost per outcome and ultimately business value against total cost of AI (compute, storage, licensing, labor) are what matter. The takeaway is that teams can see their AI spend but cannot show its value to the CFO, and the community is building open practices (caching, 'Big T', model routing, value frameworks) to close that gap.

## Key insights

- Stop measuring tokens or cost per token. Prefer cost per task, then cost per outcome, and ultimately business value relative to the total cost of AI.
- Total cost of an agentic stack goes beyond model calls. It includes idle compute, storage, network, data, software licensing, and the labor needed to manage agents, including effects on hiring and staffing plans.
- The Foundation's first 'State of Tokenomics' survey found that many respondents felt confident about visibility into AI spend, but very few could demonstrate value to the CFO who signs off on the budget.
  - _Relies on:_ State of Tokenomics survey, run the month before the talk; Published at tokenomics.com _(as of 2026-12-21)_
- Business value should be reported in terms executives recognize: revenue, cost avoidance, capacity gain, labor augmentation and speed to market. Counts of agents, PRs or lines of code do not qualify.
- The levers on the consumption layer include KV cache handling, prompt engineering, model selection and routing via gateways, demand forecasting, and the cost of the agent harness itself. The community is also developing 'Big T', a Big-O-style notation for token complexity.
  - _Relies on:_ Big T: proposed Big-O analogue for tokens _(as of 2026-12-21)_
- The speaker warns that AI risks repeating cloud repatriation, where perceived runaway cost leads to pullback, unless outcome value is made visible early.

## Tools, models & APIs mentioned

- **Tokenomics Foundation** (other)
- **Big T** (other)
- **Linux Foundation** (other)

## How this applies to AX / design systems

The applicability is indirect. The talk's framing suggests agent supervision UIs could show cost per task or outcome rather than raw token counts, for example a run summary card pairing spend with the outcome achieved. In developer portals, usage dashboards and pricing docs could be reframed around cost per outcome and value metrics. It could also be worth adding a 'cost/value' slot to approval and tool-call components in an AI component library, so delegated spend is visible before users confirm.

_Relevance 2/5: Mostly FinOps-style AI economics framing with only indirect implications for agentic UX, such as surfacing cost and value to users delegating to agents._

## Best moments

- [1:02](https://www.youtube.com/watch?v=RAUrxkxI_Qw&t=62s): States the first rule of tokenomics: don't count tokens, measure cost per outcome.
- [1:35](https://www.youtube.com/watch?v=RAUrxkxI_Qw&t=95s): Breaks down the full agentic stack cost, including idle compute, licensing and labor.
- [3:37](https://www.youtube.com/watch?v=RAUrxkxI_Qw&t=217s): Survey finding on the gap between spend visibility and showing value to the CFO.
- [4:07](https://www.youtube.com/watch?v=RAUrxkxI_Qw&t=247s): Covers Big T, routing work, and the business value metrics list.
