---
title: Investigating Linux Vulnerabilities with GPT-6 Cyber
channel: OpenAI
url: https://www.youtube.com/watch?v=MpsO8Ds8uyo
video_id: MpsO8Ds8uyo
published: '2026-11-23'
duration: '11:57'
topics:
- ai-security
- agents
- ux-for-ai
- evals
- infra-cost
relevance: 2
status: active
superseded_by: []
---

# Investigating Linux Vulnerabilities with GPT-6 Cyber

[![Investigating Linux Vulnerabilities with GPT-6 Cyber](../assets/thumbs/MpsO8Ds8uyo.webp)](https://www.youtube.com/watch?v=MpsO8Ds8uyo)

**OpenAI** · 2026-11-23 · 11:57 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=MpsO8Ds8uyo)

## Summary

An OpenAI interview in which security researcher Kyle Zeng and Clint Gibler walk through a multi-stage agent pipeline built on GPT-6 Cyber that audited the Linux kernel. The pipeline uses analyst agents for static audit, triage agents that launch VMs to dynamically confirm exploits, and patch generation with variant analysis and adversarial patch testing, all tracked in a dashboard and reviewed by humans before upstreaming. The main takeaway is that AI amplifies expert researchers, producing 948 validated local privilege escalation exploits, but success depends on human review and on designing outputs around maintainers' workflow and burden.

## Key insights

- The pipeline is staged: it first narrows the codebase to security-relevant regions, then analyst agents audit each region without validating, then triage agents launch VMs to dynamically reproduce each finding as a runnable PoC.
  - _Relies on:_ more than 5,000 audit targets; about 2,000+ candidate findings; 948 confirmed LPE vulnerabilities; Linux kernel ~40 million lines of code _(as of 2026-11-23)_
- Dynamic validation, a runnable script that takes an unprivileged user to root, is the bar for counting a finding. This separates real results from 'the model thinks it found something'.
  - _Relies on:_ exploit demo on a small VM running latest Ubuntu _(as of 2026-11-23)_
- Adversarial patch review has the model try to re-exploit the vulnerability against its own fix. This caught flaws in both AI-generated and human-expert-written patches.
- Patch generation does automatic variant analysis, so one patch can fix several variants. Bugs are therefore counted by patch (948) rather than by exploit (more than 1,000) to reflect maintainer effort, although patching at a common sink can cause performance regressions.
  - _Relies on:_ more than 1,000 exploits; 948 patches _(as of 2026-11-23)_
- Maintainer feedback shaped the pipeline iteratively. Outputs follow kernel conventions, per-project instructions are added where needed, issues already patched or publicly discussed are deduplicated, and every patch is human-reviewed before upstreaming.
- A pipeline dashboard tracks token usage and API credit spend per stage and lets reviewers drill into each finding's report and suggested patch.

## Tools, models & APIs mentioned

- **GPT-6 Cyber** (model)
- **Linux kernel** (other)
- **Ubuntu** (other)

## How this applies to AX / design systems

The dashboard is a useful reference for an agent-supervision UI: a stage funnel (targets to candidates to validated), per-stage token and cost meters, and drill-down into finding reports with suggested patches gated by human approval. The 'runnable proof' standard and the adversarial self-check suggest trust signals an AX design could surface, such as verified-vs-unverified badges on agent output. Otherwise the relevance to design systems or developer portals is limited.

_Relevance 2/5: This is mainly a security research case study, but its dashboard, human-review gate and maintainer-centred output design offer indirect lessons for supervising agents at scale._

## Best moments

- [1:31](https://www.youtube.com/watch?v=MpsO8Ds8uyo&t=91s): Explains the analyst-agent and triage-agent pipeline stages
- [2:35](https://www.youtube.com/watch?v=MpsO8Ds8uyo&t=155s): Demo of the exploit and walkthrough of the pipeline dashboard with cost tracking
- [5:14](https://www.youtube.com/watch?v=MpsO8Ds8uyo&t=314s): How variant analysis complicates bug counting and how maintainers' effort shapes it
- [10:21](https://www.youtube.com/watch?v=MpsO8Ds8uyo&t=621s): Adversarial testing of patches catches flaws in both AI and human fixes
