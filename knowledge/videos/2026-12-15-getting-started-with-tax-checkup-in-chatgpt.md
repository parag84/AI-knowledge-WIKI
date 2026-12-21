---
title: Getting started with Tax Checkup in ChatGPT
channel: OpenAI
url: https://www.youtube.com/watch?v=Vlt3h-Bj8zo
video_id: Vlt3h-Bj8zo
published: '2026-12-15'
duration: '3:03'
topics:
- ux-for-ai
- agent-memory
- mcp-tools
relevance: 3
status: active
superseded_by: []
---

# Getting started with Tax Checkup in ChatGPT

[![Getting started with Tax Checkup in ChatGPT](../assets/thumbs/Vlt3h-Bj8zo.webp)](https://www.youtube.com/watch?v=Vlt3h-Bj8zo)

**OpenAI** · 2026-12-15 · 3:03 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=Vlt3h-Bj8zo)

## Summary

This is a short OpenAI product walkthrough of Tax Checkup, a feature under Finances in ChatGPT that gives U.S. users an early estimate of their 2026 tax refund or amount owed. The demo shows ChatGPT gathering household and income info through questions or an uploaded pay stub, using prior chat memory about a job change to ask for missing data, and surfacing savings suggestions such as extra 401(k) contributions and charitable deductions pulled from connected email. The main takeaway is a pattern of progressive, refinable estimates: start with partial or estimated inputs, then update specific numbers as documents arrive and see exactly what changed.

## Key insights

- Tax Checkup can be launched two ways: through a dedicated navigation entry (Finances > Taxes) or by typing the intent in a new chat, for example asking ChatGPT to run a tax checkup. This pairs structured navigation with an intent-driven entry point to the same flow.
  - _Relies on:_ Path: ChatGPT > Finances > Taxes; Chat entry requires Finances to be enabled; Available to ChatGPT Free, Go, Plus and Pro users in the U.S. _(as of 2026-12-15)_
- ChatGPT uses earlier conversations about a job change to prompt the user for income from the previous employer. This shows cross-session memory being used to find missing inputs in a structured task.
  - _Relies on:_ Memory of prior chat about changing jobs triggers request for prior-employer pay stub _(as of 2026-12-15)_
- The flow accepts estimated values when documents aren't available yet. A 'refine estimate' action then lets the user update only specific fields, and the UI explains which part of the calculation changed.
  - _Relies on:_ Refine estimate action under Finances > Taxes; Example: tax paid was $200 more than estimated, so the refund rose by $200 while total tax owed stayed the same _(as of 2026-12-15)_
- Suggestions are generated from data the user uploaded or connected. A pay stub reveals existing 401(k) contributions, which prompts a suggestion to contribute more, and receipts pulled automatically from email reveal deductible charity donations.
  - _Relies on:_ Example: an extra $1,000 pre-tax 401(k) contribution in the 22% bracket saves about $220; 401(k) contribution must come out of pay by December 31; Up to $2,000 in qualifying cash donations deductible even with the standard deduction (as stated) _(as of 2026-12-15)_
- The estimate is explained transparently as estimated tax compared with tax already paid. If more was paid, the difference is a refund; if less was paid, the user may still owe.

## Tools, models & APIs mentioned

- **ChatGPT Tax Checkup** (product)
- **ChatGPT Finances** (product)

## How this applies to AX / design systems

This is a clean reference for an AX pattern: an intent-driven entry point that sits alongside a nav entry, with a guided intake that accepts estimated values and later lets the user refine individual fields. A component library could model this as an 'estimate card with provenance', marking each value as estimated, extracted from a document or pulled from a connected source. It would also include a 'what changed' diff on refine. The proactive suggestion cards that cite their source, such as the pay stub or email receipts, are worth mocking as a citation and suggestion component for agent UIs.

_Relevance 3/5: It is a consumer finance feature, not a design or dev-portal tool, but it demonstrates concrete agentic UX patterns that Parag can borrow: memory-driven prompting, proactive suggestions, connected-data retrieval and refinable estimates._

## Best moments

- [0:00](https://www.youtube.com/watch?v=Vlt3h-Bj8zo&t=0s): Two entry points: nav path vs. natural-language intent
- [0:30](https://www.youtube.com/watch?v=Vlt3h-Bj8zo&t=30s): Pay stub upload and memory-driven prompt about previous job
- [1:01](https://www.youtube.com/watch?v=Vlt3h-Bj8zo&t=61s): Explaining the estimate and proactive savings suggestions
- [1:32](https://www.youtube.com/watch?v=Vlt3h-Bj8zo&t=92s): Pulling donation receipts from connected email
- [2:03](https://www.youtube.com/watch?v=Vlt3h-Bj8zo&t=123s): Refine estimate flow with explanation of what changed
