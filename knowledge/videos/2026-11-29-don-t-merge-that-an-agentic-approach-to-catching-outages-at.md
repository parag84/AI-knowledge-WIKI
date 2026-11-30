---
title: 'Don''t Merge That: An Agentic Approach to Catching Outages at 10,000... -
  Joris Bonnefoy, Datadog'
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=qgA9xm4GuS4
video_id: qgA9xm4GuS4
published: '2026-11-29'
duration: '26:09'
topics:
- coding-agents
- evals
- agents
- mcp-tools
- infra-cost
- startups-product
- ai-security
- ux-for-ai
relevance: 3
status: active
superseded_by: []
---

# Don't Merge That: An Agentic Approach to Catching Outages at 10,000... - Joris Bonnefoy, Datadog

[![Don't Merge That: An Agentic Approach to Catching Outages at 10,000... - Joris Bonnefoy, Datadog](../assets/thumbs/qgA9xm4GuS4.webp)](https://www.youtube.com/watch?v=qgA9xm4GuS4)

**Agentic AI Foundation** · 2026-11-29 · 26:09 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=qgA9xm4GuS4)

## Summary

Joris Bonnefoy, a staff engineer on Datadog's AI developer experience team, explains how Datadog uses its multi-year history of outages to drive agentic code review at a scale of more than 50,000 PRs a month. Outages get distilled into reliability 'invariants' bundled as YAML 'packs', and a labelled outage dataset called Doom is used to benchmark agents, detect drift and fine-tune a diff risk-scoring model. A combined risk score then decides how much AI review, how many agents and how much human approval each change gets. The main takeaway is to calibrate review depth and cost to risk, use agreement across multiple agents as the signal to block a merge, and push findings back into coding sessions via MCP.

## Key insights

- Coding agents raised Datadog's PR volume sharply while the share of incident-causing PRs stayed flat at about 1–2%, so the absolute number of outages grew. The goal shifted away from total incident count toward lowering severity and catching more major problems before merge.
  - _Relies on:_ ~60% more PRs in two quarters; more than 50,000 PRs a month; 1–2% of PRs cause incidents; 500–1,000 incident-causing PRs a month; ~50 working days a year spent in production freezes _(as of 2026-11-29)_
- Each outage is turned into reliability 'invariants' (for example, 'a flag default must keep the service working with the surrounding code'). These are packaged as YAML 'packs' containing a scope, a set of invariants and review priorities. The same packs drive both agentic PR review and proactive remediation of existing code across the codebase.
  - _Relies on:_ packs stored as YAML in a repo; thousands of packs, each can be enabled or disabled; reliability packs and threat packs (security) _(as of 2026-11-29)_
- An internal outage dataset called Doom, refreshed roughly monthly, holds incident-causing PRs, the PRs that fixed them, and non-incident PRs as negatives. It is used to benchmark internal and third-party review agents every week or two, to detect drift when models or prompts change, and to calibrate review depth against cost.
  - _Relies on:_ Doom dataset; ~50,000 labeled diff examples; ~40,000 PRs linked to incidents; 170+ repositories _(as of 2026-11-29)_
- Datadog fine-tuned an internal diff risk-scoring model, DDRS, on Doom. The 15% of PRs it rates riskiest account for about 39% of incidents. Its inputs include diff size and structure, blast radius, whether the change touches a critical customer journey, what the author said about the change, and upstream notes for dependency bumps.
  - _Relies on:_ DDRS (Datadog diff risk score); top 15% riskiest PRs cause ~39% of incidents _(as of 2026-11-29)_
- Several scorers (a general one, DDRS, language-specific ones and shadow scorers) are combined into one risk score that sets the review tier. Low-risk changes get cheap checks and auto-approval, medium-risk changes get several agents, and high-risk changes get deep review, competing agents and human approval. When multiple agents flag the same defect, that agreement is what justifies blocking the PR.
  - _Relies on:_ external agents such as Codex used alongside internal agents; auto-approve, auto-merge and auto-deploy for low-risk changes _(as of 2026-11-29)_
- Findings are delivered as PR comments that point to the exact code, name the environment that would break and propose a fix. They are also exposed through an internal MCP server so they reach developers' coding-agent sessions before a PR exists. Developers increasingly prefer getting this feedback in the coding session, where they can converse with the agent.
  - _Relies on:_ internal MCP server feeding coding agents _(as of 2026-11-29)_
- Taking the author's stated intent into account cut down on flagging changes that were deliberate. Bonnefoy says the team only realised this later in the project.

## Tools, models & APIs mentioned

- **Codex** (product)
- **DDRS (Datadog diff risk score)** (model)
- **Doom dataset** (other)
- **Bits SRE** (product)
- **Model Context Protocol** (protocol)
- **Datadog Incident Management** (product)

## How this applies to AX / design systems

The risk-tiered pattern (auto-approve, then multi-agent review, then mandatory human approval) is a concrete model for AX approval UI. A 'risk badge plus review depth' component could show users why an agent acted autonomously or why it is asking for sign-off. The PR comment mock-up (exact line, environment affected, proposed fix) works as a template for an AI finding or citation card in an AI component library, and multi-agent consensus could appear as a confidence indicator. For developer portals, a 'packs' style of declarative YAML rules is worth documenting, and the same rules could be served to coding agents via MCP so guidance reaches developers inside their IDE.

_Relevance 3/5: This is an infrastructure and code-review case study rather than a design talk, but it has useful AX patterns for risk-tiered human approval, multi-agent consensus and delivering agent findings back into the developer's workflow._

## Best moments

- [1:02](https://www.youtube.com/watch?v=qgA9xm4GuS4&t=62s): PR growth from coding agents and the survey numbers that frame the problem
- [7:49](https://www.youtube.com/watch?v=qgA9xm4GuS4&t=469s): How an outage becomes invariants and YAML review 'packs'
- [10:25](https://www.youtube.com/watch?v=qgA9xm4GuS4&t=625s): The Doom dataset and its uses for evals, drift detection and cost calibration
- [11:59](https://www.youtube.com/watch?v=qgA9xm4GuS4&t=719s): DDRS risk model results and the signals it uses
- [15:35](https://www.youtube.com/watch?v=qgA9xm4GuS4&t=935s): Risk-tiered review, multi-agent consensus and when humans approve
