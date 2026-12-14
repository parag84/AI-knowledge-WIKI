---
title: Claude Code Review, explained
channel: Claude
url: https://www.youtube.com/watch?v=ghg9q7ptPtg
video_id: ghg9q7ptPtg
published: '2026-12-10'
duration: '6:57'
topics:
- coding-agents
- evals
- agents
- ux-for-ai
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# Claude Code Review, explained

[![Claude Code Review, explained](../assets/thumbs/ghg9q7ptPtg.webp)](https://www.youtube.com/watch?v=ghg9q7ptPtg)

**Claude** · 2026-12-10 · 6:57 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=ghg9q7ptPtg)

## Summary

An Anthropic explainer on Claude Code Review, a managed service where multiple agents review each pull request, featuring the team leads Morgan and Qing. It covers two hard problems: defining what a good review looks like, measured with an incident-bug eval, the share of findings acted on and rounds-to-pass, and making findings trustworthy through a finder/verifier agent architecture. The takeaway is to tune review agents against outcome metrics like caught incident bugs, actioned findings and review rounds rather than flagging everything, and to scope repo-specific rules into a REVIEW.md file.

## Key insights

- Anthropic built its review eval from past PRs whose bugs caused incidents, counting how many the reviewer would have caught. Incidents were chosen because they are the findings that actually change team behavior, unlike catching every possible issue.
  - _Relies on:_ Eval built from Anthropic's own past PRs where a bug caused an incident _(as of 2026-12-10)_
- Recall alone can be gamed by flagging everything, so the team also tracked what engineers did with each finding: fixed it, called it wrong, or decided it didn't matter. Nits and coding preferences are treated as optional because they rarely change outcomes.
  - _Relies on:_ Finding outcomes tracked: fixed, marked wrong, deemed not mattering _(as of 2026-12-10)_
- When both the PR author and the reviewer are agents, review-fix loops ran up to 50 rounds and caused 'intent drift' away from the PR's original purpose. Scoping re-reviews to what changed, and hunting for similar bugs across the PR in one pass, raised first-round pass rates from 65% to 78%.
  - _Relies on:_ Loops of dozens up to 50 rounds observed; First-round pass rate rose from 65% to 78% on internal PRs _(as of 2026-12-10)_
- Code Review uses finder agents that search through different lenses, then verifier agents that check whether each finding is legit, is a nit, or pre-existed the change. A finding is kept only if enough verifiers agree it is correct.
  - _Relies on:_ As of March, engineers marked less than 1% of findings as incorrect _(as of 2026-12-10)_
- Production impact in Claude Code's own codebase: from June to September merged PRs more than doubled while the revert share dropped by over 40%. Over the same period, Anthropic's monorepo grew from about 2,500 changes per day in May to a peak of more than 30,000 in September.
  - _Relies on:_ Merged PRs more than doubled June–September; Revert share dropped over 40%; ~2,500 changes/day in May to more than 30,000 peak in September _(as of 2026-12-10)_
- Repo-specific conventions are kept out of the base reviewer and put in a REVIEW.md file to avoid overfitting. By default the tool focuses on bugs that would break production.
  - _Relies on:_ REVIEW.md file steers what is flagged or skipped; Available on Claude Team and Enterprise plans _(as of 2026-12-10)_

## Tools, models & APIs mentioned

- **Claude Code Review** (product)
- **Claude Code** (product)
- **REVIEW.md** (other)

## How this applies to AX / design systems

The review output pattern, with findings ranked by severity, separated into bug, nit and pre-existing issue, and filtered by verifiers, is a good model for an AI component library 'finding card' or approval UI that shows severity, category and a verified state. Intent drift across agent-to-agent loops argues for AX surfaces that keep the original intent visible and show the round count. For a design-system repo, a REVIEW.md encoding token and component governance rules could be piloted as a cheap experiment.

_Relevance 3/5: This is useful background on how an agent earns trust through verification, severity ranking and signal-to-noise tuning, which informs AX patterns, but it is primarily a developer-tooling product explainer._

## Best moments

- [0:00](https://www.youtube.com/watch?v=ghg9q7ptPtg&t=0s): Side-by-side of a skimmed LGTM versus a severity-ranked agent review UI
- [2:00](https://www.youtube.com/watch?v=ghg9q7ptPtg&t=120s): Defines what a good review checks for and the incident-based eval
- [3:11](https://www.youtube.com/watch?v=ghg9q7ptPtg&t=191s): Agent-to-agent review loops reaching 50 rounds and intent drift
- [4:26](https://www.youtube.com/watch?v=ghg9q7ptPtg&t=266s): Finder/verifier agent architecture for trustworthy findings
- [5:18](https://www.youtube.com/watch?v=ghg9q7ptPtg&t=318s): Keeping repo-specific rules in REVIEW.md to avoid overfitting
