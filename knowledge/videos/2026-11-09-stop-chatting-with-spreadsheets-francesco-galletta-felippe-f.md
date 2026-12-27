---
title: Stop Chatting With Spreadsheets — Francesco Galletta & Felippe Felisola Caso,
  Monzo
channel: AI Engineer
url: https://www.youtube.com/watch?v=ATMcd9tkhhc
video_id: ATMcd9tkhhc
published: '2026-11-09'
duration: '1:50:34'
topics:
- agents
- ux-for-ai
- evals
- agent-memory
- rag
- mcp-tools
- coding-agents
- startups-product
relevance: 5
status: active
superseded_by: []
---

# Stop Chatting With Spreadsheets — Francesco Galletta & Felippe Felisola Caso, Monzo

[![Stop Chatting With Spreadsheets — Francesco Galletta & Felippe Felisola Caso, Monzo](../assets/thumbs/ATMcd9tkhhc.webp)](https://www.youtube.com/watch?v=ATMcd9tkhhc)

**AI Engineer** · 2026-11-09 · 1:50:34 · relevance 5/5 · [Watch on YouTube](https://www.youtube.com/watch?v=ATMcd9tkhhc)

## Summary

A 1h50m AI Engineer workshop by two Monzo data practitioners (not speaking for Monzo) who build a financial-analyst agent harness live, using wedding budgeting as the example. They argue speed is no longer the bottleneck, trust is, and present five layered design principles: shared domain, consistency (math in code), evidence, accountability and verification. Each principle is shown as a deliberate UI affordance, such as a decision-tree plan, provenance labels, branchable asides and challenge agents. The takeaway is that trust must be designed into the harness through deterministic code, labelled evidence and a few high-signal gates, not requested through prompts.

## Key insights

- Replace one long linear chat with a plan rendered as a decision tree of nodes, each discussable on its own. Long chats of 10+ turns degrade until users restart, because current harnesses keep everything in one context.
  - _Relies on:_ Seated example: about 10 minutes of planning back-and-forth before 'plan accepted' _(as of 2026-11-09)_
- Label every input by provenance and evidence level. Chat thoughts count as interpretation, agent reasoning or memory counts as assumption, and uploaded documents such as bank statements count as fact. Show whether each value came from the user, the agent, or is still an open decision, and make figures clickable to trace their lineage.
- Anything deterministic (calculations, categorisation, aggregates) should be written once as versioned, unit-tested code that the agent calls, never computed in tokens. The harness should flag when a code version changed so earlier outputs are no longer comparable.
  - _Relies on:_ Speaker's monthly budget categorisation gave different results run-to-run until it was moved to a script _(as of 2026-11-09)_
- Design accountability as a few gates with very high signal rather than approving every step. Review tasks or scenarios side by side, and let passing tests stand in as receipts for code changes.
  - _Relies on:_ Contrasted with pre-'automode' per-change approval in coding agents _(as of 2026-11-09)_
- Provide true aside branches that the user can merge back into the main plan or dismiss. This avoids the context contamination of in-conversation asides like Claude's /btw, where users get no choice over whether the question enters context.
  - _Relies on:_ /btw command in Claude cited as 'sometimes works, sometimes doesn't' _(as of 2026-11-09)_
- Verification should be a challenge agent whose findings feed back into and change the plan, not a standalone LLM-as-judge. It should also draw on outside reference points beyond the golden examples to avoid selection bias.
- Build a dedicated harness, rather than skills or prompts on Claude Code or Codex, when use is business-critical, shared across many users, or prompt instructions keep failing. Skills amount to 'please make no mistakes' and can be overridden by users' own CLAUDE.md files.
  - _Relies on:_ Example: 50 credit analysts using a tool for key decisions warrants a harness _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **Claude Code** (product)
- **Codex** (product)
- **ChatGPT** (product)
- **Looker Studio** (product)

## How this applies to AX / design systems

The five principles map directly onto AI component library primitives. Candidates include a provenance chip component (user / agent-inferred / open, with fact / assumption / interpretation levels), a plan decision-tree view with per-node threads, branch-and-merge aside conversations with a dismiss action, and approval gates for scenario comparison. Each could be prototyped as a Lit web component with token-driven states for evidence level. For developer portals, a 'designing for trust' pattern page could document when to show code-backed calculations and version-change warnings versus model output.

_Relevance 5/5: It is effectively an AX design talk: it turns trust principles into concrete interface patterns (provenance chips, decision-tree plans, branched asides, review gates, challenge branches) that Parag can apply directly to agent UI and AI component libraries._

## Best moments

- [8:45](https://www.youtube.com/watch?v=ATMcd9tkhhc&t=525s): Overview of the five trust principles and how they stack
- [32:15](https://www.youtube.com/watch?v=ATMcd9tkhhc&t=1935s): Provenance annotations on plan nodes: user vs agent-inferred vs open
- [35:35](https://www.youtube.com/watch?v=ATMcd9tkhhc&t=2135s): Why long linear chats fall apart and the decision-tree alternative
- [58:00](https://www.youtube.com/watch?v=ATMcd9tkhhc&t=3480s): Evidence levels: interpretation, assumption, fact
- [1:31:16](https://www.youtube.com/watch?v=ATMcd9tkhhc&t=5476s): Challenge branch that feeds back into the plan versus plain LLM-as-judge
