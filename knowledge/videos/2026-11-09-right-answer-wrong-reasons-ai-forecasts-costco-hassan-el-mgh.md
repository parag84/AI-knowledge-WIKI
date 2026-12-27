---
title: 'Right Answer, Wrong Reasons: AI Forecasts Costco - Hassan El Mghari & Omar
  El Mghari, Together AI'
channel: AI Engineer
url: https://www.youtube.com/watch?v=dznCt8xPW7o
video_id: dznCt8xPW7o
published: '2026-11-09'
duration: '15:25'
topics:
- agents
- evals
- ux-for-ai
- model-releases
- mcp-tools
- infra-cost
relevance: 3
status: active
superseded_by: []
---

# Right Answer, Wrong Reasons: AI Forecasts Costco - Hassan El Mghari & Omar El Mghari, Together AI

[![Right Answer, Wrong Reasons: AI Forecasts Costco - Hassan El Mghari & Omar El Mghari, Together AI](../assets/thumbs/dznCt8xPW7o.webp)](https://www.youtube.com/watch?v=dznCt8xPW7o)

**AI Engineer** · 2026-11-09 · 15:25 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=dznCt8xPW7o)

## Summary

A father-son talk from Together AI's Hassan El Mghari and former CFO/auditor Omar El Mghari testing whether an open model can forecast Costco's profit impact from its 2024 membership fee increase using only pre-announcement public filings. They turned 214 filings into ~3,000 timestamped facts, had GPT-OSS-120B write the financial model as structured JSON formulas plus assumptions, ran 16 parallel attempts with automated checks and error feedback, and got a forecast within 4.4% of actuals. An audit of the assumptions revealed two errors that canceled out (correcting one pushed error to 28%), so the lesson is to put a subject-matter expert in the loop and codify their checks.

## Key insights

- For forecasting tasks, use a model whose training cutoff predates the event; newer open models already knew Costco raised fees, so the authors switched to older models to avoid leakage.
  - _Relies on:_ GLM-5.3 and Chimera-3 already knew about the July 2024 Costco fee increase; GPT-OSS-120B and Llama-3.3 70B did not; Costco raised standard tier $60→$65 and executive $120→$130 in July 2024, first since 2017 _(as of 2026-11-09)_
- Have the model emit structured data (formulas as JSON with operands like 'ratable' over a 52-week term) rather than doing arithmetic, so the resulting model is deterministic and runs in ~10 ms.
  - _Relies on:_ 214 Costco filings converted into ~3,000 timestamped facts filtered by cutoff date; 14 model-written formulas plus assumptions, exported as an Excel spreadsheet; Built financial model runs in about 10 milliseconds _(as of 2026-11-09)_
- Instead of endlessly tuning one prompt, run many cheap parallel attempts with structural checks (no self-referencing formulas, fee increase must raise revenue), feed errors back up to two times, and keep only passing runs.
  - _Relies on:_ 16 parallel GPT-OSS-120B runs cost $0.19 total; 5 of 16 runs passed checks; Errors fed back to the model up to 2 times _(as of 2026-11-09)_
- A right-looking aggregate metric can hide wrong reasoning: the 4.4% average error came from overstating the member base (applying the increase internationally) and understating executive share (made-up 15% vs disclosed 45%).
  - _Relies on:_ Average error 4.4%, per-build range 0.7%–5.2%; Predicted profit increase $560M over 2 years; Executive share assumption 15% with AI-drawn bounds 5–30%; filings disclosed 45%; Runs ranged $0.5B to $6B in fee increase vs recalculated actual ~$450M _(as of 2026-11-09)_
- Auditor trick for detecting canceling errors: fix one suspect assumption and see if accuracy gets worse; correcting executive share to 45% raised the error to 28%.
  - _Relies on:_ Error rose to 28% after correcting one assumption _(as of 2026-11-09)_
- Map agent validation onto the audit 'three lines of defense': engineering checks (management controls), domain-expert checks (internal audit) that can be codified, and independent human judgment (external audit).

## Tools, models & APIs mentioned

- **GPT-OSS-120B** 120B (model)
- **Llama** 3.3 70B (model)
- **GLM** 5.3 (model)
- **Chimera** 3 (model)
- **Together AI** (product)
- **Excel** (product)

## How this applies to AX / design systems

The key AX pattern is surfacing an agent's assumptions with their citations and provenance so an expert can audit them; an 'assumptions panel' component that flags values lacking a numeric source (like the uncited 15%) would have caught the error. Design review/approval UI should let experts edit an assumption and immediately see output sensitivity, mirroring the 'fix one and see if it gets worse' trick. For developer portals, the structured-formula-over-free-math approach is a good doc example of making agent output inspectable.

_Relevance 3/5: Strong human-in-the-loop and assumption-auditing lessons for agent design, but it is a financial forecasting case study with no direct UI, design system or portal content._

## Best moments

- [4:16](https://www.youtube.com/watch?v=dznCt8xPW7o&t=256s): Choosing models whose training cutoff predates the event
- [5:44](https://www.youtube.com/watch?v=dznCt8xPW7o&t=344s): Model writes formulas as structured JSON instead of doing math
- [7:17](https://www.youtube.com/watch?v=dznCt8xPW7o&t=437s): Checks, error feedback and 16 parallel runs for 19 cents
- [9:53](https://www.youtube.com/watch?v=dznCt8xPW7o&t=593s): Auditor reviews assumptions and finds made-up executive share
- [12:57](https://www.youtube.com/watch?v=dznCt8xPW7o&t=777s): Canceling-errors trick and three lines of defense
