---
title: Why No One Agrees on What Their AI Tokens Cost - Pratyusha Duvvuri, Cisco
channel: AI Engineer
url: https://www.youtube.com/watch?v=KdG9OSOtJOA
video_id: KdG9OSOtJOA
published: '2026-11-09'
duration: '18:57'
topics:
- infra-cost
- ux-for-ai
- startups-product
- evals
relevance: 3
status: active
superseded_by: []
---

# Why No One Agrees on What Their AI Tokens Cost - Pratyusha Duvvuri, Cisco

[![Why No One Agrees on What Their AI Tokens Cost - Pratyusha Duvvuri, Cisco](../assets/thumbs/KdG9OSOtJOA.webp)](https://www.youtube.com/watch?v=KdG9OSOtJOA)

**AI Engineer** · 2026-11-09 · 18:57 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=KdG9OSOtJOA)

## Summary

A talk by Pratyusha Duvvuri (Galileo, now Cisco) on "tokenomics": why roughly 100 surveyed companies define AI token cost differently, and how her team built a cross-provider dashboard for it. She defines tokenomics as "observability and interpretability of token usage and cost", segments users into engineers, engineering managers and finance, and demos a dashboard with org-hierarchy spend rollups, adoption trends, forecasting and a finance-hierarchy view with strict RBAC. The takeaway is that provider dashboards fall short because pricing is custom per contract, bills get reconciled after the fact, and finance ownership differs from the reporting hierarchy, so cost UX has to serve three very different audiences.

## Key insights

- Segment token-cost users into three ICPs with different needs: engineers (model choice, personal budget), engineering managers (team usage, adoption and KPI trends) and finance (budgets, alerts, ROI justification).
  - _Relies on:_ Survey of about 100 companies/customers; Example engineer budget of $10,000/month _(as of 2026-11-09)_
- Choose models by context. An internal use case stayed on a cheaper model scoring 96% on evals rather than switching to a frontier model scoring 99%, while customer-facing agentic work justifies paying for the extra 3%.
  - _Relies on:_ Luna model: 96% evals; GPT-6 Astra: 99% evals _(as of 2026-11-09)_
- Provider pricing is now custom per enterprise contract, such as 3–4 cents per credit or free up to $30 then 10 cents per credit, so cost tooling cannot rely on list prices.
  - _Relies on:_ 4 cents/credit, 3 cents/credit examples; Free until $30 then 10 cents/credit example _(as of 2026-11-09)_
- Single-provider dashboards (OpenAI, Anthropic, GitHub Copilot) are insufficient because spend is spread across providers and bills get reconciled after the fact, for example a $100k bill later revised to $120k. A unified view needs daily-freshness ingestion that can handle these restatements.
  - _Relies on:_ Example reconciliation: 100k revised to 120k; Daily data freshness via provider API keys and org IDs _(as of 2026-11-09)_
- Attribution needs two separate hierarchies, an HR reporting tree (from Workday/ADP) and a finance tree (OPEX/COGS, departments), plus strict RBAC so managers see only their own teams. Onboarding was simplified to a CSV with six fields because customers won't share full HR data.
  - _Relies on:_ Inputs: Workday/ADP hierarchy CSV with six fields, provider API keys and org IDs, finance hierarchy _(as of 2026-11-09)_
- Forecasting was the top stress point for managers and finance, so the dashboard shows a projected-usage band with wide variance. Spend by job family exposed surprises, such as a sales team outspending engineering.
  - _Relies on:_ Dashboard went from first customer call to GA in 10 weeks; Roadmap includes ROI inference tying business outcomes to token usage _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **Galileo Tokenomics dashboard** (product)
- **OpenAI** (api)
- **Anthropic** (api)
- **GitHub Copilot** (product)
- **Codex** (product)
- **GPT-6 Astra** (model)
- **Opus** 5.5 (model)
- **Luna** (model)
- **Workday** (product)
- **Cursor** (product)

## How this applies to AX / design systems

For a developer portal, the three-persona split suggests a usage and cost page with role-based views: personal budget meters for developers, team adoption trends for managers, and fiscal-calendar exports for finance. The forecast band, shown as a 'ghost' graph, is a reusable chart component for honestly showing uncertainty, and it would make a good design-system entry for AI dashboards. An AX experiment would be to surface cost per run and model tier (including thinking level high/medium/low) in agent supervision UI, with budget alerts. Finance-facing views should also show when reconciliation has restated a number.

_Relevance 3/5: This is mainly a cost-observability product talk, but its persona split, forecasting visualization and hierarchy rollup patterns are useful background for developer portal and agent dashboard design._

## Best moments

- [4:02](https://www.youtube.com/watch?v=KdG9OSOtJOA&t=242s): Custom per-customer provider pricing makes tokenomics hard
- [4:41](https://www.youtube.com/watch?v=KdG9OSOtJOA&t=281s): The three ICPs: engineer, eng manager, finance
- [6:43](https://www.youtube.com/watch?v=KdG9OSOtJOA&t=403s): Why provider dashboards aren't enough, including reconciliation
- [11:21](https://www.youtube.com/watch?v=KdG9OSOtJOA&t=681s): Dashboard demo: filters, cost vs adoption, forecasting graph
- [14:35](https://www.youtube.com/watch?v=KdG9OSOtJOA&t=875s): Finance hierarchy view and RBAC
