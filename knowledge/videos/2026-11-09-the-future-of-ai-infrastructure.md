---
title: The Future of AI Infrastructure
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=pabDkNR7jIs
video_id: pabDkNR7jIs
published: '2026-11-09'
duration: '39:51'
topics:
- infra-cost
- ai-security
- agents
- mcp-tools
- agent-memory
- model-releases
relevance: 2
status: active
superseded_by: []
---

# The Future of AI Infrastructure

[![The Future of AI Infrastructure](../assets/thumbs/pabDkNR7jIs.webp)](https://www.youtube.com/watch?v=pabDkNR7jIs)

**Google Cloud Tech** · 2026-11-09 · 39:51 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=pabDkNR7jIs)

## Summary

A Google Cloud keynote-style livestream in which Amin Vahdat and Mark Lohmeyer present the AI Hypercomputer stack for 24/7 agent workloads, from eighth-generation TPU variants and Project Suncatcher orbital TPUs to open serving software and agent runtimes. The core argument is that agents turn inference into long, stateful, often-idle loops with huge input contexts, which requires new silicon (TPU 8t/8i/8x/8i Max), KV-cache-aware serving (llm-d, TPU sync, GKE Inference Gateway) and sandboxed pausable runtimes (Agent Compute Engine, agent substrate). The main takeaway is that Google is positioning infrastructure, isolation and governance (agent gateway, registry, identity, observability) as first-class primitives for agents that pause for tools and human approvals and resume days later.

## Key insights

- Agent workloads invert human traffic: short human prompts with long answers become massive agent input contexts (system instructions, tool definitions, history), so prefix-cache-aware routing and disaggregated prefill/decode serving matter more than raw token speed.
  - _Relies on:_ llm-d 1.0 integrated into GKE Inference Gateway 1.0; prefix cache aware routing and disaggregated serving; three-tier KV cache offloading across memory, host CPU and storage _(as of 2026-11-09)_
- Google claims agent-driven traffic grew more than 7,800% in a year and inference is now 50–70% of AI compute, up from 40% two years ago.
  - _Relies on:_ agent traffic up >7,800% over past year; inference 50-70% of AI compute vs 40% two years ago; forecast: global token demand 24x by 2030, >120 quadrillion tokens/month _(as of 2026-11-09)_
- Agent Compute Engine pauses a microVM the moment an agent goes idle (waiting on a tool or human reply) and snapshots memory and disk so it can resume days, weeks or a month later with context intact; it underpins Gemini's universal agent.
  - _Relies on:_ Agent Compute Engine; microVMs on Cloud Hypervisor, Rust hypervisor; thousands of VMs per host; GCS FUSE mounted data, Hyperdisk storage _(as of 2026-11-09)_
- Agent sandboxes hold zero hardcoded credentials; identity is injected externally and egress is enforced via domain allow lists managed outside the microVM by an agent gateway.
  - _Relies on:_ agent gateway with custom domain allow lists; cryptographically verified IDs injected outside the environment; Titanium IPUs offload networking and encryption _(as of 2026-11-09)_
- Google's cross-environment agent governance model combines agent gateway, agent registry (approved tools and MCP servers), agent identity, agent observability and token management for spend attribution and budget guardrails.
  - _Relies on:_ agent registry for approved tools and MCP servers; token management embedded in agent gateway _(as of 2026-11-09)_
- Google is donating agent substrate, an open-source Kubernetes-based agent sandbox runtime with subsecond lifecycle control and state persistence, to the CNCF.
  - _Relies on:_ agent substrate donated to Cloud Native Computing Foundation _(as of 2026-11-09)_
- New eighth-gen TPU variants target agent stages: TPU 8x for confidential inference with hardware PCIe encryption and attestation, and TPU 8i Max with 384GB HBM and 17.2TB/s bandwidth for massive context and higher agent concurrency.
  - _Relies on:_ TPU 8x: 12.6 PFLOPs FP4, 216GB HBM, AMD hosts; TPU 8i Max: 384GB HBM, 17.2TB/s HBM bandwidth, 768MB SRAM; TPU 8i: 288GB HBM, Boardfly topology 16 to 7 hops, up to 80% better perf/$ _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **Cloud TPU 8t** 8th gen (product)
- **Cloud TPU 8i** 8th gen (product)
- **TPU 8x** (product)
- **TPU 8i Max** (product)
- **TorchTPU** (framework)
- **vLLM** (framework)
- **SGLang** (framework)
- **llm-d** 1.0 (framework)
- **GKE Inference Gateway** 1.0 (product)
- **TPU sync** (product)
- **Agent Compute Engine** (product)
- **agent substrate** (framework)
- **Gemini** (model)
- **NVIDIA Vera Rubin (A5 instances)** (product)
- **Axion** (product)
- **Model Context Protocol** (protocol)
- **Kubernetes** (framework)

## How this applies to AX / design systems

Only indirectly relevant: the infrastructure framing that agents pause for seconds to months while awaiting tool results or human approval validates designing explicit paused/waiting/resumed states in an AX status component and an approval-queue UI. The governance primitives (agent registry of approved MCP servers, agent identity, token budget guardrails) suggest admin-console and developer-portal docs patterns, e.g. a per-agent spend and permission panel. Little here affects Lit components or design tokens directly.

_Relevance 2/5: Mostly hardware and serving infrastructure news; only the agent pause/resume, human-in-the-loop and governance concepts indirectly inform agentic UX design._

## Best moments

- [19:07](https://www.youtube.com/watch?v=pabDkNR7jIs&t=1147s): Why agents differ from search: loops, subagents, millions of tokens and growth stats
