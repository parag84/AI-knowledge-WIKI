---
title: An Agent That Fixes Its Own Mistakes - Saloni Gandhi & Ziwei Guo, LinkedIn
channel: AI Engineer
url: https://www.youtube.com/watch?v=yH7_SIIgI-Y
video_id: yH7_SIIgI-Y
published: '2026-11-10'
duration: '38:50'
topics:
- evals
- agents
- agent-memory
- ux-for-ai
relevance: 3
status: active
superseded_by: []
---

# An Agent That Fixes Its Own Mistakes - Saloni Gandhi & Ziwei Guo, LinkedIn

[![An Agent That Fixes Its Own Mistakes - Saloni Gandhi & Ziwei Guo, LinkedIn](../assets/thumbs/yH7_SIIgI-Y.webp)](https://www.youtube.com/watch?v=yH7_SIIgI-Y)

**AI Engineer** · 2026-11-10 · 38:50 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=yH7_SIIgI-Y)

## Summary

LinkedIn engineers present a recursive self-improvement (RSI) loop for their user understanding agent, which synthesizes member profile, search and preference data into structured career 'memory' fields with confidence, citations and reasoning. The seven-step loop runs the agent, scores traces with an LLM judge (L1), clusters failures and diagnoses root causes with a reflection judge (L2), proposes prompt edits via GEPA, validates them and promotes winners to production with human review. The main lesson is that evaluator and rubric quality is the bottleneck: human annotation exposed judge misalignment and misattributed root causes, and fixing rubrics improved alignment more than tuning the optimizer.

## Key insights

- Treat agent self-improvement as a ladder of increasing scope: prompt updates first, then structured context, then automatic workflow design, then harness code, and finally the optimizer code itself. LinkedIn is currently working only at the prompt level.
  - _Relies on:_ Base LLM optimization is out of scope; harness optimization only; Current active focus: prompt optimization _(as of 2026-11-10)_
- Root-cause reflection works as four sub-steps: cluster failing rows by dimension with no LLM, have an L2 judge assign a root cause and tag to each row, merge near-duplicate free-text causes into canonical issues, then rank by frequency into a scorecard for humans. Cached root causes are fed back as priors on the next run.
  - _Relies on:_ Root cause tags include agent, model, prompt, tool, harness, code, judge and rubric issues _(as of 2026-11-10)_
- GEPA generates prompt edit proposals in mini-batches from the diagnosed root causes. Winners are validated with the same judge and rubric, then checked on a holdout set with majority voting before becoming the new production baseline, with a human in the loop for now.
  - _Relies on:_ GEPA used for prompt optimization; Loop scheduled weekly, biweekly or monthly _(as of 2026-11-10)_
- Across roughly 180-200 human reviews, the L1 judge on a 1-3 scale agreed with humans about 80% of the time on score-3 outputs but only about 55-57% on scores 1 and 2. 31 of the 37 judgments flagged as too harsh were score-1 ratings, so the score boundaries needed recalibrating.
  - _Relies on:_ ~180-200 human reviews; Alignment: score1 ~55%, score2 ~57%, score3 ~80%; Domains dimension ~47%, work type ~50%; 37 too-harsh judgments, 31 at score 1; Judge scores 15 dimensions on a 1-3 scale _(as of 2026-11-10)_
- Rubric fixes raised human alignment from 57% to 64% and cut mean error from 0.96 to 0.74 without changing the judge model. The fixes were normalizing harmless formatting and capitalization, adding title normalization, setting partial-credit rules, and adding rules for inferring seniority, concurrent employment and geography.
  - _Relies on:_ Human alignment 57% -> 64%; Mean error 0.96 -> 0.74 _(as of 2026-11-10)_
- The reflection agent's taxonomy had no explicit 'L1 judge was wrong' option, so it blamed the rubric instead. It also reused the judge's rationale without checking it independently. Convincing but wrong explanations risk prompt edits to the wrong component.
- The user understanding agent outputs structured memory fields, such as preferred job titles. Each field carries a confidence value, citations to evidence like saved search history, and a reasoning string.
  - _Relies on:_ Input: member ID; sources include search history, profile, location, preferences _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **GEPA** (framework)
- **LinkedIn career agent / user understanding agent** (product)

## How this applies to AX / design systems

The agent's output schema (value, confidence, citations, reasoning) is a strong template for an AI component library. It maps directly to a 'memory field' card or inspectable profile-inference component in Lit, with citation chips and confidence indicators users can verify or correct. The RSI scorecard and the human approval of automated prompt PRs suggest a supervisor UI pattern: clustered failures ranked by frequency, each with a proposed edit, validation delta and approve or reject controls. For a developer portal, the L1/L2 judge and rubric-calibration workflow could become a docs page on shipping human-calibrated evals.

_Relevance 3/5: Mostly backend eval and optimization infrastructure, but the structured agent output with confidence, citations and reasoning, plus human-in-the-loop review of automated changes, offers useful patterns for AX trust and supervision design._

## Best moments

- [3:42](https://www.youtube.com/watch?v=yH7_SIIgI-Y&t=222s): Optimization ladder from prompts to optimizer code
- [9:27](https://www.youtube.com/watch?v=yH7_SIIgI-Y&t=567s): Agent input/output schema with confidence, citations and reasoning
- [14:04](https://www.youtube.com/watch?v=yH7_SIIgI-Y&t=844s): Four-step agent reflection: cluster, L2 judge, dedupe, rank
- [25:02](https://www.youtube.com/watch?v=yH7_SIIgI-Y&t=1502s): Judge vs human alignment numbers by score and dimension
- [30:10](https://www.youtube.com/watch?v=yH7_SIIgI-Y&t=1810s): Reflection agent misattribution lessons
