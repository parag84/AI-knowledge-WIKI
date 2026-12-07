---
title: Build a Coding Agent Harness From an Empty Loop — Tejas Kumar, IBM
channel: AI Engineer
url: https://www.youtube.com/watch?v=hUCn9ZnXujQ
video_id: hUCn9ZnXujQ
published: '2026-12-03'
duration: '1:01:19'
topics:
- agents
- mcp-tools
- coding-agents
- agent-memory
- infra-cost
- ux-for-ai
- ai-security
- evals
- startups-product
relevance: 4
status: active
superseded_by: []
---

# Build a Coding Agent Harness From an Empty Loop — Tejas Kumar, IBM

[![Build a Coding Agent Harness From an Empty Loop — Tejas Kumar, IBM](../assets/thumbs/hUCn9ZnXujQ.webp)](https://www.youtube.com/watch?v=hUCn9ZnXujQ)

**AI Engineer** · 2026-12-03 · 1:01:19 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=hUCn9ZnXujQ)

## Summary

A live-coded workshop by Tejas Kumar (IBM) that builds a coding agent harness in TypeScript from an empty while-loop, adding tools, a tool registry, guardrails, context management/caching, and phases/subagents. He shows each failure mode first (no file access, a runaway Python rewrite, deleting the repo), then fixes it, and finally swaps in a local IBM Granite model and browser tools to show which parts are reusable. The takeaway is that a harness is three things (tools, context primitives, guardrails), that the tool registry, permission gates, phases and budgets are domain-specific and worth owning, and that durable execution is what you'd buy.

## Key insights

- Every harness reduces to three components: tools, context primitives and guardrails. Tejas collapsed his earlier six-component model to these three.
  - _Relies on:_ Earlier version presented at AI Engineer Europe in March listed six components _(as of 2026-12-03)_
- Guardrails come in two kinds: a usage budget (max steps and tokens per task) and a permission gate. The gate asks the user before any tool on an 'ask first' list runs, and if the user declines it returns an error telling the model the person said no and to ask what to do instead.
  - _Relies on:_ Limits used: 25 steps per task, 300k tokens per task (input+output) _(as of 2026-12-03)_
- Tool results should be capped by the harness. Oversized results are truncated with a message telling the agent to request a smaller slice, which he frames as 'agent experience' (the harness talking to the agent).
- Auto-compact before cost cliffs rather than near the window limit. He compacts at 90k input tokens because, he says, Haiku pricing rises 5x past 100k prompt tokens.
  - _Relies on:_ Anthropic compaction API version referred to as 'Compact 2026'; Model used: Claude Haiku 5.5; Claimed 5x price increase above 100k prompt tokens _(as of 2026-12-03)_
- Ephemeral prompt caching on a multi-turn agent loop cut cost roughly 2-3x in his side-by-side demo (identical prompt and model).
  - _Relies on:_ cache_control type ephemeral (Anthropic API); Uncached run: ~28,072 prompt tokens, ~2 cents; Cached run total spend shown as 0.08 vs 0.2 _(as of 2026-12-03)_
- Splitting a long-horizon task into phases or subagents, each with a clean context plus a lead agent that aggregates notes, sharply improves success. In his own research, a 120-step task went from about 29% success in one loop to 85% with 10 phases of 12 tasks.
  - _Relies on:_ 120-step task; 29% single-loop success vs 85% with phases; 10 phases x 12 tasks _(as of 2026-12-03)_
- Build vs buy: build the tool registry, permission gates, phases and budgets because they encode your domain. Buy the durable loop execution (Temporal, Inngest, Restate, or Claude Managed Agents, which is in beta as harness-as-a-service).
  - _Relies on:_ Claude Managed Agents accessed via client.beta _(as of 2026-12-03)_

## Tools, models & APIs mentioned

- **Anthropic SDK** (sdk)
- **Claude Haiku** 5.5 (model)
- **Claude Managed Agents** beta (api)
- **IBM Granite** 4 tiny (model)
- **Ollama** (product)
- **Claude Code** (product)
- **Codex** (product)
- **Pi** (product)
- **IBM Bob** (product)
- **Vercel AI SDK** (sdk)
- **Temporal** (product)
- **Inngest** (product)
- **Restate** (product)
- **SourceTree** (product)

## How this applies to AX / design systems

The 'ask first' gate and the refusal message sent back to the model define the contract for an approval component in an AI component library. Spec its states (pending, approved, denied with reason, follow-up question) and pair it with a budget/usage meter showing steps and tokens against limits. The phases pattern suggests a phase-progress or subagent-timeline component so users can supervise long tasks, and the truncated-tool-result notice could be surfaced as a collapsible tool-call card. For developer portals, the tool registry shape (name, description, input schema, execute) and the build-vs-buy matrix make a good structure for a 'build your own agent' docs page.

_Relevance 4/5: The permission gates, refusal messages back to the model, and build-vs-buy split map directly onto AX approval and supervision UI, though it is engineering-focused rather than design-focused._

## Best moments

- [3:21](https://www.youtube.com/watch?v=hUCn9ZnXujQ&t=201s): Three components of every harness: tools, context, guardrails
- [17:49](https://www.youtube.com/watch?v=hUCn9ZnXujQ&t=1069s): Agent loop inside harness loop; tool_use/tool_result cycle explained
- [27:40](https://www.youtube.com/watch?v=hUCn9ZnXujQ&t=1660s): Guardrails code: budgets plus permission gate, and how refusal is fed back to the model
- [33:37](https://www.youtube.com/watch?v=hUCn9ZnXujQ&t=2017s): Context management: result caps, 90k auto-compaction, ephemeral caching
- [43:13](https://www.youtube.com/watch?v=hUCn9ZnXujQ&t=2593s): Phases/subagents research: 29% vs 85% success
