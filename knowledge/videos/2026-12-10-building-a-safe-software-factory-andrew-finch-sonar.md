---
title: Building a Safe Software Factory — Andrew Finch, Sonar
channel: AI Engineer
url: https://www.youtube.com/watch?v=c3Zw3I_aowU
video_id: c3Zw3I_aowU
published: '2026-12-10'
duration: '14:40'
topics:
- coding-agents
- agents
- ux-for-ai
- ai-security
- evals
- infra-cost
- agent-memory
- rag
relevance: 3
status: active
superseded_by: []
---

# Building a Safe Software Factory — Andrew Finch, Sonar

[![Building a Safe Software Factory — Andrew Finch, Sonar](../assets/thumbs/c3Zw3I_aowU.webp)](https://www.youtube.com/watch?v=c3Zw3I_aowU)

**AI Engineer** · 2026-12-10 · 14:40 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=c3Zw3I_aowU)

## Summary

A short AI Engineer talk by Andrew Finch, staff engineer on Sonar's AI code review product Gitar (transcribed as "Guitar"), on making an AI-driven "software factory" trustworthy. He proposes defense in depth through four loops: PR checks with evidence-based merge gates, post-deploy verification, continuous maintenance scans, and a shared knowledge loop that feeds all agents. The takeaway is that the factory "runs dim, not dark": automation can auto-approve and auto-merge low-risk work, while humans audit risky changes, handle incidents, review architecture and supply product intent.

## Key insights

- Automation follows the bottleneck. Once coding agents automated building, the bottleneck moved to review, and AI is now being applied to every SDLC stage (review, rollout, triage, monitoring, planning).
  - _Relies on:_ Sonar CEO quote: "code is abundant, confidence is not" _(as of 2026-12-10)_
- Widen PR review beyond tests and code review to include functional validation against the ticket, team rules, accumulated knowledge, cross-repo and cross-PR conflict checks, security scans, browser-based end-to-end testing, and blast-radius risk scoring (low/medium/high).
- Gate merges on recorded evidence, not on the fact that a check ran or passed. That evidence includes review findings, quality-gate results, vulnerabilities and risk level, checked against team-defined mergeability criteria and recorded on the PR.
- Teams with strong evidence gates progressively delegate trust. They move from auto-blocking merges to auto-approving, and in some cases auto-merging, low-risk PRs, which frees human reviewers to focus on high-risk changes.
- Post-deploy verification is still early stage. Agents read logs, traces and metrics to decide whether to widen a rollout, roll back or flip a feature flag, and AI helps root-cause outages.
- A scheduled maintenance loop catches what PR review cannot. Examples are rules added after merge, newly published vulnerabilities, and slow drift in duplication or complexity; when it finds an issue it opens remediation PRs.
- A curated knowledge loop gathers docs, specs, business decisions, and lessons from past reviews and outages, and feeds them to every agent. This should get coding agents right the first time more often and cut down on review laps.

## Tools, models & APIs mentioned

- **Gitar (Sonar AI code review)** (product)

## How this applies to AX / design systems

The risk-tiered delegation model (block, auto-approve, auto-merge by risk level) maps directly onto AX approval UI. It suggests a component pattern where an agent action shows a risk badge plus an evidence panel (findings, gates, blast radius) before the human approves. The "dim, not dark" framing gives a useful vocabulary for supervision dashboards that surface only high-risk items to humans. For design systems, a maintenance loop that scans for component drift or token misuse and opens remediation PRs would be a concrete experiment.

_Relevance 3/5: This is useful background on risk-tiered delegation and evidence-based trust in agentic dev pipelines, but it covers engineering process rather than UX, design systems or portals._

## Best moments

- [2:38](https://www.youtube.com/watch?v=c3Zw3I_aowU&t=158s): Automation follows the bottleneck: the shift from coding to review
- [5:43](https://www.youtube.com/watch?v=c3Zw3I_aowU&t=343s): List of expanded PR checks, including risk assessment
- [7:53](https://www.youtube.com/watch?v=c3Zw3I_aowU&t=473s): Gating merges on evidence and progressive trust delegation to auto-approve and auto-merge
- [11:29](https://www.youtube.com/watch?v=c3Zw3I_aowU&t=689s): Knowledge loop feeding all agents
- [13:01](https://www.youtube.com/watch?v=c3Zw3I_aowU&t=781s): "Runs dim, not dark": where humans still intervene
