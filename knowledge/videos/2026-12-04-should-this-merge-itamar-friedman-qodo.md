---
title: Should This Merge? — Itamar Friedman, Qodo
channel: AI Engineer
url: https://www.youtube.com/watch?v=u97zh6Rx8to
video_id: u97zh6Rx8to
published: '2026-12-04'
duration: '11:42'
topics:
- coding-agents
- ux-for-ai
- evals
- ai-security
relevance: 4
status: active
superseded_by: []
---

# Should This Merge? — Itamar Friedman, Qodo

[![Should This Merge? — Itamar Friedman, Qodo](../assets/thumbs/u97zh6Rx8to.webp)](https://www.youtube.com/watch?v=u97zh6Rx8to)

**AI Engineer** · 2026-12-04 · 11:42 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=u97zh6Rx8to)

## Summary

A short AI Engineer talk by Itamar Friedman (Qodo) arguing that AI code review should answer whether a PR should merge, not just list findings. He breaks merge risk into three orthogonal signals (blast radius, behavioral complexity, potential damage), recommends a concise senior-reviewer-style explanation with an agent prompt for mitigation, and routes PRs into low/medium/high lanes with different approval policies. The takeaway is that decomposed, explainable, independently re-run risk scores let systems auto-approve routine changes and know when to call a human.

## Key insights

- Merge risk should be decomposed into three orthogonal signals—blast radius (reach), behavioral complexity, and potential damage (business criticality)—rather than a single score, because separate signals are actionable and explainable.
  - _Relies on:_ Three signals: blast radius, behavioral complexity, potential damage; Business criticality belongs in potential damage, not blast radius _(as of 2026-12-04)_
- Size is not complexity: small algorithm, concurrency or ordering changes can be highly complex and harder for both humans and AI to review, so they warrant different handling.
- Risk output should read like a senior reviewer: an overall level, one sentence per dimension, a next step, links to a full report, plus a ready prompt an agent can use to lower risk (e.g. medium to low).
  - _Relies on:_ Example: overall medium because blast radius high, complexity medium, damage medium _(as of 2026-12-04)_
- Run risk estimation as an independent, composable step separate from findings review so a change can be mitigated and re-scored repeatedly; scoring in the same agent session that wrote the code introduces compliance bias.
  - _Relies on:_ Same-session self-scoring is biased because LLMs 'love to comply' _(as of 2026-12-04)_
- Use three lanes: low risk auto-approves (even 30% of PRs yields big throughput), medium requires human review of PR or work package, and high additionally requires review of specs and plans; treat 'unknown' as high risk.
  - _Relies on:_ Example auto-approve share: 30%; Framed as path to 'software factory L4' automation _(as of 2026-12-04)_
- Merge risk is not the only gate: auto-approval eligibility also depends on whether other findings (including security) were addressed, even when risk levels match.

## Tools, models & APIs mentioned

- **Qodo** (product)

## How this applies to AX / design systems

The three-dimension risk card (overall level + one line per dimension + expand for detail + 'fix with agent' prompt) is a concrete component pattern for an AI component library's approval/tool-call UI. The low/medium/high lane model with escalating human checkpoints maps directly to AX delegation and supervision design, including treating 'unknown' as high risk. Consider prototyping a Lit risk-badge/approval-gate component with orthogonal labels rather than a single severity token.

_Relevance 4/5: The risk-decomposition, explanation format and three-lane escalation model is a directly reusable pattern for designing agent approval and human-in-the-loop UI, though the domain is code review rather than his core design-system work._

## Best moments

- [2:37](https://www.youtube.com/watch?v=u97zh6Rx8to&t=157s): Potential damage, blast radius, one-way vs two-way doors
- [4:42](https://www.youtube.com/watch?v=u97zh6Rx8to&t=282s): Senior-reviewer explanation format with agent mitigation prompt
- [6:45](https://www.youtube.com/watch?v=u97zh6Rx8to&t=405s): Three lanes for review and approval policies
- [9:22](https://www.youtube.com/watch?v=u97zh6Rx8to&t=562s): Why agents shouldn't self-score; label design
- [10:24](https://www.youtube.com/watch?v=u97zh6Rx8to&t=624s): Qodo UI showing risk breakdown with progressive disclosure
