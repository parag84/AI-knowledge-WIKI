---
title: How to use ClusterNetworkPolicy in GKE to secure network access across your
  cluster
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=pnP8bOq4AOw
video_id: pnP8bOq4AOw
published: '2026-11-30'
duration: '5:58'
topics:
- ai-security
relevance: 1
status: active
superseded_by: []
---

# How to use ClusterNetworkPolicy in GKE to secure network access across your cluster

[![How to use ClusterNetworkPolicy in GKE to secure network access across your cluster](../assets/thumbs/pnP8bOq4AOw.webp)](https://www.youtube.com/watch?v=pnP8bOq4AOw)

**Google Cloud Tech** · 2026-11-30 · 5:58 · relevance 1/5 · [Watch on YouTube](https://www.youtube.com/watch?v=pnP8bOq4AOw)

## Summary

A short Google Cloud Tech explainer on ClusterNetworkPolicy in GKE, which lets cluster administrators set cluster-wide network rules beyond namespace-scoped NetworkPolicy. It walks through the four-step evaluation flow (admin tier, network policy tier, baseline tier, default allow), the Accept/Deny/Pass actions, and a zero-trust example with priorities. The takeaway is to put non-negotiable guardrails and DNS access in the admin tier, a default deny in the baseline tier, and let developers self-serve with standard NetworkPolicies in between.

## Key insights

- Packets in GKE are evaluated in order: admin tier (ClusterNetworkPolicy), then the network policy tier (standard and FQDN NetworkPolicies), then the baseline tier (ClusterNetworkPolicy), and finally the Kubernetes default of implicitly allowing all traffic.
  - _Relies on:_ GKE ClusterNetworkPolicy has Admin and Baseline tiers; Default Kubernetes behaviour allows all traffic if no policy decides _(as of 2026-11-30)_
- ClusterNetworkPolicy adds explicit Accept, Deny and Pass actions. Accept and Deny are final, while Pass skips the remaining admin rules and delegates the decision to namespace-level NetworkPolicy.
  - _Relies on:_ Standard NetworkPolicy can only allow traffic; Actions: Accept, Deny, Pass _(as of 2026-11-30)_
- Zero-trust recipe: an admin-tier priority-10 Deny isolates the sensitive namespace, a priority-20 Accept guarantees kube-dns on port 53, and a baseline-tier priority-100 Deny blocks all ingress. Developers then open specific ingress with standard NetworkPolicies, which are evaluated before the baseline tier.
  - _Relies on:_ kube-dns port 53; Example priorities 10, 20, 100 _(as of 2026-11-30)_
- Priority runs from 0 to 1000, and a lower number means higher precedence. Within a single policy, rules are evaluated top to bottom and evaluation stops at the first match.
  - _Relies on:_ Priority range 0-1000 _(as of 2026-11-30)_
- Match on named ports (for example HTTP web) instead of hardcoded numbers like 8080, so policies survive container port changes. Use the networks peer type in egress rules to allow or block external CIDR ranges.
  - _Relies on:_ networks peer type for CIDR egress _(as of 2026-11-30)_

## Tools, models & APIs mentioned

- **Google Kubernetes Engine** (product)
- **ClusterNetworkPolicy** (other)
- **Kubernetes NetworkPolicy** (other)
- **kube-dns** (other)

## How this applies to AX / design systems

This barely applies to Parag's work. The only loose analogy is the tiered admin/delegate/baseline governance model, which mirrors how design system tokens can be locked by a platform team, overridden by product teams, and backed by fallback defaults.

_Relevance 1/5: This is Kubernetes network security configuration with no bearing on agentic UX, design systems or developer portal design._

## Best moments

- [1:38](https://www.youtube.com/watch?v=pnP8bOq4AOw&t=98s): Four-step packet evaluation flow across tiers
- [2:39](https://www.youtube.com/watch?v=pnP8bOq4AOw&t=159s): Accept, Deny and Pass actions explained
- [3:09](https://www.youtube.com/watch?v=pnP8bOq4AOw&t=189s): Zero-trust cluster walkthrough with priorities
- [4:11](https://www.youtube.com/watch?v=pnP8bOq4AOw&t=251s): Three pro tips: priorities, named ports, CIDR egress
