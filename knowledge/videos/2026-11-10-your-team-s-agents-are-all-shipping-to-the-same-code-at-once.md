---
title: Your Team's Agents Are All Shipping to the Same Code at Once - Patrick Debois,
  Tessl
channel: AI Engineer
url: https://www.youtube.com/watch?v=fTUinMqA1XQ
video_id: fTUinMqA1XQ
published: '2026-11-10'
duration: '22:50'
topics:
- coding-agents
- agents
- ux-for-ai
- agent-memory
- infra-cost
- evals
relevance: 4
status: active
superseded_by: []
---

# Your Team's Agents Are All Shipping to the Same Code at Once - Patrick Debois, Tessl

[![Your Team's Agents Are All Shipping to the Same Code at Once - Patrick Debois, Tessl](../assets/thumbs/fTUinMqA1XQ.webp)](https://www.youtube.com/watch?v=fTUinMqA1XQ)

**AI Engineer** · 2026-11-10 · 22:50 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=fTUinMqA1XQ)

## Summary

Patrick Debois (Tessl) gives a talk on 'multiplayer software factories', where many people and many coding agents work concurrently on the same codebase and ticket board. He argues continuous delivery must become 'concurrent delivery', using work splitting, ticket claiming, isolated agent environments, intent-aware merging and speculative merge trains, plus human-side patterns such as agents joining team chat, option-based decision prompts, shared decision ledgers and risk-based review. The main takeaway is to automate what you can, route exceptions to humans with full context, and expect a new 'factory team' to own skills, context and agent infrastructure.

## Key insights

- Turning on a multiplayer factory produces roughly 10x more pull requests, and each merge forces the other PRs to rebase and rerun tests, which makes CI/CD slower and more costly.
  - _Relies on:_ ~10x increase in pull requests claimed by speaker _(as of 2026-11-10)_
- To avoid overlap, agents should claim a ticket and announce which files and changes they plan to make, like a scrum board. When they collide anyway, they can wait, requeue and retry, or renegotiate the plan mid-execution.
- Changes can merge cleanly and pass tests while still conflicting on intent. His example is one PR switching invoice totals to cents while another changes reporting. Agents should check intent consistency across concurrent merges and warn or adjust PRs.
- Speculative merge trains test incoming PRs for pairwise compatibility, so one failing PR doesn't force rework on all the others and compatible PRs land faster.
- Agents pulled into team chat refine the ticket from several humans' input and ask clarifying questions about tests and requirements, so the ticket becomes a shared 'plan mode'. Presenting decisions as selectable options (with override) reduces how often humans must instruct agents.
- Every human decision should go to a shared decision ledger that agents and humans can query in later sessions to trace who decided what and when. This replaces local coding-agent context in a multiplayer setup.
- Review effort should be tiered by risk rather than applied uniformly. Low-impact changes like docs can auto-ship, high-impact areas like authentication get human review, and middle cases use gradual rollout. Reviews should be backed by screenshots, videos and test proof, with cheap restore or rollback.

## Tools, models & APIs mentioned

- **Tessl** (product)
- **Helix ML** (product)
- **Git worktrees** (other)
- **concurrent.cd** (other)

## How this applies to AX / design systems

Several patterns here map directly to AI component library candidates. These include a ticket-claim / 'agent is working on these files' presence indicator, a decision-options prompt component with override, a queryable decision-ledger timeline, and a 'jump in' handoff view that opens the agent's exact context for a human. Risk-tiered review suggests an approval UI whose friction scales with impact (docs vs. auth) and attaches proof artifacts like screenshots, video and test results. The 'radiating change' point suggests a developer-portal or changelog experience that translates agent output into role-specific summaries for marketing and support. Prototyping one shared-board view showing concurrent agents, their claims and their pending decisions would be a worthwhile AX experiment.

_Relevance 4/5: The human-side patterns (agents in chat refining tickets, option-based decision prompts, decision ledgers, human handoff with full context, risk-tiered review, change radiation) are concrete AX supervision and delegation patterns Parag can design for, though the talk is framed around engineering pipelines._

## Best moments

- [4:45](https://www.youtube.com/watch?v=fTUinMqA1XQ&t=285s): Agents claim tickets and announce intended file changes to avoid overlap.
- [7:19](https://www.youtube.com/watch?v=fTUinMqA1XQ&t=439s): Intent conflicts vs. code conflicts, explained with the invoice cents example.
- [10:30](https://www.youtube.com/watch?v=fTUinMqA1XQ&t=630s): Agents joining team chat to refine tickets and ask clarifying questions.
- [13:08](https://www.youtube.com/watch?v=fTUinMqA1XQ&t=788s): Helix ML human jump-in IDE handoff, option-based decisions and the decision ledger.
- [16:15](https://www.youtube.com/watch?v=fTUinMqA1XQ&t=975s): Risk-based review: proof artifacts, tiered human review and gradual releases.
