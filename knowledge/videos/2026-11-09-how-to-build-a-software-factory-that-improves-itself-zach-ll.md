---
title: How to Build a Software Factory That Improves Itself - Zach Lloyd, Warp
channel: AI Engineer
url: https://www.youtube.com/watch?v=nKjPBAw_N_0
video_id: nKjPBAw_N_0
published: '2026-11-09'
duration: '22:01'
topics:
- coding-agents
- agents
- evals
- ai-security
- infra-cost
- mcp-tools
- startups-product
relevance: 3
status: active
superseded_by: []
---

# How to Build a Software Factory That Improves Itself - Zach Lloyd, Warp

[![How to Build a Software Factory That Improves Itself - Zach Lloyd, Warp](../assets/thumbs/nKjPBAw_N_0.webp)](https://www.youtube.com/watch?v=nKjPBAw_N_0)

**AI Engineer** · 2026-11-09 · 22:01 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=nKjPBAw_N_0)

## Summary

Zach Lloyd, CEO of Warp and former Google Docs engineering lead, argues that companies should move from engineers interactively prompting local coding agents to sandboxed cloud "software factories" treated as open, code-defined infrastructure. He demos Warp Factories: a centralized view of every agent run, LLM-as-judge online scores, a self-improvement loop that proposes PRs to the factory definition, and benchmarks replayed from your own past tasks to compare cost and quality across models. The takeaway is to build a closed-loop system where you can measure agent work on your own data and let agents improve the factory itself.

## Key insights

- Local interactive agents hit limits on security (a compromised agent inherits the signed-in user's laptop permissions), governance (everyone configures their own MCPs and skills, unauditable) and cost; the proposed fix is sandboxing agents and moving them to the cloud.
  - _Relies on:_ Named interactive tools: Claude Code, Codex _(as of 2026-11-09)_
- Define the whole factory in a version-controlled repo (agent definitions with secrets, MCPs, prompt, model; automations, benchmarks, skills, webhooks, run location) so you can test factory versions and let coding agents edit the factory itself.
- Run online evals: scorer agents use LLM-as-judge over every run to flag failure modes, e.g. a score detecting agents that write redundant tests, a common coding-agent failure.
  - _Relies on:_ Correctness in the demo is LLM-as-judge only; human grading not yet supported _(as of 2026-11-09)_
- A self-improvement loop aggregates scored failures into patterns and opens a PR to the factory definition; the demo showed a suggestion backed by a failure seen 37 times.
  - _Relies on:_ Example failure count: 37 _(as of 2026-11-09)_
- Build private benchmarks by replaying your own past agent tasks across model configs to get a cost-vs-quality plot, then derive a model routing strategy instead of trusting SWE-bench or Terminal-Bench.
  - _Relies on:_ GLM 5.3 Flash (as transcribed 'GLM 53 flash'): 93% correct at ~$2; GPT 5.6 (as transcribed 'GPT 56'): 95% correct at ~3x the cost _(as of 2026-11-09)_
- To avoid a pile-up of agent PRs, use spec-driven development plus computer-use verification where agents produce user-facing evidence that a change works, reducing code review burden.
- Engineering splits into product engineers who put work into the factory via existing tools (Slack, Linear/Jira, GitHub PR comments) and factory engineers who tune skills, context and model mix; Lloyd says it pays off at roughly 10+ engineers.
  - _Relies on:_ Warp Terminal ~65,000 GitHub stars, almost 1M active developers _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **Warp Factories** (product)
- **Warp Terminal** (product)
- **Claude Code** (product)
- **Codex** (product)
- **Slack** (product)
- **Linear** (product)
- **Jira** (product)
- **GitHub** (product)
- **MCP** (protocol)
- **SWE-bench** (other)
- **Terminal-Bench** (other)
- **GLM Flash** 5.3 (as transcribed) (model)
- **GPT** 5.6 (as transcribed) (model)
- **Grok** (model)

## How this applies to AX / design systems

The demo is effectively a reference for an agent-supervision console: run lists with traces and artifacts, score timelines, and agent-proposed fixes with evidence counts ("seen 37 times") that a human approves as a PR — patterns worth capturing as AX components (run card, eval score badge, improvement-proposal card with evidence and approve action). The cost-vs-quality scatter for model routing is a good candidate visualization for an AI developer portal or design-system data-viz pattern. The 'workflow defined in code' idea maps to documenting agent definitions (prompt, MCPs, secrets, model) as structured, renderable config in developer docs.

_Relevance 3/5: Useful background on how engineering orgs will supervise fleets of coding agents (dashboards, scores, self-improvement PRs), which informs AX supervision patterns, but it is not directly about design systems or developer portals._

## Best moments

- [2:32](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=152s): Why local agents are a security and governance problem
- [10:31](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=631s): Factory workflow and agent definition defined in code
- [12:02](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=722s): LLM-as-judge scores, e.g. redundant-test detection
- [13:24](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=804s): Self-improvement loop proposing a PR to the factory
- [15:59](https://www.youtube.com/watch?v=nKjPBAw_N_0&t=959s): Cost vs quality benchmark on own tasks
