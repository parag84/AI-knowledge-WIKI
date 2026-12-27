---
title: 'Connect Gemini to your data: Search, connectors & no-code apps'
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=5vqaanSclYk
video_id: 5vqaanSclYk
published: '2026-12-22'
duration: '1:37:10'
topics:
- agents
- agent-memory
- rag
- mcp-tools
- ux-for-ai
- ai-security
relevance: 4
status: active
superseded_by: []
---

# Connect Gemini to your data: Search, connectors & no-code apps

[![Connect Gemini to your data: Search, connectors & no-code apps](../assets/thumbs/5vqaanSclYk.webp)](https://www.youtube.com/watch?v=5vqaanSclYk)

**Google Cloud Tech** · 2026-12-22 · 1:37:10 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=5vqaanSclYk)

## Summary

A Google Cloud Live 'Advent of Agents' episode with six live demos of Gemini for business connecting company knowledge (Workspace, enterprise PDFs, BigQuery, Gmail, GitHub) and turning it into outputs and interactive apps inside the Gemini agent web UI. Demos cover a self-updating personal knowledge graph, the Agent Retrieval connector for full-text and semantic search over millions of documents, persistent memory with post-session reflection and nightly 'dreaming', a no-code BigQuery marketing campaign with a what-if simulator app, GitHub-to-Gmail release notes, and a custom phone-call prep skill. The main takeaway is that connectors, memory, skills, scheduled tasks and multimodal generation combine into a long-running agent that users delegate to in plain language, with citations, editable memory and admin controls as the trust layer.

## Key insights

- Gemini memory runs in three stages: relevant memories are pulled in at prompt time, the agent reflects after each session to store learnings, and a nightly 'dreaming' pass consolidates learnings across that day's sessions. Short-term memory (past-session understanding) and long-term memory (learned preferences) are built by separate functions.
  - _Relies on:_ Memory stages: retrieval at prompt time, post-session reflection, nightly dreaming consolidation; Short-term and long-term memory are separate memory-building functions _(as of 2026-12-22)_
- Users can see, delete and directly edit individual memory entries, for example changing a stored '150 word limit for customer emails' preference to 200. Admins can turn memory on or off org-wide, and memory is private to each user. This is a concrete reference pattern for an inspectable memory UI.
  - _Relies on:_ Memory is private per user; Admin org-level memory on/off toggle; Users can edit or delete memories manually or by prompting _(as of 2026-12-22)_
- Memory is applied conditionally by context. The agent swapped an internal project codename for the external name when drafting to a customer, auto-CC'd the VP of sales, and formatted an internal update as three bullets because it had learned that recipient's preference.
- Drive search only looks at titles and introductions and makes Gemini open files one by one, which the speaker says works for roughly a hundred documents. The Agent Retrieval connector instead pre-indexes every page from a Cloud Storage bucket for keyword plus semantic search and returns cited answers in seconds, with admins scoping which user groups can access which library.
  - _Relies on:_ Agent Retrieval connector ingests documents from Google Cloud Storage; Drive search suited to roughly a hundred documents per speaker; Admin-configured group-to-library access control; Index can be updated in real time via admin-built pipelines _(as of 2026-12-22)_
- The Gemini agent runs in the cloud as a long-running task: it keeps going if the browser tab closes, and any workflow can become a scheduled task, such as a daily knowledge-graph refresh or a pre-meeting slide deck regenerated with the latest BigQuery numbers.
  - _Relies on:_ Gemini agent runs server-side and survives a closed tab; Scheduled actions feature _(as of 2026-12-22)_
- The agent can produce interactive HTML artifacts such as a campaign what-if simulator with sliders and a live forecast. Users can annotate elements with notes for the agent to act on, then export the artifact as a Google Site for sharing, which moves stakeholder output from static slides to manipulable apps.
  - _Relies on:_ Artifact annotation notes that trigger agent edits; Export artifact to Google Sites; Forecasting via TimesFM; images via Nano Banana _(as of 2026-12-22)_
- Third-party connectors like GitHub act as the user (connected-app style), with scoping controlled per provider. The presenter deliberately saves output as Gmail drafts rather than sending, because the agent's tone is only about 95% of the way to his voice.
  - _Relies on:_ GitHub connector permissions inherit user identity; scope depends on provider; Draft-first email pattern _(as of 2026-12-22)_

## Tools, models & APIs mentioned

- **Gemini for business** (product)
- **Gemini agent** (product)
- **Agent Retrieval connector** (product)
- **Knowledge Catalog** (product)
- **BigQuery** (product)
- **Google Cloud Storage** (product)
- **Nano Banana** (model)
- **TimesFM** (model)
- **GitHub connector** (product)
- **Google Workspace (Gmail, Drive, Docs, Slides, Calendar)** (product)
- **Google Sites** (product)
- **Jira** (product)

## How this applies to AX / design systems

The memory panel (view, edit, delete individual memories, plus an admin org toggle) is a strong reference for a 'memory inspector' component in an AI component library. Pair it with source citations on retrieval answers and an expandable agent-step trace like the one shown during the BigQuery run. The draft-first send, artifact annotation notes and 'manage connectors' scoping screen are delegation and approval patterns worth turning into Lit components: a connector-permission card, an annotate-to-revise overlay and a scheduled-task configurator. For developer portals, the Agent Retrieval model (admin-indexed library with group scoping and cited answers) is a concrete pattern for API-docs Q&A worth prototyping.

_Relevance 4/5: A dense showcase of shipped agentic UX patterns (editable memory panels, citations, connector management, interactive artifacts with annotation, draft-before-send, scheduled runs) that maps directly to Parag's AX and AI component library work, though it is a product demo rather than design guidance._

## Best moments

- [21:21](https://www.youtube.com/watch?v=5vqaanSclYk&t=1281s): Agent Retrieval vs Drive search, with the librarian analogy
- [35:41](https://www.youtube.com/watch?v=5vqaanSclYk&t=2141s): Memory explained: retrieval, reflection and nightly dreaming
- [36:45](https://www.youtube.com/watch?v=5vqaanSclYk&t=2205s): Editable memory UI with user and admin controls
- [55:05](https://www.youtube.com/watch?v=5vqaanSclYk&t=3305s): Agent keeps running after the tab closes, and scheduling discussion
- [1:10:41](https://www.youtube.com/watch?v=5vqaanSclYk&t=4241s): Interactive what-if simulator artifact with annotations and Google Sites export
