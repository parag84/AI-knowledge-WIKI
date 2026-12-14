---
title: What is loop engineering? A Google engineer explains
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=RsltNNz4Fzk
video_id: RsltNNz4Fzk
published: '2026-12-11'
duration: '6:51'
topics:
- agents
- coding-agents
- evals
- agent-memory
- mcp-tools
- ai-security
relevance: 4
status: active
superseded_by: []
---

# What is loop engineering? A Google engineer explains

[![What is loop engineering? A Google engineer explains](../assets/thumbs/RsltNNz4Fzk.webp)](https://www.youtube.com/watch?v=RsltNNz4Fzk)

**Google Cloud Tech** · 2026-12-11 · 6:51 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=RsltNNz4Fzk)

## Summary

A short Google Cloud Tech explainer that introduces "loop engineering": wrapping a stateless model like Gemini or Gemma in a harness of tools and a while loop so the human stops being the copy-paste middleman. It breaks a production harness into four layers: context management (AGENTS file maps, markdown plans on disk, on-demand skills), deterministic guardrails (sandbox, linters, type checkers, TDD), independent semantic and multimodal review (a fresh-context reviewer agent plus headless-browser screenshots), and harness evaluation (end-to-end benchmarks plus behavioral checks on session traces). The main takeaway is that a decent model with a great harness beats a great model with a bad harness, so the leverage moves from the single prompt to the loop.

## Key insights

- Fight context rot by giving the agent a concise context map, such as an AGENTS file describing repo structure and where to look, rather than a large manual. Pair it with markdown plans and task lists on disk that record what is done, what failed and what is next.
  - _Relies on:_ AGENTS file as a lightweight repository map; Markdown plans and task lists persisted on disk across runs _(as of 2026-12-11)_
- Package specialised workflows and scripts as modular skills on disk that are loaded into context only when needed. The video's example is Cloud Run or IAM instructions, which shouldn't be in every run.
  - _Relies on:_ Skills loaded on demand into the context window; Example domains: Cloud Run, IAM _(as of 2026-12-11)_
- A raw loop suffers from author bias and will declare victory at the first green build. Wrap it in a sandbox, linters, type checkers, structural tests and a real test suite whose failures feed back into the loop. When the agent hits a blind spot, update its skills and lock the fix in with a test rather than just patching the prompt.
- Separate generation from critique. The harness spins up an independent reviewer agent in a fresh context window to review the diff, and it renders the app in a headless browser to capture screenshots or video. This catches UI bugs that pass the tests, such as a button rendered 50 pixels off-screen.
  - _Relies on:_ Reviewer agent example: Gemini (natively multimodal); Headless browser screenshots or video for UI review _(as of 2026-12-11)_
- Evaluate the harness itself at two levels. Macro end-to-end benchmarks hand the agent dozens of containerized repos and score tasks solved. Fast pytest-style behavioral checks on session traces ask questions like "Did it ask clarifying questions on an ambiguous prompt?" or "Did it call the test runner before finishing?"
  - _Relies on:_ Benchmarks named: Terminal-Bench, DeepSWE; Behavioral evals are pytest-style checks on tool-call traces _(as of 2026-12-11)_
- The video's thesis is that a decent model with a great harness will always beat a great model with a bad harness. That makes changes to the harness (AGENTS file, new MCP tools, model upgrades) the thing to measure for regressions.

## Tools, models & APIs mentioned

- **Gemini** (model)
- **Gemma** (model)
- **Model Context Protocol (MCP)** (protocol)
- **AGENTS file** (other)
- **Terminal-Bench** (other)
- **DeepSWE** (other)
- **pytest** (framework)
- **Cloud Run** (product)
- **Google Cloud Developer Plugin** (product)

## How this applies to AX / design systems

The four layers give a ready-made structure for an AX supervision UI: plan or task-list panels (layer 1), guardrail and test-status indicators (layer 2), a separate reviewer verdict with visual diffs and screenshots (layer 3), and run history and score dashboards (layer 4). For the Lit component library, try adding an AGENTS file plus skills (for example 'add a token', 'create a component'), and back them with structural tests and headless-browser screenshot review so agent-written components get checked visually. Developer portal docs could include an AGENTS-style context map and agent-loadable skill pages alongside human docs, and trace-based behavioral evals could check whether agents ask clarifying questions, which bears directly on how trustworthy delegation feels.

_Relevance 4/5: The layered-harness model and its visual-review and trace-eval ideas map directly onto how Parag might design agent supervision UI and set up agent-friendly design-system repos, though the video is engineering-focused rather than UX-focused._

## Best moments

- [0:00](https://www.youtube.com/watch?v=RsltNNz4Fzk&t=0s): Framing: you were the loop, the human middleware copying stack traces back and forth
- [1:37](https://www.youtube.com/watch?v=RsltNNz4Fzk&t=97s): Layer 1: context maps (AGENTS file), markdown plans on disk and on-demand skills
- [3:14](https://www.youtube.com/watch?v=RsltNNz4Fzk&t=194s): Author bias and the TDD feedback loop; lock fixed blind spots into skills and tests
- [4:18](https://www.youtube.com/watch?v=RsltNNz4Fzk&t=258s): Layer 3: independent reviewer agent and headless-browser visual review of the UI
- [5:21](https://www.youtube.com/watch?v=RsltNNz4Fzk&t=321s): Layer 4: Terminal-Bench/DeepSWE benchmarks plus behavioral checks on session traces
