---
title: Build Your Own Agent Harness with eve and Vercel — Owen Kephart, Vercel
channel: AI Engineer
url: https://www.youtube.com/watch?v=8ySD9XA19_Y
video_id: 8ySD9XA19_Y
published: '2026-12-08'
duration: '1:00:14'
topics:
- agents
- ux-for-ai
- ai-security
- evals
- mcp-tools
- infra-cost
- agent-memory
relevance: 4
status: active
superseded_by: []
---

# Build Your Own Agent Harness with eve and Vercel — Owen Kephart, Vercel

[![Build Your Own Agent Harness with eve and Vercel — Owen Kephart, Vercel](../assets/thumbs/8ySD9XA19_Y.webp)](https://www.youtube.com/watch?v=8ySD9XA19_Y)

**AI Engineer** · 2026-12-08 · 1:00:14 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=8ySD9XA19_Y)

## Summary

A Vercel AI Engineer workshop where Owen Kephart explains eve, Vercel's open framework for building company agents, and live-builds a Slack bot with it. He argues the hard part of harnesses isn't the agent loop but channels, per-user permissions, durable serverless execution, separating the harness from sandboxed code, and evals, then demos tools, a multiplayer flag quiz, framework-level approval policies and ambient listening (hit by a live search-provider outage). The takeaway is that production agents need permissions tied to the requesting person, approvals enforced outside the model, error handling in front of users, and layered testing (unit, evals, simulated channel UI).

## Key insights

- Tie agent permissions to the person asking rather than a shared service account: broad service accounts make a useful but terrifying agent, narrow ones make it safe but useless. eve renders a 'connect to Notion' card at the framework level when a tool needs auth, and another user in the same thread must do their own auth.
  - _Relies on:_ eve uses Vercel Connect for built-in connect auth on MCP client connections; Auth prompt is triggered by the framework, not the model _(as of 2026-12-08)_
- Approval policies on tools are enforced by the framework, so the model cannot bypass them; the default Slack approval UI shows the tool input so the human knows what they're approving, and the same approval flow appears in every channel including the local TUI.
  - _Relies on:_ eve approval policies apply across channels (Slack, local TUI, web) _(as of 2026-12-08)_
- Don't let the agent respond to every channel message; the default is respond-on-mention, but you can inject code using keywords or a model call to judge relevance ('ambient listening'). Forgetting to re-mention the bot in threads tripped up the presenter himself, showing the discoverability cost of mention-only defaults.
  - _Relies on:_ eve Slack channel default: start session only when bot is mentioned _(as of 2026-12-08)_
- Separate the harness (brain, with credentials, running in serverless functions) from the sandbox (hands, running bash/Python/repo clones) so model-run code can never read secrets; for code needing credentials, route calls through a proxy outside the sandbox that injects creds.
  - _Relies on:_ eve uses Vercel Sandboxes; Sandbox network policies and custom images are configurable _(as of 2026-12-08)_
- Durable workflows let a session spin down completely while waiting on human approval and resume days later from an event log, avoiding always-on VMs that would need massive overprovisioning at company scale.
  - _Relies on:_ Workflow SDK is open source and can use a Postgres provider or Vercel storage; Session traces are encrypted at rest; each session is a workflow run deletable via API _(as of 2026-12-08)_
- Adding tools or skills can silently regress unrelated workflows (an overzealous skill description, or going from 10 to 60 tools bloating context), so test with evals asserting a skill was loaded, a tool called, an approval requested, plus LLM-as-judge, then a simulated Slack environment on PR preview deploys.
  - _Relies on:_ eve has first-class evals; Vercel built a custom Slack simulator with Block Kit interactions on preview deployments _(as of 2026-12-08)_
- For customer-facing agents, wrap responses so raw errors (even 'I hit an error') never reach users; Vercel does this for its Docs agent running on eve.
  - _Relies on:_ Vercel's Docs agent runs on eve _(as of 2026-12-08)_

## Tools, models & APIs mentioned

- **eve** 1.0 (framework)
- **Vercel Connect** (product)
- **Vercel Sandbox** (product)
- **Workflow SDK** (sdk)
- **Vercel AI Gateway** (api)
- **Slack Block Kit** (framework)
- **Microsoft Teams** (product)
- **Notion** (product)
- **Datadog** (product)
- **Claude Opus** 5.5 (model)
- **GPT-6 Luna** (model)
- **Claude Code** (product)
- **Pi** (product)
- **Exa search** (api)
- **MCP** (protocol)

## How this applies to AX / design systems

Use eve's patterns as a spec for an AI component library: an approval card showing tool name and inputs, a 'connect account to continue' auth card scoped per requester, and a feedback (helpful/not) button row — built once as Lit components and rendered consistently across chat, Slack-like and portal channels. The ambient-listening vs mention-only tradeoff is a concrete AX design decision worth documenting in guidelines. For a developer portal, an agent-friendly file-system layout (agent file, tools-as-files, skills) and bundled docs that the agent reads are good models for docs pages, and the 'never surface raw errors' rule belongs in an error-state component.

_Relevance 4/5: Concrete AX patterns (framework-enforced approval cards, connect-auth prompts, ambient listening, error masking, per-channel rendering) map directly to agent approval and tool-call UI components Parag designs, though the content is engineering-led._

## Best moments

- [10:04](https://www.youtube.com/watch?v=8ySD9XA19_Y&t=604s): Why service-account permissions fail and the case for using the asker's permissions
- [12:05](https://www.youtube.com/watch?v=8ySD9XA19_Y&t=725s): Framework-level connect-auth card and cross-user thread safety
- [18:47](https://www.youtube.com/watch?v=8ySD9XA19_Y&t=1127s): Harness vs sandbox (brain vs hands) and credential leakage risks
- [38:11](https://www.youtube.com/watch?v=8ySD9XA19_Y&t=2291s): Approval policies enforced outside the model, then rendered approval UI in Slack at 2420
- [53:32](https://www.youtube.com/watch?v=8ySD9XA19_Y&t=3212s): Handling errors before they reach users in customer-facing agents
