---
title: How to review AI-generated code (6-Step Guide)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=otF2zoef_b4
video_id: otF2zoef_b4
published: '2026-12-12'
duration: '9:15'
topics:
- coding-agents
- ux-for-ai
- evals
- agents
relevance: 3
status: active
superseded_by: []
---

# How to review AI-generated code (6-Step Guide)

[![How to review AI-generated code (6-Step Guide)](../assets/thumbs/otF2zoef_b4.webp)](https://www.youtube.com/watch?v=otF2zoef_b4)

**Google Cloud Tech** · 2026-12-12 · 9:15 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=otF2zoef_b4)

## Summary

A Google Cloud Tech walkthrough by YK Sugi showing a six-step workflow for reviewing very large AI-generated pull requests using Gemini, Gemini 4 Hydrogen and Google Antigravity. The core argument is that you can no longer read a huge PR line by line, so you should first question whether it should be split, then 'slice the watermelon' from multiple angles: one-shot AI comments, interactive Q&A with a coding agent, a generated TESTING.md, visual architecture walkthroughs, automated visual QA critics, and audio summaries. The takeaway is to combine several review modalities and tailor end-to-end tests to the project type (browser tests for UI, tmux for CLI, varied data for data-heavy apps).

## Key insights

- Before reviewing a massive AI-generated PR, first check whether it is valid at that size: could a 200,000-line change be 10 PRs of 20,000 lines or shrink to 50,000 lines; small PRs remain best practice even with agent loops.
  - _Relies on:_ Example PR size discussed: 200,000 lines _(as of 2026-12-12)_
- Treat automated PR comment bots as 'one-shot AI code review' and layer an interactive review on top: ask a coding agent for a one-sentence summary per file, then drill into specific files over multiple rounds.
  - _Relies on:_ Gemini automatically comments on every open PR in the demo repo; Interactive review demoed in Google Antigravity on fetch_repo.py _(as of 2026-12-12)_
- Have the agent generate a TESTING.md that maps every test suite (unit, integration, end-to-end), what each verifies, and how to run it, so reviewers get an overview without reading each test file.
  - _Relies on:_ File name suggested: TESTING.md (name is optional) _(as of 2026-12-12)_
- A 'Repo Walkthrough' skill turns any diff, PR or repo into an interactive layered architecture visualizer website plus a video, separating human docs (README) from agent docs (skill.md) at the top layer.
  - _Relies on:_ Skill name: Repo Walkthrough; Layers shown: README, skill.md, SVG graph and diff visualizer, data ADK file _(as of 2026-12-12)_
- Automated visual QA: record the site at multiple screen sizes, have Gemini 4 Hydrogen critic agents review videos and screenshots, and report back to a main thread that either reports or auto-fixes issues like overlapping elements; manual QA is still needed.
  - _Relies on:_ Model: Gemini 4 Hydrogen used as visual critic; Critics report to a main orchestrating thread _(as of 2026-12-12)_
- PRs can be converted into an audio review (podcast-style, playable at different speeds) via a private skill, offering another 'slice' for reviewers who prefer listening.
  - _Relies on:_ Audio review skill is the presenter's private skill, not public _(as of 2026-12-12)_
- Match end-to-end testing to project type: browser tests for UI-heavy front ends, tmux-driven tests for CLI apps, and varied data types and volumes for data-intensive apps.
  - _Relies on:_ tmux suggested for CLI end-to-end tests _(as of 2026-12-12)_

## Tools, models & APIs mentioned

- **Gemini** (model)
- **Gemini 4 Hydrogen** (model)
- **Google Antigravity** (product)
- **Repo Walkthrough** (other)
- **tmux** (other)

## How this applies to AX / design systems

The multi-slice review pattern (per-file summaries, TESTING.md, layered architecture visualizer, audio summary) is a good model for an AX 'review agent output' surface: design a reviewer panel component offering several views of the same agent change rather than one diff. The Gemini critic-at-multiple-viewports loop is worth a concrete experiment on a Lit component library to catch overlap and responsive regressions across breakpoints before visual-regression baselines. The README vs skill.md split (human docs vs agent docs) is directly relevant for developer portals that must serve both people and agents.

_Relevance 3/5: Useful background on agent-assisted code review and multimodal review UX that Parag works next to, and the visual QA critic idea touches component QA, but it is not directly about AX or design systems._

## Best moments

- [0:47](https://www.youtube.com/watch?v=otF2zoef_b4&t=47s): Watermelon analogy for slicing large PRs from multiple angles
- [2:05](https://www.youtube.com/watch?v=otF2zoef_b4&t=125s): Interactive review: one-sentence per-file summaries and drilling into fetch_repo.py
- [3:39](https://www.youtube.com/watch?v=otF2zoef_b4&t=219s): Generated TESTING.md mapping test suites
- [4:42](https://www.youtube.com/watch?v=otF2zoef_b4&t=282s): Repo Walkthrough skill turning a PR into a layered visualizer and video
- [6:16](https://www.youtube.com/watch?v=otF2zoef_b4&t=376s): Gemini 4 Hydrogen visual QA critics across screen sizes auto-fixing overlapping UI
