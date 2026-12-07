---
title: Publish Looker Conversational Analytics to Gemini for Enterprise
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=BMyE5ottYNY
video_id: BMyE5ottYNY
published: '2026-12-01'
duration: '5:21'
topics:
- agents
- ux-for-ai
- mcp-tools
- rag
- evals
- infra-cost
- ai-security
relevance: 3
status: active
superseded_by: []
---

# Publish Looker Conversational Analytics to Gemini for Enterprise

[![Publish Looker Conversational Analytics to Gemini for Enterprise](../assets/thumbs/BMyE5ottYNY.webp)](https://www.youtube.com/watch?v=BMyE5ottYNY)

**Google Cloud Tech** · 2026-12-01 · 5:21 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=BMyE5ottYNY)

## Summary

A short Google Cloud Tech tutorial showing how to configure and publish a Looker Conversational Analytics data agent into Gemini for Enterprise. It covers LookML and agent-instruction best practices, admin/IAM/license setup, a three-key end-user permission model, and per-user OAuth that enforces row- and column-level security. The takeaway is that a governed semantic layer plus verified queries and explicit permissioning lets a BI agent be distributed into a general enterprise assistant without losing trust or access control.

## Key insights

- Agent accuracy is driven by the semantic context: add human-friendly labels, descriptions and synonyms in LookML, and consider extending an existing explore into an agent-specific explore.
  - _Relies on:_ LookML semantic layer; Looker Explore _(as of 2026-12-01)_
- Verified queries map a natural-language question directly to a verified Looker Explore URL to improve response accuracy, alongside agent instructions that define persona and default output format.
  - _Relies on:_ Verified queries map to Looker Explore URLs _(as of 2026-12-01)_
- Publishing requires granting the Looker service account the Discovery Engine admin role, and the first publish auto-assigns a Gemini license to that service account; with no spare license, publishing fails.
  - _Relies on:_ Discovery Engine admin role; Gemini license auto-assigned to Looker service account on first publish; Looker Core requires trusted tester features toggle in GCP console _(as of 2026-12-01)_
- Sharing an agent in Looker does not share it in Gemini; users need three grants: Looker conversational analytics user role plus model set access, the Gemini user role in GCP IAM (with a license), and the agent user role on the published agent in the Gemini app.
  - _Relies on:_ Conversational analytics user role (Looker); Gemini user role (GCP IAM); Agent user role (Gemini app user permissions tab) _(as of 2026-12-01)_
- On first chat the user completes a one-click OAuth consent so every query runs as that Looker user, enforcing row-level, column-level security and access filters.
  - _Relies on:_ Per-user OAuth; Row-level and column-level security enforced _(as of 2026-12-01)_
- Responses render interactive Looker visualizations inside the Gemini chat, and Conversational Analytics system activity logs let teams find missing synonyms to refine LookML; agents can also join larger workflows via A2A orchestration.
  - _Relies on:_ Interactive Looker visualization in chat; Conversational analytics system activity; A2A orchestration _(as of 2026-12-01)_

## Tools, models & APIs mentioned

- **Looker** (product)
- **Looker Conversational Analytics** (product)
- **LookML** (other)
- **Gemini for Enterprise** (product)
- **Vertex AI Agent Engine** (product)
- **Discovery Engine** (api)
- **A2A** (protocol)
- **Google Cloud IAM** (product)

## How this applies to AX / design systems

The three-key permission model and the one-click consent on first chat are concrete patterns for an AX 'agent access and delegation' flow; a developer portal could document them as a checklist page with a permission-status component showing which grant is missing. The in-chat interactive visualization and grounding in a semantic layer suggest an AI component library needs a 'rich result card' slot and a 'source/definition' citation showing which metric definition (e.g. fiscal quarter, net revenue) was applied. Using system-activity question logs to discover missing synonyms is a good feedback-loop pattern to bake into agent admin UIs.

_Relevance 3/5: Useful pattern reference for publishing governed agents into a host assistant (permissions, consent, grounding, in-chat visualizations), but it is product-specific admin setup rather than design guidance._

## Best moments

- [0:31](https://www.youtube.com/watch?v=BMyE5ottYNY&t=31s): Best practices: LookML labels/synonyms, agent instructions, verified queries
- [2:06](https://www.youtube.com/watch?v=BMyE5ottYNY&t=126s): Gotcha: service account needs a spare Gemini license or publishing fails
- [2:36](https://www.youtube.com/watch?v=BMyE5ottYNY&t=156s): Three-key end-user permission model
- [3:39](https://www.youtube.com/watch?v=BMyE5ottYNY&t=219s): One-click OAuth consent and per-user RLS/CLS enforcement
- [4:11](https://www.youtube.com/watch?v=BMyE5ottYNY&t=251s): Demo query with interactive Looker visualization in chat, plus system activity refinement
