---
title: How Google engineers build AI agents in production (complete roadmap)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=BKVDdL1InsA
video_id: BKVDdL1InsA
published: '2026-11-23'
duration: '27:31'
topics:
- agents
- coding-agents
- evals
- mcp-tools
- agent-memory
- ai-security
- ux-for-ai
relevance: 4
status: active
superseded_by: []
---

# How Google engineers build AI agents in production (complete roadmap)

[![How Google engineers build AI agents in production (complete roadmap)](../assets/thumbs/BKVDdL1InsA.webp)](https://www.youtube.com/watch?v=BKVDdL1InsA)

**Google Cloud Tech** · 2026-11-23 · 27:31 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=BKVDdL1InsA)

## Summary

A Google Cloud Tech roundup in which five Google engineers present a four-layer production blueprint for agent engineering: Learn, Guard, Review and Score. It argues for moving from prompt engineering to "loop engineering" inside a harness, covering context maps, persistent markdown memory and agent skills with progressive disclosure, deterministic git-hook gates with retry limits, multimodal and interactive review of large PRs, and four agent-eval patterns. The main takeaway is that agent reliability comes from the system around the model: skills for knowledge, gates the agent cannot edit, independent reviewers, and evals that score trajectories and handoffs as well as outputs.

## Key insights

- Agent skills use three-stage progressive disclosure. At discovery the agent reads only each skill's name and description. At activation the full SKILL.md loads. At execution the reference files and scripts load. This lets an agent carry 100+ skills without bloating context.
  - _Relies on:_ Agent skill specification open-sourced December 2025; Skill = folder with SKILL.md (metadata header + markdown instructions) plus optional scripts/reference folders; Supported in Claude Code, Codex, Antigravity _(as of 2026-11-23)_
- Use a single skill for one workflow. Bundle into a plugin (a plugin JSON manifest) only when a domain needs multiple skills, live MCP servers and routing rules together.
  - _Relies on:_ Google Cloud Developer plugin: 150+ Google Cloud skills, Developer Knowledge MCP server, IAM and billing guardrails; Installed via Antigravity Customizations > Build with Google _(as of 2026-11-23)_
- Layer one context management has three parts: a concise map file such as an agent file describing repo structure, persistent markdown plans and task lists on disk recording what is done, what failed and what is next, and modular skills loaded on demand.
  - _Relies on:_ agent.md map file; markdown task lists on disk for long tasks _(as of 2026-11-23)_
- Enforce guardrails with git hooks rather than prompts. Fail the run if existing tests are edited, test counts or coverage drop, or config files change. Require new tests to fail first, and block flaky tests, e.g. one that passes only 80% of runs. Cap retries at about three, then hand off to a human with the log attached.
  - _Relies on:_ Retry limit example: 3 attempts; Flakiness example: 80% pass rate should be blocked _(as of 2026-11-23)_
- Run secret scanning on every commit and pin and scan new dependencies in lock files to stop "slop squatting", where malicious actors publish packages under names that agents hallucinate. Agents must never be able to modify gate configs or hook scripts.
- Review large PRs by slicing them. Start with one-shot automated AI review, then do interactive per-file summaries, then multimodal review: a repo-walkthrough skill that renders a diff as an interactive visualizer and video, Gemini critics that watch screen recordings at multiple viewport sizes to catch UI bugs like overlapping elements, and audio summaries.
  - _Relies on:_ Gemini 4 Hydrogen used for visual QA critics; repo walkthrough skill generates visualizer website and video _(as of 2026-11-23)_
- Evaluate agents in four patterns. First, tool use: right tool, right inputs, right order, tested against mocked tools. Second, outcome similarity plus trajectory, using traces or LLM-as-judge. Third, multi-turn state, such as correctly refunding an updated order 202 instead of 101. Fourth, workflow and multi-agent handoffs, checking both delegation target and the information passed.

## Tools, models & APIs mentioned

- **Gemini** (model)
- **Gemini 4 Hydrogen** (model)
- **Gemma** (model)
- **Google Antigravity** (product)
- **Agent Skills specification** (protocol)
- **Google Cloud Developer plugin** (product)
- **Developer Knowledge MCP server** (api)
- **Model Context Protocol (MCP)** (protocol)
- **Claude Code** (product)
- **Codex** (product)
- **repo walkthrough skill** (other)
- **tmux** (other)

## How this applies to AX / design systems

Package the design system as an agent skill: a SKILL.md with token rules and Lit component usage, with reference docs loaded only on execution. Bundle it with a docs MCP server via a plugin manifest so coding agents generate on-system components. The guard layer suggests deterministic gates such as token linting, custom element manifest checks and visual regression, which agents cannot edit. The repo-walkthrough visualizer and Gemini visual-QA critics are concrete patterns for an AI component library: review-diff visualizers, approval UI that shows trajectory, and a developer-portal page explaining progressive disclosure of skills.

_Relevance 4/5: This isn't UI-focused, but the skills/plugin packaging, review visualizers, visual QA critics and agent-eval patterns map directly onto developer-portal docs, design-system agent skills and AX supervision patterns worth experimenting with._

## Best moments

- [0:30](https://www.youtube.com/watch?v=BKVDdL1InsA&t=30s): Logan explains the harness and while-loop framing with the four layers
- [6:13](https://www.youtube.com/watch?v=BKVDdL1InsA&t=373s): Progressive disclosure: discovery, activation, execution for skills
- [10:25](https://www.youtube.com/watch?v=BKVDdL1InsA&t=625s): Git hooks that stop agents cheating to green tests, plus retry limits
- [16:35](https://www.youtube.com/watch?v=BKVDdL1InsA&t=995s): Repo walkthrough skill turns a PR into an interactive visualizer and video
- [18:08](https://www.youtube.com/watch?v=BKVDdL1InsA&t=1088s): Gemini critics watch multi-viewport screen recordings for visual QA
