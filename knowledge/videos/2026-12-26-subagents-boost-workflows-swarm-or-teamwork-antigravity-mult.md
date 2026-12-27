---
title: Subagents, Boost, Workflows, Swarm, or Teamwork? Antigravity multi-agent guide
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=BB97hQ1RvMQ
video_id: BB97hQ1RvMQ
published: '2026-12-26'
duration: '4:22'
topics:
- coding-agents
- agents
- ux-for-ai
- infra-cost
- agent-memory
- evals
- ai-security
relevance: 4
status: active
superseded_by: []
---

# Subagents, Boost, Workflows, Swarm, or Teamwork? Antigravity multi-agent guide

[![Subagents, Boost, Workflows, Swarm, or Teamwork? Antigravity multi-agent guide](../assets/thumbs/BB97hQ1RvMQ.webp)](https://www.youtube.com/watch?v=BB97hQ1RvMQ)

**Google Cloud Tech** · 2026-12-26 · 4:22 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=BB97hQ1RvMQ)

## Summary

A four-minute Google Cloud Tech explainer on the five multi-agent modes in Google Antigravity: subagents, /boost, dynamic workflows (/run-workflow), /swarm and /teamwork. It offers a three-question framework: one focused problem vs. split work, predictable recipe vs. live coordination, and single session vs. multi-milestone project. The main takeaway is to pick the lightest mode that fits, because under-scaling degrades the context window and over-scaling burns tokens on coordination overhead.

## Key insights

- Antigravity's decision framework rests on three questions: is it one focused problem or split work, is the split work a predictable recipe or does it need live coordination, and is it a single session or a multi-milestone project spanning hours or days.
  - _Relies on:_ Google Antigravity offers five multi-agent modes: subagents, boost, dynamic workflows, swarm, teamwork _(as of 2026-12-26)_
- Subagents handle quick side tasks such as exploring an unfamiliar auth module or running a web search. The main agent delegates in the background to a clean context and returns only the answer, so the user keeps working.
  - _Relies on:_ Subagents run in a clean, separate context _(as of 2026-12-26)_
- /boost targets hard single problems like race conditions or tricky algorithms. An initial worker makes a first pass and runs tests, improvement workers try to break and fix it, and an orchestrator verifies the final result.
  - _Relies on:_ /boost slash command; roles: initial worker, improvement workers, orchestrator _(as of 2026-12-26)_
- /run-workflow has Antigravity generate a short Python script that controls which isolated agents run and in what order, each returning structured JSON. The user approves the script before it runs and can save it in their repo for reuse.
  - _Relies on:_ /run-workflow slash command; orchestration via generated Python script; agents return structured JSON; example: auditing changed TypeScript files for error handling _(as of 2026-12-26)_
- /swarm makes the main chat a coordinator that splits work across named workers sharing one message board. Workers can message each other, and idle workers wait without consuming tokens.
  - _Relies on:_ /swarm slash command; shared message board; idle workers use zero tokens _(as of 2026-12-26)_
- /teamwork begins with a scoping interview about what to build and how to verify it, producing a prompt the user must approve. It then works autonomously across milestones in a dedicated project folder, with independent critics, challengers and auditors who verify real test runs.
  - _Relies on:_ /teamwork slash command; example: migrating a REST service from Express to Fastify _(as of 2026-12-26)_
- For production, the video points to building multi-agent systems on Gemini platform and deploying either serverlessly on Cloud Run for quick microservices or with agent substrate on GKE for high-density sandboxed execution.
  - _Relies on:_ Cloud Run; agent substrate on GKE; Gemini platform _(as of 2026-12-26)_

## Tools, models & APIs mentioned

- **Google Antigravity** (product)
- **Cloud Run** (product)
- **GKE agent substrate** (product)
- **Gemini platform** (product)
- **Python** (other)
- **Fastify** (framework)
- **Express** (framework)

## How this applies to AX / design systems

The five modes map neatly onto a design-system taxonomy of delegation patterns. Each pattern would need its own UI components: a background-task chip for subagents, an attempt/critique timeline for boost, a script approval card for workflows, a shared message-board view for swarm, and a scoping-interview plus milestone tracker for teamwork. The explicit approval gates (approve the workflow script, approve the scoping prompt) are worth modeling as reusable Lit approval components with structured-JSON result renderers. For a developer portal, the three-question decision tree is a strong pattern for an intent-driven "which mode should I use?" chooser page.

_Relevance 4/5: It shows a concrete product taxonomy for delegating work to agents, with approval gates (approved workflow scripts, an approved scoping prompt), coordinator/worker visibility and verification roles, which are core AX patterns Parag designs for._

## Best moments

- [0:31](https://www.youtube.com/watch?v=BB97hQ1RvMQ&t=31s): Question one: subagents vs. boost and how boost's adversarial workers operate
- [1:32](https://www.youtube.com/watch?v=BB97hQ1RvMQ&t=92s): Dynamic workflows: a generated Python script, structured JSON and a user approval gate
- [2:03](https://www.youtube.com/watch?v=BB97hQ1RvMQ&t=123s): Swarm: coordinator, named workers, shared message board, idle workers use zero tokens
- [2:34](https://www.youtube.com/watch?v=BB97hQ1RvMQ&t=154s): Teamwork scoping interview, approval and the critic/auditor roles
- [3:04](https://www.youtube.com/watch?v=BB97hQ1RvMQ&t=184s): The cost of going too light or too heavy, plus production deployment options
