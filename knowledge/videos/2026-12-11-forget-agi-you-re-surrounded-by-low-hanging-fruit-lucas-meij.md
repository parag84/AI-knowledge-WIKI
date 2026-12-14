---
title: Forget AGI. You're Surrounded by Low-Hanging Fruit — Lucas Meijer
channel: AI Engineer
url: https://www.youtube.com/watch?v=-ZQHi-OiED0
video_id: -ZQHi-OiED0
published: '2026-12-11'
duration: '52:32'
topics:
- coding-agents
- ux-for-ai
- agents
- mcp-tools
- evals
relevance: 5
status: active
superseded_by: []
---

# Forget AGI. You're Surrounded by Low-Hanging Fruit — Lucas Meijer

[![Forget AGI. You're Surrounded by Low-Hanging Fruit — Lucas Meijer](../assets/thumbs/-ZQHi-OiED0.webp)](https://www.youtube.com/watch?v=-ZQHi-OiED0)

**AI Engineer** · 2026-12-11 · 52:32 · relevance 5/5 · [Watch on YouTube](https://www.youtube.com/watch?v=-ZQHi-OiED0)

## Summary

Lucas Meijer's AI Engineer talk on practical, low-friction workflows for working with coding agents, framed around "cognitive ergonomics" for a tired human operator. He demos static cleanup prompts, diff-stat checks, reviews that must prove findings, his LPlan skill (decisions first, details folded away, terse "3B" replies), agent-prepared evaluation states, a design catalog to constrain UI, remote iOS simulator testing, a one-shot "land" prompt, a launch composer for capturing ideas as parallel agent workspaces, and narrated bug-report videos. The takeaway: optimize the whole agent system for the operator's attention and only solve problems you actually have.

## Key insights

- After every implementation task, fire one static follow-up prompt asking the agent to review its whole body of work, simplify, reuse shared code, remove dead code and leftovers from earlier attempts, and flag shortcuts it took. Meijer says this drastically slows codebase decay.
  - _Relies on:_ Static cleanup prompt; tweaked slightly when new models come out _(as of 2026-12-11)_
- Split diff stats into separate +/- counts for production code and for tests, then compare them with your intuition for task size. A large implementation diff on a simple task is a red flag that warrants closer review.
  - _Relies on:_ Example: +800 in tests may be fine, +800 in implementation for a simple ask is not _(as of 2026-12-11)_
- Run code review with a fresh-context agent and require every finding to include proof that a user can actually hit it, such as an integration test or a Playwright script. This filters out fictional edge cases, at the cost of being slow and token-heavy.
  - _Relies on:_ Playwright scripts or integration tests used as proof _(as of 2026-12-11)_
- Instead of grill-me style multiple-choice questions, LPlan states the recommended answers as numbered decisions, with the biggest decisions first. Rationale and labeled alternatives sit in collapsed fold-outs, and a terse reply like "3B" means accept 1–2, take alternative B for 3, and treat 4 onward as unread.
  - _Relies on:_ LPlan skill derived from Matt Pocock's grill-me skill; Agent replies with a summary confirming how it interpreted the terse response _(as of 2026-12-11)_
- Prompt the agent to set up the most convenient evaluation state for the human. Examples include opening the in-app browser at the exact lesson that changed, or using tmux send-keys to navigate a TUI to its settings screen, so the operator can judge the result instantly.
  - _Relies on:_ tmux send-keys used to drive a terminal app into the right state _(as of 2026-12-11)_
- Agents kept producing inconsistent UI, with tooltips, padding and animations varying between elements. Meijer built a design catalog of buttons, pop-ups and sliders verified on mobile and desktop, then forced the agent to use only catalog components.
- Store ideas as computers, not notes: a launch composer spins up a sandboxed workspace where an agent takes a first stab, without pulling you out of focus. Separately, agent end-user testers file bugs as narrated videos with karaoke-style subtitles placed at the top, so player UI doesn't hide them.
  - _Relies on:_ Agents in the Cloud runs Docker-like workspaces on your own machine; Workspaces are model-agnostic _(as of 2026-12-11)_

## Tools, models & APIs mentioned

- **Agents in the Cloud** (product)
- **Pi coding agent** (product)
- **grill-me skill (Matt Pocock)** (other)
- **Playwright** (framework)
- **iOS Surf Sim** (product)
- **Claude Opus** 5.5 (model)
- **tmux** (other)
- **VS Code** (product)
- **AGENTS.md** (other)

## How this applies to AX / design systems

LPlan's pattern of decisions-first statements, collapsed rationale and alternatives, and partial-acceptance replies like "3B" is a concrete plan-approval component worth prototyping in an AI component library as a Lit web component. The "agent prepares your evaluation" idea suggests a review card that deep-links to the exact changed state, for example a preview URL, a story or a screenshot. The design catalog that agents must exclusively use argues for exposing design-system components and tokens as an agent-consumable catalog, with docs in a developer portal written for agents too. Narrated video bug reports and the launch composer are good references for designing agent output and task-capture UX.

_Relevance 5/5: The talk is largely about designing the delegation, review and evaluation interfaces between a human and agents, plus a design catalog that constrains agent-generated UI, which maps directly onto Parag's AX and design-system work._

## Best moments

- [1:47](https://www.youtube.com/watch?v=-ZQHi-OiED0&t=107s): Static cleanup prompt wording
- [5:58](https://www.youtube.com/watch?v=-ZQHi-OiED0&t=358s): Requiring proof for each review finding
- [12:06](https://www.youtube.com/watch?v=-ZQHi-OiED0&t=726s): LPlan demo: decisions-first plan with fold-outs
- [13:43](https://www.youtube.com/watch?v=-ZQHi-OiED0&t=823s): "3B" terse reply protocol
- [16:51](https://www.youtube.com/watch?v=-ZQHi-OiED0&t=1011s): Agent sets up evaluation state in the browser and TUI
