---
title: Training Your Own Agent Models With RL Is Now Practical - Jason Mancuso, Modal
channel: AI Engineer
url: https://www.youtube.com/watch?v=3nDMYV-QHLs
video_id: 3nDMYV-QHLs
published: '2026-11-09'
duration: '20:51'
topics:
- agents
- evals
- infra-cost
- startups-product
- coding-agents
relevance: 2
status: active
superseded_by: []
---

# Training Your Own Agent Models With RL Is Now Practical - Jason Mancuso, Modal

[![Training Your Own Agent Models With RL Is Now Practical - Jason Mancuso, Modal](../assets/thumbs/3nDMYV-QHLs.webp)](https://www.youtube.com/watch?v=3nDMYV-QHLs)

**AI Engineer** · 2026-11-09 · 20:51 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=3nDMYV-QHLs)

## Summary

Jason Mancuso of Modal argues that treating foundation models as swappable backends is a losing strategy for agent companies, and that teams with production agents already have the harness, evals and traces needed for reinforcement learning. He explains why RL generalizes better than SFT on recorded traces, presents a stable asynchronous RL recipe (GRPO plus masked importance sampling, score centering and top-p sampling with mask replay), and shows sparse weight-delta compression letting rollouts run across clouds, GPU types and quantizations. The takeaway is that owning your agent model via RL is now practical, with rollouts about 15% cheaper on heterogeneous hardware without destabilizing training.

## Key insights

- SFT on recorded production agent traces is brittle because multi-turn agents branch, so a deployed model may hit session branches never seen in training. RL lets the model explore those branches during training and generalizes better.
- A production agent harness plus any change-management signal (evals, A/B tests) is effectively an RL environment. Training tasks can be synthesized by mining production traces where the agent fails.
- Modal's stable async RL recipe is GRPO plus masked importance sampling for token-wise mismatch, score centering to remove accumulated drift, and top-p sampling with mask replay. Top-p makes the score-centering correction exact rather than approximate.
  - _Relies on:_ GRPO introduced by DeepSeek for DeepSeek R1; top-p values around 0.95-0.98; ablation on Qwen 3.6 35B MoE, code environments, evaluated on SWE-Bench Pro hard 51 subset _(as of 2026-11-09)_
- RL weight updates between steps are 100x to 1,000x sparse, so off-the-shelf compression cuts trainer-to-rollout weight traffic by about 1,000x. This lets inference GPUs live outside the training cluster.
  - _Relies on:_ agent RL typically uses roughly 2 inference GPUs per training GPU; Modal aggregates capacity across 15-20 providers; cluster scheduling easy up to 4-8 nodes, painful at 16-32 _(as of 2026-11-09)_
- Mixing rollout GPU types (B200, H100, A100, H200) and quantizations (BF16, FP8) introduced 4-5x more mismatch, yet training stayed as stable as the homogeneous B200 baseline. Rollouts were 15% cheaper without any per-GPU inference tuning.
  - _Relies on:_ 15% cheaper rollouts; 4-5x mismatch vs homogeneous; H200 pools at BF16 and FP8; built on Miles RL framework and SGLang _(as of 2026-11-09)_
- Vertical integration across the stack, including owning the model, is argued to be necessary for competing on task intelligence per dollar, as already seen in coding agents.

## Tools, models & APIs mentioned

- **Modal** (product)
- **Modal Sandboxes** (product)
- **GRPO** (other)
- **DeepSeek R1** (model)
- **Qwen** 3.6 35B MoE (model)
- **SWE-Bench Pro** (other)
- **Miles** (framework)
- **SGLang** (framework)
- **Claude** (model)
- **GPT** (model)

## How this applies to AX / design systems

This barely applies directly to AX or design system work. The one usable idea is that production traces and eval signals become training data. A developer-portal or agent UI that captures structured failure signals (thumbs down, approval rejections, tool-call corrections) makes it easier for an engineering team to mine RL tasks later, and that could be worth a note to the team.

_Relevance 2/5: This is an ML infrastructure talk about RL training of agent models, with only indirect bearing on agentic UX, design systems or developer portals._

## Best moments

- [3:35](https://www.youtube.com/watch?v=3nDMYV-QHLs&t=215s): Why RL beats SFT for branching multi-turn agent traces
- [4:44](https://www.youtube.com/watch?v=3nDMYV-QHLs&t=284s): Argument that harness + evals + production traces already form an RL environment
- [9:38](https://www.youtube.com/watch?v=3nDMYV-QHLs&t=578s): The stable async RL recipe laid out
- [14:58](https://www.youtube.com/watch?v=3nDMYV-QHLs&t=898s): Sparse weight deltas enabling 1,000x compression
- [17:34](https://www.youtube.com/watch?v=3nDMYV-QHLs&t=1054s): Mixed GPU types and quantizations with 15% cheaper rollouts
