---
title: Why would I ever Fine-Tune a Model? - Ariel Shulman, Nvidia
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=ff5o3F_SKO0
video_id: ff5o3F_SKO0
published: '2026-11-26'
duration: '22:23'
topics:
- evals
- agents
- mcp-tools
- startups-product
- ux-for-ai
- infra-cost
- rag
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# Why would I ever Fine-Tune a Model? - Ariel Shulman, Nvidia

[![Why would I ever Fine-Tune a Model? - Ariel Shulman, Nvidia](../assets/thumbs/ff5o3F_SKO0.webp)](https://www.youtube.com/watch?v=ff5o3F_SKO0)

**Agentic AI Foundation** · 2026-11-26 · 22:23 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=ff5o3F_SKO0)

## Summary

A conference talk by Ariel Shulman arguing that post-training (LoRA SFT) on enterprise-style data is now practical for teams outside labs because ground truth can be synthesized rather than inferred. She walks through why agents fail on enterprise data (missing data, unconnected systems, null fields), why prompts, bigger models and 'skills' only shift cost to inference, and why real or LLM-faked enterprise data is unusable for training, then introduces Era, a seeded company simulator that plants ground truth and messy records behind vendor-compatible APIs and MCP servers. The takeaway is that with planted answers you can grade agents programmatically, including on 'I don't know', and a small LoRA run on a single GPU node measurably improved abstention and context use.

## Key insights

- For questions whose answer is absent from company records, unavailable to the agent, or returned as null, the only correct agent response is 'I don't know', and agents commonly misread null fields as answers (e.g. a null credit rating reported as 'unrated, low risk').
  - _Relies on:_ Example: HubSpot returns null for credit rating; agent concludes 'unrated low risk' _(as of 2026-11-26)_
- Paying for a bigger model often only buys a more convincing guess: a 70B model found an invoice on S3 and reported it as MRR (~12K) where an 8B model said zero, at about 4.5x the cost.
  - _Relies on:_ 8B vs 70B parameter models; ~4.5x higher cost for the larger model; Invoice value ~12K misreported as MRR _(as of 2026-11-26)_
- Prompts and 'skills' (encapsulated, reusable, testable prompts) shift quality cost to inference, paid on every request, while training is paid once; the speaker argues current skills are closer to 'notes' than true skills.
- LLM-generated synthetic enterprise data is too clean for training: it lacks nulls, legacy fields, duplicates, skew and cross-system disagreement, and rarely reaches a scale that forces pagination and aggregation.
- Train and test sets must be disjoint or you measure memory instead of skill; a tell is a correct answer produced with zero tool calls. Era uses seeds so the same seed reproduces a byte-identical company and different seeds give disjoint datasets.
  - _Relies on:_ Era generation is seed-controlled and deterministic _(as of 2026-11-26)_
- Planting the ground truth first and then generating records around it (including contradictory ones and deliberately omitted records) enables exact-match programmatic grading with no LLM judge or human labeler, including grading of 'I don't know'.
  - _Relies on:_ Era exposes vendor-compatible APIs and MCP servers; Era is free for builders _(as of 2026-11-26)_
- A LoRA SFT run on one GPU node with a few hundred examples from the model's own good runs (about a third teaching abstention) improved holding back on absent answers, eliminated misformatted answers, and stopped context overruns, but empty-field cases only improved from 0 to 2 out of 6.
  - _Relies on:_ Single GPU node (8xH100 per description); Under $500 and ~30x cheaper than a frontier model per description; Empty-field score 0/6 to 2/6 _(as of 2026-11-26)_

## Tools, models & APIs mentioned

- **Era** (product)
- **LoRA** (other)
- **HubSpot** (product)
- **Salesforce** (product)
- **Model Context Protocol** (protocol)
- **Gong** (product)
- **Zendesk** (product)
- **Jira** (product)
- **Slack** (product)

## How this applies to AX / design systems

The talk's taxonomy of failures (no data, unconnected system, null field) maps directly onto agent answer states an AI component library should render: a first-class 'I don't know / data not found' response component that names which source was missing or returned null, rather than a confident answer card. Citation and tool-call UI could surface when an answer came with zero tool calls or from a proxy source (an invoice standing in for MRR), helping users calibrate trust. For developer portals, Era-style seeded sandboxes with vendor-compatible APIs and MCP servers suggest a pattern for 'try it' environments with realistic pagination and messy data.

_Relevance 3/5: Mostly about training and evaluating agents on synthetic enterprise data, but its framing of 'I don't know' as the correct answer and of absent-data failures is useful background for designing trustworthy agent UX._

## Best moments

- [1:04](https://www.youtube.com/watch?v=ff5o3F_SKO0&t=64s): Three ways agents get enterprise answers wrong, with null-as-answer example
- [2:38](https://www.youtube.com/watch?v=ff5o3F_SKO0&t=158s): Bigger model just produces a more convincing guess at 4.5x cost
- [4:11](https://www.youtube.com/watch?v=ff5o3F_SKO0&t=251s): Argument that 'skills' are really notes
- [19:05](https://www.youtube.com/watch?v=ff5o3F_SKO0&t=1145s): Plant ground truth first, then grade with code, including 'I don't know'
- [20:24](https://www.youtube.com/watch?v=ff5o3F_SKO0&t=1224s): LoRA results: abstention, formatting, context use, empty fields 2/6
