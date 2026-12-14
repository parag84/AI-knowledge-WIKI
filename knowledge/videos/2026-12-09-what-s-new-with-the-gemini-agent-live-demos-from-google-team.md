---
title: 'What''s new with the Gemini agent: live demos from Google team'
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=-RuXtqLT0Cc
video_id: -RuXtqLT0Cc
published: '2026-12-09'
duration: '1:24:20'
topics:
- agents
- ux-for-ai
- agent-memory
- ai-security
- mcp-tools
- infra-cost
- evals
relevance: 4
status: active
superseded_by: []
---

# What's new with the Gemini agent: live demos from Google team

[![What's new with the Gemini agent: live demos from Google team](../assets/thumbs/-RuXtqLT0Cc.webp)](https://www.youtube.com/watch?v=-RuXtqLT0Cc)

**Google Cloud Tech** · 2026-12-09 · 1:24:20 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=-RuXtqLT0Cc)

## Summary

A Google Cloud Live 'Advent of Agents' episode where Google PMs and developer advocates walk through the Gemini agent (Gemini for business) UI, its enterprise architecture, and live demos of delegating knowledge work, ops and engineering tasks. Shubham explains the Agent Compute Engine micro-VMs, per-agent identity, registries, gateways with human-in-the-loop policies and multi-model choice, then the team demos a two-hour background run synthesizing 35 global events, a voice brain dump into a full dinner plan, a ledger-backed chief-of-staff skill, scheduled review and meeting-triage tasks, and engineering work like PRD comment triage and ADK agent builds. The main takeaway is that persistent memory, reusable self-improving skills, scheduled proactive tasks and draft-not-send defaults are what make agents usable for real work over weeks rather than as day-one demos.

## Key insights

- Gemini agent's governance model gives every agent, sub-agent and task its own runtime identity badge so all actions are logged per agent, while admins control allowed agents, tools and skills via registries and enforce policies like mandatory human approval before sending email through a gateway.
  - _Relies on:_ Runtime tags each agent/sub-agent/task with an ID; Registries restrict skills/tools to admin-approved ones to avoid trojan skills; Gateway applies policies before external API, tool or MCP server calls; Traces log all actions _(as of 2026-12-09)_
- Agent Compute Engine runs agents in isolated micro-VMs that can be created, paused, resumed and forked via a single API in under a second, with credentials and storage held outside the VM, enabling hours-long multi-sub-agent tasks with near-zero cold start.
  - _Relies on:_ Agent Compute Engine; micro VMs created in less than one second; single API to create, pause, resume, fork; storage and credentials sit outside the VM _(as of 2026-12-09)_
- Shared team agents get their own identity and only see what they are explicitly given, e.g. CCing a shared 'chief of staff agent' on an email grants access to just that thread rather than the creator's whole inbox.
- Lavi recommends configuring memory before the first prompt with around 10 absolute rules (e.g. never write into docs or resolve comments without review), since user anxiety comes from agents doing unexpected things; memory is a visible, editable list in the UI.
  - _Relies on:_ Memory tab shows role, writing style and rules; user-editable _(as of 2026-12-09)_
- Long-running proactive agents degrade when actions complete outside connected channels; Terrence fixed his daily chief-of-staff briefing by having Gemini maintain a ledger spreadsheet with human-readable item IDs that he marks done in chat each morning.
  - _Relies on:_ Chief of staff skill runs daily by 8:00 a.m.; Concur doesn't send completion back to inbox _(as of 2026-12-09)_
- A trustworthy output pattern demoed: the 35-event tracker left unknown metrics blank instead of hallucinating, and the dinner-planning run produced a draft email, calendar hold and risk list rather than sending anything, all with visible thinking traces.
  - _Relies on:_ 35 global event stops; Run lasted about two hours in background; Dinner plan produced in about two minutes using sub-agents _(as of 2026-12-09)_
- Repeated workflows can be turned into skills by the agent itself, shown as a reviewable card, kept updated in conversation, and evaluated nightly against past workflows on a schedule, flagging changes that need human review.
  - _Relies on:_ Skill evaluation scheduled e.g. 2:00 a.m. _(as of 2026-12-09)_

## Tools, models & APIs mentioned

- **Gemini agent (Gemini for business)** (product)
- **Agent Compute Engine** (product)
- **Gemini** 4 Neon (model)
- **Claude Opus** (model)
- **Claude Sonnet** (model)
- **Gemini notebooks** (product)
- **ADK** (sdk)
- **Nano Banana** (model)
- **Veo** (model)
- **BigQuery** (product)
- **Google Workspace connectors** (other)
- **MCP** (protocol)

## How this applies to AX / design systems

The UI walkthrough (New/Tasks/Schedule/Customize with skills, connectors, plugins, memory, projects) is a reference IA for an agent workspace shell; Parag could map each surface to components in an AI design system, e.g. a task-status list, schedule editor, editable memory list and skill-review card. The draft-not-send default, blank-not-guess data cells, risk flags and sandbox permission prompts are concrete approval and transparency patterns worth codifying as tool-call/approval components and documented trust guidelines. For developer portals, the registry/gateway/identity model suggests documentation pages explaining agent permissions and audit trails, and an admin UX for approving skills. A quick experiment: prototype a 'ledger + human-readable IDs' pattern for acknowledging completed agent items in a chat surface.

_Relevance 4/5: It is a rich catalogue of concrete agentic UX patterns (task/schedule views, editable memory, skill review cards, draft-not-send, gap-flagging, thinking traces, permission prompts) that Parag can directly mine for AX and AI component design, though it is product-marketing rather than design guidance._

## Best moments

- [9:45](https://www.youtube.com/watch?v=-RuXtqLT0Cc&t=585s): Architecture diagram: runtime identity, registries, traces and gateway with human-in-the-loop policies
- [13:24](https://www.youtube.com/watch?v=-RuXtqLT0Cc&t=804s): Full UI walkthrough: model picker with auto mode, tasks, schedule, skills, connectors, plugins, memory
- [26:35](https://www.youtube.com/watch?v=-RuXtqLT0Cc&t=1595s): Event tracker leaves missing data blank and interactive map sized by attendees
- [33:01](https://www.youtube.com/watch?v=-RuXtqLT0Cc&t=1981s): Voice brain dump becomes dinner plan with draft email, RSVP form and risk assessment
- [41:04](https://www.youtube.com/watch?v=-RuXtqLT0Cc&t=2464s): Chief-of-staff skill failing over time and the ledger fix with human-readable IDs
