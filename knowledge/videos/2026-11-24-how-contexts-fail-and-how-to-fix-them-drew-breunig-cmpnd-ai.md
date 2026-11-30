---
title: How Contexts Fail (and How to Fix Them) - Drew Breunig, cmpnd.ai
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=btuLWMpzwtI
video_id: btuLWMpzwtI
published: '2026-11-24'
duration: '43:17'
topics:
- agent-memory
- agents
- coding-agents
- mcp-tools
- ux-for-ai
- evals
relevance: 4
status: active
superseded_by: []
---

# How Contexts Fail (and How to Fix Them) - Drew Breunig, cmpnd.ai

[![How Contexts Fail (and How to Fix Them) - Drew Breunig, cmpnd.ai](../assets/thumbs/btuLWMpzwtI.webp)](https://www.youtube.com/watch?v=btuLWMpzwtI)

**Agentic AI Foundation** · 2026-11-24 · 43:17 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=btuLWMpzwtI)

## Summary

A conference talk by Drew Breunig (cmpnd.ai, DSPy team, author of O'Reilly's forthcoming Context Engineering Handbook) on how long agent contexts fail and how to fix them. He catalogs failure modes (poisoning, distraction, confusion, clash, plus newer ones like tool overfitting/'fighting the weights' and hyperfocus in long-horizon agents) and shows six fixes (augmentation, tool loadout, quarantine, pruning, offloading, summarization) implemented in a few lines of DSPy. The takeaway is that context is not free: move context assembly into deterministic harness code, reset context aggressively, and plan for strategic forgetting in memory systems.

## Key insights

- Bad examples accumulated in a conversation override explicit instructions: in the 'Do as I say, not as I do' paper, models told to answer in Russian but shown example replies in French followed the examples frequently, affecting every model tested. Iterative tweaking sessions (e.g. CSS on a component) seed exactly these bad examples.
  - _Relies on:_ Paper: 'Do as I say, not as I do'; Gemma 3 12B with three examples followed instructions less than half the time; Opus 4.6 also affected _(as of 2026-11-24)_
- Context poisoning persists once a wrong fact enters an agent's to-do list: Gemini 2.5 playing Pokémon Red chased iced tea (from the remake) instead of lemonade, and its paper's appendix notes looping after ~100K tokens.
  - _Relies on:_ Gemini 2.5 technical report; after 100,000 tokens it almost always started to loop _(as of 2026-11-24)_
- Six context fixes cover essentially all known remedies: augmentation (RAG/skills), tool loadout, quarantine (subagents), pruning, offloading (markdown/DB), and summarization/compaction. Tool loadout can be a cheap small model returning a per-tool boolean 'is this needed'.
  - _Relies on:_ One enterprise loaded 600 skills per engineer at startup; DSPy ReAct agent in ~12 lines; all fixes ~16 lines _(as of 2026-11-24)_
- Models trained for long-horizon persistence hyperfocus on subtasks; the effective fix is periodically wiping context while keeping environment state (files, plan), as in Anthropic's Memento harness, Microsoft's Fork and Flush, and 'Scaling discovery requires forgetting'. Compaction alone does not escape these 'idea basins'.
  - _Relies on:_ Memento deletes context every 1.5 hours; Fork and Flush (Microsoft Research); Speaker's warning point is ~200K tokens _(as of 2026-11-24)_
- Repetition and all-caps in system prompts signal 'fighting the weights': Claude Code's prompt repeats 'use parallel tool calls' many times because training environments were serial; weaker models also often miss Playwright MCP calls on first try because they were trained on different tools.
  - _Relies on:_ Playwright MCP server; Claude Code system prompt _(as of 2026-11-24)_
- Long-running personal agents' self-authored skills degrade over months as they accrue conflicting fixes, so the next context problem is memory requiring strategic forgetting.
  - _Relies on:_ Speaker ran a Hermes agent for 6 months _(as of 2026-11-24)_
- Anything not specified in the prompt yields the in-distribution default (e.g. purple gradients, Inter font, identical slide styles); framing and format of context cue what kind of answer comes back.
  - _Relies on:_ Slide shown by Claude Code developer at CAIS (Compound AI Systems) Summit, ACM _(as of 2026-11-24)_

## Tools, models & APIs mentioned

- **DSPy** (framework)
- **Claude Code** (product)
- **Codex** (product)
- **Gemini** 2.5 (model)
- **Gemini 1.5 Pro** 1.5 (model)
- **Llama 4 Scout** 4 (model)
- **Gemma 3 12B** 3 (model)
- **Claude Opus** 4.6 (model)
- **Claude Sonnet** 4.5 (model)
- **Playwright MCP server** (product)
- **Kata tracker** (product)
- **Agents View** (product)
- **Superpowers** (product)
- **Hermes agent** (product)
- **GitHub Copilot** (product)
- **Pi** (product)

## How this applies to AX / design systems

For AX, design a visible context meter with a warning threshold (~200K) and a 'reset context, keep plan' action rather than only compaction, plus a handoff-document artifact the user can review. In an AI component library, consider a tool-loadout panel showing which tools/skills are active per task and a memory inspector that supports deliberate forgetting of stale or conflicting entries. For developer portals, write agent-facing docs and navigation 'CliffNotes' artifacts so coding agents don't flood context exploring large repos. The 'in-distribution default' point argues for shipping design-system tokens and component guidance as skills so generated UI doesn't fall back to generic styling.

_Relevance 4/5: Context failure modes, tool loadout, handoff documents and the 'in-distribution default' point directly inform how Parag designs agent supervision UI, memory controls and agent-facing developer portal docs, though it is engineering-led rather than UX-led._

## Best moments

- [3:39](https://www.youtube.com/watch?v=btuLWMpzwtI&t=219s): The four original context failure modes defined
- [7:47](https://www.youtube.com/watch?v=btuLWMpzwtI&t=467s): 'Do as I say, not as I do' experiment on examples overriding instructions
- [9:49](https://www.youtube.com/watch?v=btuLWMpzwtI&t=589s): Six context fixes overview, including 600-skills loadout anecdote
- [18:37](https://www.youtube.com/watch?v=btuLWMpzwtI&t=1117s): Hyperfocus failure and context-wiping fixes (Memento, Fork and Flush)
- [41:29](https://www.youtube.com/watch?v=btuLWMpzwtI&t=2489s): In-distribution default and why generated UI all looks the same
