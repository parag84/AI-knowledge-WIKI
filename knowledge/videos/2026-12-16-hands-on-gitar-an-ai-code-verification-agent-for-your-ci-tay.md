---
title: 'Hands-on Gitar: An AI Code Verification Agent for Your CI — Taylor Luttrell-Williams,
  Sonar'
channel: AI Engineer
url: https://www.youtube.com/watch?v=d9EXwn1Eshs
video_id: d9EXwn1Eshs
published: '2026-12-16'
duration: '44:22'
topics:
- coding-agents
- evals
- ux-for-ai
- ai-security
- agent-memory
- mcp-tools
relevance: 3
status: active
superseded_by: []
---

# Hands-on Gitar: An AI Code Verification Agent for Your CI — Taylor Luttrell-Williams, Sonar

[![Hands-on Gitar: An AI Code Verification Agent for Your CI — Taylor Luttrell-Williams, Sonar](../assets/thumbs/d9EXwn1Eshs.webp)](https://www.youtube.com/watch?v=d9EXwn1Eshs)

**AI Engineer** · 2026-12-16 · 44:22 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=d9EXwn1Eshs)

## Summary

A hands-on AI Engineer workshop by Sonar's Taylor Luttrell-Williams demonstrating Gitar, an AI code change verification agent installed as a GitHub app, across three pull requests in a Python ticketing API called Boxoffice. The demo moves from an out-of-the-box review that catches an intent bug (cancelling after transferring tickets), to business-context files and rules in .gitar/review that enforce all-in pricing and post a price-display table, to CI failure diagnosis with auto-apply and auto-merge gated by GitHub rulesets. The takeaway is that agent-generated code needs verification of business intent, not just tests, and that the level of autonomy (comment-triggered fixes vs. org-level auto-merge) should be configurable.

## Key insights

- Gitar caught an intent bug that tests did not flag. In the ticket-transfer PR, the original buyer could still cancel and get a refund after transferring tickets, which voided the recipient's ticket and created an exploitable resale scam.
  - _Relies on:_ Boxoffice is a Python ticketing API used as the workshop repo; the bug was in the orders/transfers cancellation flow _(as of 2026-12-16)_
- Business context lives in markdown files under .gitar/review, for example an all-in pricing policy saying checkout must never charge more than the listed price. Gitar uses these files to flag code that is technically correct but violates intent, such as adding a $3.50 per-ticket fee on top of the headline price.
  - _Relies on:_ .gitar/review directory holds markdown context files; the example PR adds a $3.50 per-ticket service fee _(as of 2026-12-16)_
- Rules work as condition-to-action triggers. A pricing rule makes Gitar post a 'Price display check' PR comment with a table of endpoint, field, customer pays per ticket and all-in yes/no/n/a, giving human reviewers a structured artifact for that kind of change.
  - _Relies on:_ rules are defined in a rules directory alongside review context _(as of 2026-12-16)_
- Users steer Gitar with PR comment commands: 'Gitar fix' triggers an iterative fix that checks tests to avoid regressions, while 'Gitar auto apply on' and 'Gitar auto merge on' let it push fixes without review and merge once CI is green. The same behavior can be set at org level from the dashboard for selected repos or all repos.
  - _Relies on:_ auto-merge requires GitHub 'allow auto merge' and a branch ruleset that requires status checks (the test workflow) to pass _(as of 2026-12-16)_
- For CI failures, Gitar explains the root cause in plain language. A failing test 'ticket cannot be scanned twice' was traced to a refactor into resolve_ticket that dropped the checked_in_at guard, so a repeat QR scan returned 200 instead of 409.
  - _Relies on:_ HTTP 200 returned instead of 409 on repeat scan _(as of 2026-12-16)_
- Each finding also includes a copyable prompt for handing the fix to another agent, plus a verification dropdown for responding or adjusting review verbosity.
- Advanced and higher-tier features include: functional validation against Jira, Linear or Slack context; a 'knowledge' feature that learns conventions and false positives from feedback weighted by reviewer seniority; cross-repo and cross-PR breakage analysis with a repository dependency graph; and agentic security via a partnership with OpenAI ('Daybreak'), for issues such as prompt injection.
  - _Relies on:_ integrations: Jira, Linear, Slack; feedback is weighted by reviewer seniority; no stated limit on repositories analyzed cross-repo _(as of 2026-12-16)_

## Tools, models & APIs mentioned

- **Gitar** Pro (14-day trial) (product)
- **SonarQube** (product)
- **GitHub Actions** (product)
- **GitHub Rulesets** (product)
- **Jira** (product)
- **Linear** (product)
- **Slack** (product)
- **OpenAI Daybreak** (product)
- **pytest** (framework)

## How this applies to AX / design systems

Gitar's controls make a concrete AX reference for a graduated-autonomy component: a per-item 'fix' action, persistent toggles for auto-apply and auto-merge, an org-level policy screen, and a 'copy prompt for agent' handoff. The rule-triggered summary table (Price display check) suggests a design-system pattern for structured agent reports that a human can scan quickly; it could be prototyped as a Lit web component in an AI component library. For the developer portal, a .gitar/review-style 'intent docs' convention points to documenting business rules as machine-readable markdown that agents consume, which could be its own doc page. One experiment is to encode design-system conventions such as token usage and accessibility rules as review context or rules, then see whether an AI reviewer flags component PRs that break them.

_Relevance 3/5: This is a product demo for code review and CI, but its delegation controls (comment commands, auto-apply and auto-merge toggles, configurable involvement, rule-triggered summary tables) are useful AX reference patterns for supervising agents._

## Best moments

- [4:30](https://www.youtube.com/watch?v=d9EXwn1Eshs&t=270s): Framing: the review bottleneck and rising incidents from agent-generated code.
- [20:16](https://www.youtube.com/watch?v=d9EXwn1Eshs&t=1216s): The intent bug where cancelling after a transfer voids the recipient's ticket, plus the 'Gitar fix' comment.
- [25:02](https://www.youtube.com/watch?v=d9EXwn1Eshs&t=1502s): Business context markdown (all-in pricing) and a rule that posts a price-display check table.
- [35:06](https://www.youtube.com/watch?v=d9EXwn1Eshs&t=2106s): CI failure diagnosis on the QR double-scan bug and the auto-apply/auto-merge commands.
- [40:23](https://www.youtube.com/watch?v=d9EXwn1Eshs&t=2423s): Cross-repo and cross-PR analysis, agentic security and a dashboard tour.
