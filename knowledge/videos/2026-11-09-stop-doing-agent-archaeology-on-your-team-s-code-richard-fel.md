---
title: Stop Doing Agent Archaeology on Your Team's Code - Richard Feldman, Delta
channel: AI Engineer
url: https://www.youtube.com/watch?v=Enn9dVrRXAo
video_id: Enn9dVrRXAo
published: '2026-11-09'
duration: '19:25'
topics:
- ux-for-ai
- coding-agents
- agent-memory
- agents
- ai-security
- mcp-tools
- startups-product
relevance: 4
status: active
superseded_by: []
---

# Stop Doing Agent Archaeology on Your Team's Code - Richard Feldman, Delta

[![Stop Doing Agent Archaeology on Your Team's Code - Richard Feldman, Delta](../assets/thumbs/Enn9dVrRXAo.webp)](https://www.youtube.com/watch?v=Enn9dVrRXAo)

**AI Engineer** · 2026-11-09 · 19:25 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=Enn9dVrRXAo)

## Summary

Richard Feldman (Delta, formerly the Zed team) gives an AI Engineer talk on why handing off agent-driven coding work loses context, which he calls "agent archaeology", and demos Delta, a shared-thread tool for human-agent-human collaboration. The demo shows several things inside one persistent thread that the agent can also read: highlight-to-comment on agent output, @-mentioning a coworker into the thread, line-by-line code review routed to the agent, live terminal sync, instant local "Delta worktree" checkouts and sub-threads for catching up. The main takeaway is that conversation and code changes are now inseparable, so decisions, dead ends and teammate input should live in the same context the agent uses instead of being scattered across gists, Slack and commit messages.

## Key insights

- Handoffs of agent work usually include the issue, commits and a pasted transcript, but lose how the code evolved, the abandoned approaches and the rationale. Keeping the conversation, code changes and teammate discussion in one thread the agent can read removes the need for "agent archaeology".
- @-mentioning a coworker inside an agent thread makes the human exchange part of the agent's context. Future agents can then tell whether a decision was a casual call ("I like inline better") or the result of deep research.
  - _Relies on:_ Delta notifies the mentioned coworker, who joins the thread live _(as of 2026-11-09)_
- A highlight-any-text-and-comment interaction lets users question a specific part of agent output, and line-level code review comments are sent straight to the agent with line context. Formal approve/reject review flows sit alongside these and support SOC 2-style sign-off.
  - _Relies on:_ Delta supports line-by-line review, approve/reject by invited reviewers, and an official sign-off workflow _(as of 2026-11-09)_
- A teammate's terminal output syncs in real time and is read-only, because allowing input would amount to remote code execution. Joining a thread instantly creates a local mirror of the repo using Delta worktrees, which are not Git worktrees.
  - _Relies on:_ Read-only terminal sync; Delta worktrees replace git worktrees for faster checkouts _(as of 2026-11-09)_
- To catch up on a long thread, a newcomer opens a sub-thread and asks the agent for an overview. This keeps the main conversation free of interruptions, and sub-threads can be nested.
- Delta is model and harness agnostic. The demo used Opus 5.5; a ChatGPT subscription can be used, a Claude Code plugin is in the works, and Claude Code subscription support via ACP is planned. The team has replaced pull requests with an agent-driven run-CI-then-land flow.
  - _Relies on:_ Opus 5.5 used in demo; Claude Code plugin in the works; ACP support planned; Delta is in private beta and free; pricing to be determined; Stand-ups of 30-40 people run in one thread; First on-prem pilot underway _(as of 2026-11-09)_

## Tools, models & APIs mentioned

- **Delta** (product)
- **Zed** (product)
- **Claude Opus** 5.5 (model)
- **Claude Code** (product)
- **ChatGPT** (product)
- **ACP (Agent Client Protocol)** (protocol)
- **Git** (other)

## How this applies to AX / design systems

Delta is a strong reference for a collaborative agent-thread pattern in an AI component library. Its building blocks map to components: highlight-to-comment on agent messages, @-mention of humans (and later bots) into an agent session, inline diff review whose comments go to the agent, approve/reject sign-off, and a read-only live terminal panel. A worthwhile experiment is a Lit "thread participant" and "decision marker" component that shows the agent and humans whether a choice was casual or deliberate. The "I'm new to this thread, summarize" sub-thread is a good pattern for catch-up and onboarding in developer portals and agent consoles.

_Relevance 4/5: It concretely demonstrates collaborative AX patterns (mention-into-thread, inline comment-to-agent, approval/sign-off, sub-thread catch-up) that map directly onto agentic UX and AI component library design._

## Best moments

- [3:04](https://www.youtube.com/watch?v=Enn9dVrRXAo&t=184s): Defines 'agent archaeology' and why lost rationale is costly
- [4:38](https://www.youtube.com/watch?v=Enn9dVrRXAo&t=278s): Real story of a coworker @-mentioning him mid-agent-thread
- [7:29](https://www.youtube.com/watch?v=Enn9dVrRXAo&t=449s): Demo: highlight agent text and comment; model/harness agnostic
- [8:44](https://www.youtube.com/watch?v=Enn9dVrRXAo&t=524s): Demo: @-mention coworker joins live, decision captured for agents
- [11:16](https://www.youtube.com/watch?v=Enn9dVrRXAo&t=676s): Read-only live terminal sync and instant local checkouts
