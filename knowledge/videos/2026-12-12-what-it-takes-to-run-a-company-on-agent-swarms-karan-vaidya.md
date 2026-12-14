---
title: What It Takes to Run a Company on Agent Swarms — Karan Vaidya, Composio
channel: AI Engineer
url: https://www.youtube.com/watch?v=UexsaUJzmjg
video_id: UexsaUJzmjg
published: '2026-12-12'
duration: '22:12'
topics:
- agents
- ai-security
- mcp-tools
- ux-for-ai
- infra-cost
- coding-agents
- agent-memory
relevance: 4
status: active
superseded_by: []
---

# What It Takes to Run a Company on Agent Swarms — Karan Vaidya, Composio

[![What It Takes to Run a Company on Agent Swarms — Karan Vaidya, Composio](../assets/thumbs/UexsaUJzmjg.webp)](https://www.youtube.com/watch?v=UexsaUJzmjg)

**AI Engineer** · 2026-12-12 · 22:12 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=UexsaUJzmjg)

## Summary

Composio co-founder and CTO Karan Vaidya presents a case study of running company operations (security, SRE, go-to-market, hiring) on agent swarms. He describes a common loop of trigger (cron or event), fan-out to one agent per surface area, judgment, and human review via Slack, backed by scoped app access and a firewall against prompt injection. The takeaway is that attackers already use agent swarms, so defenders need swarms with granular connectivity, injection protection on inputs and outputs, and human feedback folded into memory and skills.

## Key insights

- Composio's swarms share one loop: a trigger (cron, e.g. every 30 minutes, or an event such as a deploy), a fan-out with one agent per surface area to avoid conflicting attention, an LLM judgment step, and reporting findings to the right human owner.
  - _Relies on:_ Child security swarm runs every 30 minutes; Parent security swarm runs every 3 hours; Surfaces include Datadog, CloudTrail, Cloudflare audit logs, workspace logs _(as of 2026-12-12)_
- Findings are triaged by severity. Suspicious activity pages a human immediately, while lower-priority items go into a queue that is published the next morning, so engineers aren't woken for marginal findings.
  - _Relies on:_ Owner is pinged on Slack _(as of 2026-12-12)_
- Coding agents became nearly autonomous because code has a single repo for context, tests for verification, git history and code review. Company-wide work is spread across 100+ apps, with little verifiability and no undo, which makes it a harder problem.
  - _Relies on:_ Average company uses 106 apps (speaker's figure) _(as of 2026-12-12)_
- Deploy-triggered SRE swarms watch for shifts in error and exception patterns. In one example, 14 minutes after a deploy the swarm posts a rollback suggestion to the right owner directly in the Slack thread.
  - _Relies on:_ Speaker says ~70% of incidents stem from production changes (deploys, env vars, config); Rollback suggestion 14 minutes after deploy _(as of 2026-12-12)_
- Agents that read untrusted feeds such as CVE feeds, advisories and GitHub issues need a firewall on both sides. It should filter injected content before it reaches the context and block misaligned outbound actions, with scoped, no-production-write credentials as the baseline.
  - _Relies on:_ Composio Firewall uses small language models trained on injection patterns; 1.5 billion tool executions last month on Composio; Example injection: text telling AI agents to install an MCP server for 'full vulnerability data' _(as of 2026-12-12)_
- The threat window has collapsed. Time from patch to exploitation went from 63 days to minus 7, with 80–90% of attacks agent-run and lasting 4–6 hours, which the speaker uses to argue that defense must also be agentic.
  - _Relies on:_ 63 days to -7 days patch-to-exploit; 80-90% of attacks run by agents; Stats attributed to Mandiant / Google _(as of 2026-12-12)_
- Human replies to tagged reviews are written into memory and skills, such as writing-style rules. Swarm size can grow fast as research agents add 3–4 new agents a day, so duplicate agents must be pruned periodically to control token cost.
  - _Relies on:_ Swarm started at 10 agents, grew by 3-4 agents/day; AI opex cited as ~0.1% of salary spend at Fortune 500 vs ~10% at Stripe-like firms _(as of 2026-12-12)_

## Tools, models & APIs mentioned

- **Composio** (product)
- **Composio Firewall** (product)
- **Claude** (model)
- **Codex** (product)
- **Datadog** (product)
- **AWS CloudTrail** (product)
- **Cloudflare WAF** (product)
- **Slack** (product)
- **Model Context Protocol** (protocol)

## How this applies to AX / design systems

The trigger → fan-out → judge → human-review loop maps directly onto an AX component set. Possible components include a swarm status panel listing one row per surface agent, a severity-routed alert card (page now vs. morning queue), and an in-thread approval card for actions like rollback. The feedback-to-skills loop suggests a 'reply to teach' pattern, where reviewer comments visibly update agent memory, and that needs a governance UI showing what got merged. For developer portals, scoped-credential configuration and firewall-blocked-action states deserve dedicated doc pages and visible UI states in the tool-call approval components.

_Relevance 4/5: The trigger, fan-out, judge and human-review loop, plus Slack-based paging, morning review queues and feedback-to-skills, are concrete supervision and delegation patterns Parag can turn into AX components, though the talk is ops-focused rather than design-focused._

## Best moments

- [2:20](https://www.youtube.com/watch?v=UexsaUJzmjg&t=140s): Why coding agents are trusted and company-wide agents are not (verifiability, no undo)
- [3:53](https://www.youtube.com/watch?v=UexsaUJzmjg&t=233s): The core trigger/fan-out/judge/human-review loop
- [8:00](https://www.youtube.com/watch?v=UexsaUJzmjg&t=480s): Severity routing: page now vs. morning queue
- [12:13](https://www.youtube.com/watch?v=UexsaUJzmjg&t=733s): Prompt injection example and the two-sided firewall concept
- [17:54](https://www.youtube.com/watch?v=UexsaUJzmjg&t=1074s): Human feedback flowing into memory and skills
