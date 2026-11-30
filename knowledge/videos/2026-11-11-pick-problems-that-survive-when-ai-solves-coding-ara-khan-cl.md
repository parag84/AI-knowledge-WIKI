---
title: Pick Problems That Survive When AI Solves Coding - Ara Khan, Cline
channel: AI Engineer
url: https://www.youtube.com/watch?v=iK9gmxXyBR0
video_id: iK9gmxXyBR0
published: '2026-11-11'
duration: '26:49'
topics:
- coding-agents
- evals
- agents
- infra-cost
- startups-product
- ai-security
- model-releases
relevance: 2
status: active
superseded_by: []
---

# Pick Problems That Survive When AI Solves Coding - Ara Khan, Cline

[![Pick Problems That Survive When AI Solves Coding - Ara Khan, Cline](../assets/thumbs/iK9gmxXyBR0.webp)](https://www.youtube.com/watch?v=iK9gmxXyBR0)

**AI Engineer** · 2026-11-11 · 26:49 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=iK9gmxXyBR0)

## Summary

A talk by Ara Khan, founding engineer at Cline, on recursively self-improving (RSI) coding agents and what they mean for engineering careers. He demos a 17-hour autonomous loop where GPT 5.6 ran Terminal Bench 2.1 evals of Kimi K3 inside Cline, bucketed failures and edited the harness itself, then extends the idea to kernels, post-training and even hardware firmware. The takeaway is to pick problems that benefit from model scale but are not wiped out by the next model release, ideally ones that sit inside the improvement loop.

## Key insights

- Cline built an autonomous harness hill-climbing loop: a meta-agent runs the benchmark, buckets failures (loop detection, background processes running too long, file index issues), edits the harness and reruns. Running it for 17 hours produced genuine score improvements without human intervention.
  - _Relies on:_ Meta agent: GPT 5.6; Model under test: Kimi K3 in Cline; Benchmark: Terminal Bench 2.1; Run duration: 17 hours; Each eval run takes about an hour _(as of 2026-11-11)_
- Harness quality materially changes benchmark scores. Cline initially got 77.5% with Kimi K3 on Terminal Bench 2.1, while the model release paper claimed 85% or more, which is what motivated the harness optimization.
  - _Relies on:_ Kimi K3 + Cline: 77.5% on Terminal Bench 2.1; Release paper claim: 85%+ _(as of 2026-11-11)_
- Agent evals should run each task in its own parallel sandbox, with independent graders tracking turns, tokens, latency, tool calls and trajectory, plus checks for reward hacking and looking up solutions online.
  - _Relies on:_ Terminal Bench 2.1 has 89 tasks run as 89 parallel containers; Example task timeout ~45 minutes _(as of 2026-11-11)_
- Khan warns that real-time self-improvement tends to over-index on specific problems. Harness changes should be justified by broad applicability across many tasks, not tuned to single failures.
- Khan cites an OpenAI post in which the model autonomously rewrote its own production kernels. The claimed result was 20% lower end-to-end serving cost and 15% higher token generation efficiency.
  - _Relies on:_ GPT 5.6; 20% lower serving cost; 15% higher token generation efficiency _(as of 2026-11-11)_
- Every human correction to an agent marks a capability delta that post-training can target. Anything with a verifiable loop, including hardware firmware, STT model choice and tool calls, can be optimized automatically overnight.
  - _Relies on:_ Hardware demo used an OpenRouter key given to a coding agent _(as of 2026-11-11)_
- His career advice is to avoid projects that scale alone will solve, such as thin vertical agent wrappers that are one model release from obsolescence. Instead, work on problems that benefit from scale and ideally sit within the improvement pipeline: data, inference, post-training, hardware.

## Tools, models & APIs mentioned

- **Cline** (product)
- **Terminal Bench** 2.1 (other)
- **Kimi K3** (model)
- **GPT** 5.6 (model)
- **AutoGen** (framework)
- **OpenRouter** (api)
- **Nemotron** (model)
- **MCP** (protocol)

## How this applies to AX / design systems

Indirect at best. The eval anatomy (turns, tokens, latency, tool calls, trajectory, failure buckets) is a useful model for designing an agent run-report or trajectory-inspector component in an AI component library. The "human correction as signal" framing could inform feedback and correction UI patterns in AX. Otherwise it is career and infra commentary rather than design guidance.

_Relevance 2/5: Mostly about eval-driven harness self-improvement and career strategy for engineers, with little direct bearing on agentic UX, design systems or developer portals._

## Best moments

- [3:23](https://www.youtube.com/watch?v=iK9gmxXyBR0&t=203s): Kimi K3 scoring 77.5% vs the claimed 85%, which motivated harness optimization
- [9:31](https://www.youtube.com/watch?v=iK9gmxXyBR0&t=571s): Anatomy of an agent eval suite: sandboxes, graders, metrics
- [12:05](https://www.youtube.com/watch?v=iK9gmxXyBR0&t=725s): 17-hour autonomous hill-climbing loop and the failures it found
- [16:58](https://www.youtube.com/watch?v=iK9gmxXyBR0&t=1018s): Human corrections as capability deltas for post-training
- [24:20](https://www.youtube.com/watch?v=iK9gmxXyBR0&t=1460s): Advice on picking problems that survive model releases
