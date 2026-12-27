---
title: The Agents Were Fine. Everything Around Them Broke. - Joey Wang, Harvey
channel: AI Engineer
url: https://www.youtube.com/watch?v=ktbAVYsAxpk
video_id: ktbAVYsAxpk
published: '2026-11-10'
duration: '12:58'
topics:
- agents
- coding-agents
- infra-cost
- ux-for-ai
- mcp-tools
- ai-security
relevance: 4
status: active
superseded_by: []
---

# The Agents Were Fine. Everything Around Them Broke. - Joey Wang, Harvey

[![The Agents Were Fine. Everything Around Them Broke. - Joey Wang, Harvey](../assets/thumbs/ktbAVYsAxpk.webp)](https://www.youtube.com/watch?v=ktbAVYsAxpk)

**AI Engineer** · 2026-11-10 · 12:58 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=ktbAVYsAxpk)

## Summary

Joey Wang from Harvey shares lessons from Spectre, Harvey's internal cloud agent platform, after roughly 10,000 agent-written PRs and about 460 monthly users. He tells three stories: letting engineers bring any agent (Claude Code, Codex, Cursor) while Spectre owns the post-code harness, making every UI action callable from a CLI so agents can drive other agents, and the failures that followed (alert storms, a full cluster, an overloaded merge queue). The main takeaway is that the agent harness (secrets, sandboxes, follow-up loops, fair queuing, guardrails, merging) is the real product, and anything that can start tasks needs caps.

## Key insights

- The single most valuable post-code stage is a follow-up loop. It reads CI failures and pushes fixes without a human. After it was enabled for everyone, about four in five agent PRs merged into the backend had gone through it.
  - _Relies on:_ Follow-up loop enabled for everyone in early October; ~4 of 5 merged agent backend PRs went through the follow-up loop _(as of 2026-11-10)_
- Adopting the rule 'if a person can click it, an agent can call it' (CLI parity for every UI action) moved task creation toward the terminal. Terminal-started tasks went from 1 in May to about 6,500 a month by October, and they merged more often than browser-started ones.
  - _Relies on:_ May: exactly one task started from terminal; October: ~6,500 tasks/month from CLI; Web app usage did not shrink _(as of 2026-11-10)_
- Unbounded triggers caused runaway fan-out. A Slack workflow that tagged the agent on every alert started about 900 tasks in about 4 hours, against a normal ~50. The fix was to make repeat alerts join the investigation that is already open.
  - _Relies on:_ Mid-August incident; ~900 tasks in ~4 hours vs ~50 normal _(as of 2026-11-10)_
- A fair launch queue fixed cluster starvation. Interactive users go first, each user gets a fair share and can borrow spare capacity, and users can see their place in line. In a 300-task burst load test, task list latency dropped from almost 2s to 70ms.
  - _Relies on:_ October incident: ~950 CLI tasks in ~3 hours filled the cluster; Fix shipped 4 days later; 300-task burst load test: ~2s to 70ms _(as of 2026-11-10)_
- Scheduled and event-driven automations were the fastest-growing workload, run by about 110 people. They need guardrails from day one: auto-disable after five consecutive failures, plus optional budgets or expiry dates.
  - _Relies on:_ ~110 people running automations last month; Auto-disable after 5 consecutive failures _(as of 2026-11-10)_
- Agent PR volume became the new bottleneck. PRs rose about 60% in one month, merges went from 15–30 minutes to over an hour, and the merge queue kept being switched off. Only 1 in 20 merges currently carries pre-review proof that the change works.
  - _Relies on:_ ~60% PR jump in a month (end of October); Merge time 15–30 min to >1 hour; 1 in 20 merges carry proof _(as of 2026-11-10)_
- The slowest step in a task was git checkout, not model inference. Checking out every repo averaged over a minute, so they keep a copy of every repo on each machine and let each task borrow it.
  - _Relies on:_ Repo checkout averaged over a minute _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **Spectre** (product)
- **Claude Code** (product)
- **Codex** (product)
- **Cursor** (product)
- **Slack** (product)

## How this applies to AX / design systems

Several Spectre patterns could become AX components. The visible queue position suggests a 'place in line' status component for delegated agent tasks. The 'Spectre is waiting on you' flow, where questions come with drafted answers and a yes-to-send step, is an approval-inbox pattern. Automation settings could carry guardrail controls such as a failure auto-disable, a budget and an expiry date. The 'if a person can click it, an agent can call it' rule is a strong principle for a developer portal: document CLI/API parity next to every UI action. Project-level skills and knowledge pages with a record of who ran what suggest an audit-trail and provenance component that stays consistent whichever agent did the work.

_Relevance 4/5: This is a concrete case study of agent orchestration UX: a delegation queue, visible queue position, approval prompts, auto-merge, and automation guardrails. These map directly onto agentic experience patterns and the CLI/API parity questions Parag works on for developer platforms._

## Best moments

- [2:34](https://www.youtube.com/watch?v=ktbAVYsAxpk&t=154s): Why build a harness instead of competing with Cursor and Claude Code: 'we run them'
- [3:44](https://www.youtube.com/watch?v=ktbAVYsAxpk&t=224s): End-to-end flow from a 2am alert to an agent fix, the follow-up loop and auto-merge
- [5:16](https://www.youtube.com/watch?v=ktbAVYsAxpk&t=316s): The 'if a person can click it, an agent can call it' rule and the growth in CLI usage
- [7:53](https://www.youtube.com/watch?v=ktbAVYsAxpk&t=473s): Alert storm incident that started ~900 tasks
- [8:55](https://www.youtube.com/watch?v=ktbAVYsAxpk&t=535s): Fair launch queue with visible place in line
