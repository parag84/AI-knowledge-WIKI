---
title: Fighting Slop — Ankit Jain, Aviator
channel: AI Engineer
url: https://www.youtube.com/watch?v=Hs6nyeN5-bw
video_id: Hs6nyeN5-bw
published: '2026-12-04'
duration: '23:32'
topics:
- coding-agents
- ux-for-ai
- evals
- agents
- startups-product
relevance: 4
status: active
superseded_by: []
---

# Fighting Slop — Ankit Jain, Aviator

[![Fighting Slop — Ankit Jain, Aviator](../assets/thumbs/Hs6nyeN5-bw.webp)](https://www.youtube.com/watch?v=Hs6nyeN5-bw)

**AI Engineer** · 2026-12-04 · 23:32 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=Hs6nyeN5-bw)

## Summary

Ankit Jain of Aviator describes how his nine-engineer team handled a 4x jump in pull requests (about 100 to 400 per week) once most code became AI-written. He argues diffs are the wrong review surface and proposes a six-step framework (argue, capture, codify, prove, debate, own) in which agents argue before a PR exists, intent and acceptance criteria are captured from sessions, repeated comments become invariants, agents gather evidence, and humans debate decisions and own the guardrails. The takeaway is to stop reading diffs and review intent, decisions and evidence instead, because you can outsource thinking but not understanding.

## Key insights

- After adding an AI reviewer, the team found that most remaining human review comments were about decisions, not bugs. In one sample, 8 of 14 threads were bug threads but only 1 was a real bug, 3 were repeated rules and 2 were genuine decisions.
  - _Relies on:_ 14 threads: 8 bug threads, 1 real bug, 3 rules, 2 decisions _(as of 2026-12-04)_
- Reviewing diffs no longer scales. Review quality drops sharply beyond 400 lines, according to a 2006 study, while the median AI-generated PR is now over 600 lines. A 2013 Microsoft study found 44% of people say they review to find bugs, but only 14% of comments were actually bugs.
  - _Relies on:_ 400-line review quality threshold (2006 study); median AI PR >600 lines; Microsoft 2013 study: 44% vs 14% _(as of 2026-12-04)_
- Run a coding agent and a separate review agent with opposing goals before a PR exists: the coding agent holds its ground and the reviewer hunts for defects. Write down every disagreement with its resolution status (accepted risk, fixed, follow-up) so the decisions don't get lost in sessions.
- Mine historical review comments and distill them into English 'invariants' with five fields: rule, scope, verified-by, provenance and owner. One scan produced 64 rules from 200 candidates, and 19 of those were converted into deterministic checks such as an AST grep requiring timeouts on requests. The conversion path is shadow mode, where the model check and the script run side by side, followed by promotion.
  - _Relies on:_ 200 candidates -> 64 rules; 19 of 64 converted to deterministic; AST grep timeout rule _(as of 2026-12-04)_
- Swap heavyweight specs for intent plus acceptance criteria, borrowed from BDD and captured from existing agent sessions. Then let an agent turn the acceptance criteria into a plan, spin up a server and collect evidence such as screenshots, request/response captures, network activity, test runs and traces.
- Results after a year: PR volume went 4x, median time to merge fell from 2.1 days to 3.4 hours, there were fewer threads per PR and fewer reverts, and auditability improved through captured evidence. The first month of rollout is double work.
  - _Relies on:_ 100 -> 400 PRs/week; 9 engineers; median merge 2.1 days -> 3.4 hours _(as of 2026-12-04)_
- Suggested starting point: mine your last 1,000 review comments, take the top 20 and have an agent write them as CI checks that run on every change.
  - _Relies on:_ 1,000 comments -> top 20 checks _(as of 2026-12-04)_

## Tools, models & APIs mentioned

- **Aviator Verify** (product)
- **ast-grep** (other)
- **Latent Space** (other)

## How this applies to AX / design systems

The 'decision log' is a reusable AX component: each agent decision carries a status (decided, fixed, accepted risk, follow-up, needs human judgment), and reviewers can skim, settle or reopen it. That makes it a strong candidate for an approval or review pattern in an AI component library. The intent, acceptance criteria and evidence trio (screenshots, request/response captures, traces) suggests a supervision view that replaces raw output review with citation-style proof cards. Codified invariants with an owner and provenance map neatly onto design-system governance, so try mining repeated design-review comments into token and component lint rules that run in shadow mode before promotion.

_Relevance 4/5: This is a strong case study in agentic supervision UX, covering how humans review the decisions, intent and evidence agents produce, which maps directly onto AX patterns for delegation, trust and approval UI, although the domain is code review._

## Best moments

- [4:16](https://www.youtube.com/watch?v=Hs6nyeN5-bw&t=256s): Why code review is about mental models, not bugs, with the 400-line and 600-line stats
- [5:48](https://www.youtube.com/watch?v=Hs6nyeN5-bw&t=348s): Categorizing review comments into bugs, rules and decisions
- [8:21](https://www.youtube.com/watch?v=Hs6nyeN5-bw&t=501s): Agents arguing and logging disagreements with resolution status
- [11:56](https://www.youtube.com/watch?v=Hs6nyeN5-bw&t=716s): Invariant anatomy and the promotion path to deterministic checks
- [16:16](https://www.youtube.com/watch?v=Hs6nyeN5-bw&t=976s): Decision surfacing UI: skim, settle, reopen
