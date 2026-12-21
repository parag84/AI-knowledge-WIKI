---
title: Our Agents Shipped 6,000 PRs. Now They Build Features — Alex Lebedev, PostHog
channel: AI Engineer
url: https://www.youtube.com/watch?v=bQp756z71R0
video_id: bQp756z71R0
published: '2026-12-15'
duration: '58:26'
topics:
- agents
- coding-agents
- ux-for-ai
- evals
- agent-memory
- startups-product
- infra-cost
- ai-security
relevance: 4
status: active
superseded_by: []
---

# Our Agents Shipped 6,000 PRs. Now They Build Features — Alex Lebedev, PostHog

[![Our Agents Shipped 6,000 PRs. Now They Build Features — Alex Lebedev, PostHog](../assets/thumbs/bQp756z71R0.webp)](https://www.youtube.com/watch?v=bQp756z71R0)

**AI Engineer** · 2026-12-15 · 58:26 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=bQp756z71R0)

## Summary

A workshop talk by Alex Lebedev of PostHog on 'self-driving', a system that turns product data (error tracking, session replay, issues, ~40 sources) into prioritized reports, sandboxed PRs and multi-PR feature builds. He demos a bug fix and audience-submitted feature requests on his pet project, then explains scouts (scheduled agents with persistent memory), rubric-based benchmarking, a ranking model to reduce inbox noise, Replay Vision, and post-merge follow-up checks. The main takeaway is that the hard problem is human attention: show fewer, well-grounded reports, benchmark instead of vibes, add memory, isolate review roles, and verify fixes after merge.

## Key insights

- The core product problem is human attention, not agent capability: customers connected and got hundreds of reports and ignored them, so PostHog trained a small ranking model to predict which reports get opened, actioned and fixed, and surfaces only a short list.
  - _Relies on:_ Random pick rate ~20% vs ~58% for PostHog's own team on top-20 reports; ~1,600 reports company-wide in 7 days; ~3 surfaced in 3 days for one user _(as of 2026-12-15)_
- Reports, not PRs, are the main value: at least half of customers just want a validated pain point they can hand to their own agent, so the pipeline outputs either a mergeable PR or a report.
  - _Relies on:_ 3,000 reports surfaced vs ~66 PRs created (per slide, stated as of four days before); 3 million sandboxes launched; 10,000 organizations _(as of 2026-12-15)_
- Delay PR generation ~15 minutes after an issue arrives so duplicate signals from many customers are semantically grouped into one report instead of hundreds of redundant PRs.
  - _Relies on:_ 15-minute buffer before generating PRs; Pipeline: ingest → denoise → safety check → semantic grouping → research actionability → PR or report _(as of 2026-12-15)_
- Scouts (scheduled single-purpose agents) only became effective once given long-term memory, implemented as plain markdown files in long-lived sandboxes (an LLM-wiki style for larger scouts); a cheap pre-check runs before spinning up a costly sandbox.
  - _Relies on:_ ~90 scouts running at PostHog; Memory = markdown files _(as of 2026-12-15)_
- Benchmark agent configurations against rubrics rather than vibes; at ~2–2.5 trillion tokens/month even a 5% gain from model choice is significant, and a cheap model that seemed fine in use failed benchmarks.
  - _Relies on:_ 2–2.5 trillion tokens per month; GLM 5.3 flash failed their benchmarks; Compared 'Soul' xhigh vs medium vs 'Luna' medium for an account-outreach scout _(as of 2026-12-15)_
- For automated code review, separate roles across isolated sandboxes and model vendors: a model never reviews its own code, validates its own findings, or implements fixes from findings it validated; they keep under 10% of LLM-flagged bugs.
  - _Relies on:_ Validation layer uses a different vendor (OpenAI vs Anthropic); 33 historical incidents used as a review benchmark; 15,000+ PRs merged with no serious accidents; Dropped Greptile and CodeRabbit for internal solution _(as of 2026-12-15)_
- Post-merge follow-up checks (e.g. a single CI call confirming a failing test now passes) close the loop and let users 'merge freely'; humans still merge — an auto-approve agent ('stamphog') was capped at prompt and sandbox level.
  - _Relies on:_ One user merged 3,099 PRs via self-driving; Up to 10,000 PRs per month in PostHog _(as of 2026-12-15)_

## Tools, models & APIs mentioned

- **PostHog Self-driving** (product)
- **PostHog Replay Vision** (product)
- **PostHog Error Tracking** (product)
- **Claude Opus** 4.8 (model)
- **GLM Flash** 5.3 (model)
- **Linear** (product)
- **GitHub Issues** (product)
- **Greptile** (product)
- **CodeRabbit** (product)
- **incident.io** (product)
- **Cloudflare** (product)

## How this applies to AX / design systems

The self-driving inbox is a concrete reference for an agent 'inbox' component: ranked report cards with evidence (session replay clip, error grouping), status (report → PR → ready to review → merged → follow-up verified), and explicit human merge gates. Design a report/evidence card and a post-merge verification state in the AI component library, and treat noise reduction (fewer, grouped items) as a first-class design requirement. The rubric-based benchmark table (trial configs side by side) is a pattern worth showing in developer portal docs for agent configuration. The 'feature factory' from an issue suggests an intent-first entry point where a GitHub/Linear issue is the delegation UI.

_Relevance 4/5: The inbox, report ranking, approval-to-merge flow and 'show humans less' lessons are directly relevant agentic UX patterns for delegation and supervision, though the talk is engineering-led rather than design-led._

## Best moments

- [4:37](https://www.youtube.com/watch?v=bQp756z71R0&t=277s): Live demo from broken button to replay evidence, report and PR
- [8:58](https://www.youtube.com/watch?v=bQp756z71R0&t=538s): Three-layer architecture: triggers, scouts, research pipeline that skips noise
- [16:45](https://www.youtube.com/watch?v=bQp756z71R0&t=1005s): Scouts plus persistent memory and why benchmarking beat vibes
- [28:51](https://www.youtube.com/watch?v=bQp756z71R0&t=1731s): Ranking model to predict opened/actioned/fixed reports — reducing inbox overload
- [50:56](https://www.youtube.com/watch?v=bQp756z71R0&t=3056s): Isolated review/validate/implement roles for trustworthy code review
