---
title: Agentic Code Review with Omnigent — Elise Gonzales & Bradford Chang, Databricks
channel: AI Engineer
url: https://www.youtube.com/watch?v=TqWEJhxcWzk
video_id: TqWEJhxcWzk
published: '2026-12-13'
duration: '1:02:02'
topics:
- coding-agents
- agents
- ai-security
- mcp-tools
- ux-for-ai
- evals
- infra-cost
- startups-product
relevance: 3
status: active
superseded_by: []
---

# Agentic Code Review with Omnigent — Elise Gonzales & Bradford Chang, Databricks

[![Agentic Code Review with Omnigent — Elise Gonzales & Bradford Chang, Databricks](../assets/thumbs/TqWEJhxcWzk.webp)](https://www.youtube.com/watch?v=TqWEJhxcWzk)

**AI Engineer** · 2026-12-13 · 1:02:02 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=TqWEJhxcWzk)

## Summary

A hands-on AI Engineer workshop from Databricks showing how to build an agentic PR review and repair loop with Omnigent, an open-source meta-harness wrapping Claude Code, Codex and other coding agents, wired into GitHub Actions via the Neon AI Gateway. The demo runs a multi-harness review (Claude Code + Codex) that catches a notes-leaking privacy bug, retunes the review by editing a YAML focus line and model, triggers a bounded repair from a PR comment, and shows a declarative policy blocking repo-wide search without erroring the agent. The main takeaway is that human attention is the bottleneck, so agents should do first passes while humans decide where it matters, with policies plus sandboxing as defense in depth.

## Key insights

- Running the same PR review across two different harnesses/models and consolidating results surfaces findings one alone misses; in the demo only Claude Code flagged that the new test could not catch the leak.
  - _Relies on:_ Polly: Omnigent built-in orchestrator agent; Reviewers: Claude Code with Sonnet and Codex with GPT model; Codex did not flag the missing-test finding _(as of 2026-12-13)_
- Review behaviour is retuned by editing a single 'focus' prompt line in a review YAML, e.g. asking for production readiness, backward compatibility, failure handling, missing tests, file/line evidence, impact and a suggested test, while skipping style-only feedback.
  - _Relies on:_ review YAML 'focus' field; providers/models.yaml defines reviewer agents (harness + model) _(as of 2026-12-13)_
- Model swaps are a one-word YAML change (Sonnet to Opus) because a single gateway token is used and the model is chosen declaratively per agent, letting teams pick harness, model and cost tier per step.
  - _Relies on:_ Neon AI Gateway base URL and token stored as GitHub repo secrets; Swap Sonnet to Opus in models.yaml _(as of 2026-12-13)_
- Repairs are human-triggered by posting a PR comment; the bot acknowledges with an eyes emoji and returns a diff plus a regression test, kept manual because the GitHub runner is not sandboxed.
  - _Relies on:_ GitHub Actions workflow triggered by PR comment; Eyes emoji reaction as running indicator _(as of 2026-12-13)_
- Declarative tool policies (e.g. 'no search' blocking repo-wide search) apply uniformly across harnesses via hooks, and a blocked action makes the agent route around it rather than fail; but a policy is not a sandbox, so OS-level and machine-level sandboxing are recommended as defense in depth.
  - _Relies on:_ Policy defined in repair agent config YAML; Log message: repo-wide search blocked by a hook _(as of 2026-12-13)_
- Omnigent's own repo uses an issue pipeline where an agent first reproduces a reported issue and hands the repro to an 'OmniResolve' agent that proposes a PR and works with maintainers, motivated by roughly 4,400 PRs in a month.
  - _Relies on:_ ~4,400 PRs in one month on Omnigent repo; OmniResolve agent _(as of 2026-12-13)_

## Tools, models & APIs mentioned

- **Omnigent** (framework)
- **Polly** (product)
- **Claude Code** (product)
- **Codex** (product)
- **Cursor** (product)
- **Neon AI Gateway** (api)
- **GitHub Actions** (product)
- **Claude Sonnet** (model)
- **Claude Opus** (model)
- **MCP** (protocol)

## How this applies to AX / design systems

The workflow offers concrete AX patterns for an AI component library: a consolidated multi-agent findings card with blocking vs non-blocking severity and per-agent attribution, a comment-triggered 'repair' action with a visible running acknowledgement, and a 'blocked by policy' tool-call state that shows the agent continued safely. Parag could prototype a Lit-based policy-event and findings component and document, in a developer portal, how declarative agent config (focus, model, policy YAML) maps to user-visible behaviour. Session forking to switch harnesses mid-conversation is also a delegation/handoff pattern worth noting.

_Relevance 3/5: Useful background on multi-agent review, human-triggered repair and policy enforcement patterns, though it is a developer workflow demo rather than UX or design-system work._

## Best moments

- [32:33](https://www.youtube.com/watch?v=TqWEJhxcWzk&t=1953s): Review findings: privacy leak bug and finding caught by only one harness
- [35:15](https://www.youtube.com/watch?v=TqWEJhxcWzk&t=2115s): Editing the review focus prompt in YAML
- [43:06](https://www.youtube.com/watch?v=TqWEJhxcWzk&t=2586s): Polly modes: cross review, fan out, read-only investigation
- [45:46](https://www.youtube.com/watch?v=TqWEJhxcWzk&t=2746s): Framing human attention as the bottleneck and where humans should decide
- [56:18](https://www.youtube.com/watch?v=TqWEJhxcWzk&t=3378s): Policy vs sandbox and defense in depth across harnesses
