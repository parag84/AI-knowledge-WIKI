---
title: Fix your vibe coded app with one prompt
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=ivW7cqypZEY
video_id: ivW7cqypZEY
published: '2026-11-09'
duration: '17:27'
topics:
- coding-agents
- ux-for-ai
- evals
- agent-memory
relevance: 4
status: active
superseded_by: []
---

# Fix your vibe coded app with one prompt

[![Fix your vibe coded app with one prompt](../assets/thumbs/ivW7cqypZEY.webp)](https://www.youtube.com/watch?v=ivW7cqypZEY)

**Google Cloud Tech** · 2026-11-09 · 17:27 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=ivW7cqypZEY)

## Summary

A Google Cloud Tech 'Build It' episode where Devin fixes a cluster of UI bugs in a vibe-coded personal trainer app's active workout tracker. Instead of piecemeal bug prompts, he writes a system spec (presentational changes, component list, page-level vs component-level state, display logic, action logic incl. edge cases), has Gemini generate an end-to-end test suite from it, and hands both to Google Antigravity in one prompt within the existing session. The takeaway: specifying UI as a state system plus tests gets correct, durable outcomes faster than iterative 'vibe debugging' whack-a-mole.

## Key insights

- Replace a flat list of UI bug complaints with a structured system spec: presentational changes, component inventory, state variables, display logic, and action logic, so conflicting fixes are resolved up front rather than by the agent.
- Describe the page in terms of components because that is how the code is structured and how the LLM reasons about it; also describe new components explicitly as reference for the model.
- Separate page-level state (current set, rest mode, derived first/last/upcoming sets) from component-level state (whether an individual set is completed), and put show/hide decisions for a component at the page level while internal variants (input vs read-only fields, 'Complete set' vs 'Edit set') live in the component.
- Model terminal states explicitly, e.g. a 'special value' for current set after the final set is completed but before the workout is logged, and defer changing current set until rest ends because rest duration is tied to the last set.
- Paste the system spec into the Gemini web app to generate an end-to-end test suite covering full mini-journeys (action → state → display), then require the coding agent to keep working until all tests pass; Gemini worked ~7 minutes and all tests passed.
  - _Relies on:_ Gemini web app used to generate tests; Agent run took about seven minutes _(as of 2026-11-09)_
- When making mid-plan changes at a checkpoint, stay in the same agent session so the agent can reconcile the designer's invented variable names with actual code and continue the implementation plan without confusion.
  - _Relies on:_ Google Antigravity used as the agent IDE _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **Gemini** (model)
- **Google Antigravity** (product)

## How this applies to AX / design systems

This spec format is essentially a component behavior contract and is a good template for documenting AI components in a design system, e.g. an approval/tool-call card with states (pending, running, awaiting approval, completed, final) and explicit page-vs-component state ownership. Parag could pilot writing one such spec for a Lit chat or streaming-output component, have an LLM derive Playwright/web-test-runner journeys from it, and hand both to a coding agent. The same structure could become a standard 'States & behavior' section on developer portal component pages.

_Relevance 4/5: The spec structure (components, state, display logic, action logic, edge cases) is a designer-authored artifact that directly maps to how Parag could hand off component behavior to coding agents, though the domain is a fitness app rather than AX itself._

## Best moments

- [2:33](https://www.youtube.com/watch?v=ivW7cqypZEY&t=153s): Why one-by-one vibe debugging causes conflicting fixes
- [4:38](https://www.youtube.com/watch?v=ivW7cqypZEY&t=278s): Page-level vs component-level state variables
- [6:46](https://www.youtube.com/watch?v=ivW7cqypZEY&t=406s): Display logic and edge-case special value for final set
- [10:54](https://www.youtube.com/watch?v=ivW7cqypZEY&t=654s): Generating an end-to-end test suite from the spec with Gemini
- [12:17](https://www.youtube.com/watch?v=ivW7cqypZEY&t=737s): Same session vs new session decision based on context
