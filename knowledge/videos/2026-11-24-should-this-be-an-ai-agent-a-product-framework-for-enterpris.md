---
title: Should This Be an AI Agent? A Product Framework for Enterprise Adoption - Takeshwari
  Kamal, Uber
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=O7czSnUtZ14
video_id: O7czSnUtZ14
published: '2026-11-24'
duration: '28:12'
topics:
- agents
- ux-for-ai
- evals
- startups-product
- infra-cost
- ai-security
- model-releases
relevance: 4
status: active
superseded_by: []
---

# Should This Be an AI Agent? A Product Framework for Enterprise Adoption - Takeshwari Kamal, Uber

[![Should This Be an AI Agent? A Product Framework for Enterprise Adoption - Takeshwari Kamal, Uber](../assets/thumbs/O7czSnUtZ14.webp)](https://www.youtube.com/watch?v=O7czSnUtZ14)

**Agentic AI Foundation** · 2026-11-24 · 28:12 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=O7czSnUtZ14)

## Summary

A product-focused talk from an Uber PM (ex-Google/DeepMind) at an agent conference presenting a framework for deciding whether a workflow should be an AI agent at all, worked through a missing-package customer support case study. She distinguishes rule-based automation, fixed workflows with LLM steps, and agents, then walks through scoping permissions (read, decide within a time/call budget, draft, refund, touch other customers), cost per case, latency, model hosting trade-offs, and staged rollout via shadow mode and precision gates. The main takeaway is to start narrow, keep humans in tandem in shadow mode, measure agreement precision before expanding autonomy, and limit the agent's blast radius on financially impactful actions.

## Key insights

- Before building an agent, classify the problem into three modes: automation (rules decide every step), fixed workflow (recorded steps, optionally with an LLM call per step), or agent (model chooses next action); the speaker claims most enterprise customer problems she has seen are solvable with a simple workflow.
- Scope agent permissions per action as an explicit allow/deny list: read case records (yes), choose next step (yes, within a time and call budget), draft recommendation (yes), issue refund or replacement (hard block, human decides), touch other customers (no).
  - _Relies on:_ Example: missing-package support case for an online shopper _(as of 2026-11-24)_
- Launch in shadow mode where the agent gives recommendations to a human support rep, and measure how often the rep accepts the agent's action as a precision metric before granting autonomy.
- Gate progression from shadow to assisted pilot to production on a precision threshold of roughly 80–90% for cases that touch customers or carry financial impact, and roll back if customer sentiment degrades.
  - _Relies on:_ Recommended precision threshold: 80–90% for customer-facing, financially impactful actions _(as of 2026-11-24)_
- Illustrative cost model per case: human-handled ~$5, AI investigates plus human decides ~$1.60, agent acting alone ~0.8 cents, so high-volume businesses benefit most from autonomy once quality is proven.
  - _Relies on:_ Human rep ~$10/hour reviewing ~50 cases; Human case ~$5; AI investigation + human decision ~$1.60; Agent alone ~0.8 cents _(as of 2026-11-24)_
- Relying on provider APIs means model version changes can silently degrade performance for users; self-hosted or fine-tuned open-source models give version control and lower cost for simple checks like delivery verification.
  - _Relies on:_ Providers mentioned: Gemini API, OpenAI APIs; rate limits a concern at scale _(as of 2026-11-24)_
- Evaluate readiness with offline tests, human review, LLM-as-judge on intermediate steps and final resolution, and production traces reviewed periodically for policy adherence.

## Tools, models & APIs mentioned

- **Model Context Protocol (MCP)** (protocol)
- **Claude Skills** (product)
- **Gemini API** (api)
- **OpenAI API** (api)

## How this applies to AX / design systems

The permission list (read / decide within budget / draft / refund blocked / touch others denied) is a ready spec for an agent permission-scope component and an approval card in the AI component library, where blocked actions render as human-confirm steps. Shadow mode suggests a 'recommendation with accept/modify/reject' pattern for the operator UI, with acceptance rate surfaced as a trust metric. The staged autonomy gates (shadow → assisted → prod) could become an 'autonomy level' token or status badge in the design system, and the decision framework could be a developer-portal doc page: 'Should this be an agent?'

_Relevance 4/5: The permission matrix, shadow-mode recommendation pattern and staged autonomy gates map directly onto how Parag designs delegation, supervision and approval UI in agentic experiences, though the talk is PM-oriented rather than design-specific._

## Best moments

- [4:05](https://www.youtube.com/watch?v=O7czSnUtZ14&t=245s): Automation vs fixed workflow vs agent distinction
- [10:26](https://www.youtube.com/watch?v=O7czSnUtZ14&t=626s): Blast radius: time/call budget and shadow-mode recommendations
- [15:08](https://www.youtube.com/watch?v=O7czSnUtZ14&t=908s): Per-case cost comparison of human vs assisted vs autonomous
- [19:45](https://www.youtube.com/watch?v=O7czSnUtZ14&t=1185s): LLM-as-judge and shadow mode as underrated rollout method
- [21:54](https://www.youtube.com/watch?v=O7czSnUtZ14&t=1314s): 80–90% precision gate for customer-touching actions
