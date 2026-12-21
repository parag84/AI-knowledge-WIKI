---
title: How to make a self-updating work tracker in Gemini (no code)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=vaZ-0tAXNP8
video_id: vaZ-0tAXNP8
published: '2026-12-15'
duration: '23:24'
topics:
- ux-for-ai
- agents
- agent-memory
- mcp-tools
- ai-security
relevance: 4
status: active
superseded_by: []
---

# How to make a self-updating work tracker in Gemini (no code)

[![How to make a self-updating work tracker in Gemini (no code)](../assets/thumbs/vaZ-0tAXNP8.webp)](https://www.youtube.com/watch?v=vaZ-0tAXNP8)

**Google Cloud Tech** · 2026-12-15 · 23:24 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=vaZ-0tAXNP8)

## Summary

A Google Cloud Tech "Build It" episode where Devin builds a self-updating daily "Command Center" work tracker in Gemini using the canvas, without code. He converts a canvas-generated HTML page into a persistent tool by saving it to Google Drive, scheduling a 6 AM refresh routine, adding a memory shortcut, logging UI edits to a Google Sheet with a fast-sync mode, packaging everything as a reusable Gemini Skill, and making copy buttons carry project context back into chat. The takeaway is that generated UI becomes a real agent workflow tool once it has persistence, scheduling, a write-back channel and context-rich handoffs to the agent.

## Key insights

- Canvas apps are sandboxed to a single chat session. Saving the HTML to Google Drive turns Drive into a data store, so a scheduled routine can reload the same template each day and update only the embedded data while keeping the layout unchanged.
  - _Relies on:_ Gemini canvas output is an HTML file sandboxed to one chat; File saved as worktracker.html in Google Drive; Scheduled routine runs daily at 6:00 a.m. and needed no extra config _(as of 2026-12-15)_
- A natural-language trigger stored in Gemini's persistent memory ("what's on my plate" / "show me my command center") opens the saved tracker in any new chat without rebuilding it. Gemini also offered to pin it as a standing rule in core instructions so it loads at the start of every conversation.
  - _Relies on:_ Gemini persistent memory can be updated from chat; Option to pin a preference into core instructions _(as of 2026-12-15)_
- Edits made in the UI live only in the page's local JavaScript state. To get them back to the agent without rewriting the Drive file on every checkbox, changes are appended as pending rows in a Google Sheet change log and applied at the next refresh.
  - _Relies on:_ Google Sheet named Pending Tracker Changes / work tracker pending changes; Rows marked pending, then applied/done during refresh _(as of 2026-12-15)_
- A "Fast Sync" mode, triggered by "sync my tracker" or a copy-sync button that generates a prompt from the page, applies the pending sheet rows plus in-message edits right away. It deliberately skips scanning the inbox and chats so it stays instant, and a separate full refresh can be triggered on demand mid-day.
  - _Relies on:_ Fast sync skips inbox/chat scanning; Copy sync button generates a paste-able prompt from the UI _(as of 2026-12-15)_
- All of the accumulated rules (opening, logging, fast sync, full refresh) were packaged into a reusable Gemini Skill called "command center". The skill can be saved, viewed, shared with teammates, includes auto-written tests, and is listed under sidebar > Customize, with schedules shown under Scheduled.
  - _Relies on:_ Gemini Skills; Skill named command center; Skill includes generated tests; Skills under Customize; routines under Scheduled in sidebar _(as of 2026-12-15)_
- Copy buttons that pass only the raw task text lose context. Upgrading them to include the project, linked docs and task notes, together with an instruction to check before sending anything externally, makes UI-to-agent handoffs reliable when you have many similar projects.
  - _Relies on:_ Copy button payload includes command center task tag, project context and task notes; Instruction to confirm before external sends _(as of 2026-12-15)_

## Tools, models & APIs mentioned

- **Gemini** (product)
- **Gemini Canvas** (product)
- **Gemini Skills** (other)
- **Gemini Memory** (other)
- **Google Drive** (product)
- **Google Sheets** (product)
- **Google Workspace** (product)

## How this applies to AX / design systems

This video is a working reference for AI component library patterns. Candidates include a "context-rich copy/handoff" button that serializes task, project and linked docs into a prompt, a "pending changes" sync indicator that shows local edits not yet acknowledged by the agent, and a "fast sync vs full refresh" control. For AX, the write-back channel from local UI state to the agent, paired with an explicit approval gate before external actions, is a pattern worth documenting in the design system. A quick experiment would be to prototype these as Lit components and specify the prompt payload schema they emit, so generated UIs stay consistent across sessions.

_Relevance 4/5: A concrete end-to-end example of generative UI as an agent surface, covering bidirectional UI-to-agent state sync, context-carrying prompt buttons and approval gates, all of which map onto AX patterns and AI component design._

## Best moments

- [1:35](https://www.youtube.com/watch?v=vaZ-0tAXNP8&t=95s): Smart button generates a prompt with project context baked in
- [4:50](https://www.youtube.com/watch?v=vaZ-0tAXNP8&t=290s): Explains the canvas sandbox problem and the Drive + schedule fix
- [9:18](https://www.youtube.com/watch?v=vaZ-0tAXNP8&t=558s): Local UI state vs agent knowledge gap; motivation for a write-back log
- [16:01](https://www.youtube.com/watch?v=vaZ-0tAXNP8&t=961s): Packaging the workflow into a reusable Skill with tests
- [21:18](https://www.youtube.com/watch?v=vaZ-0tAXNP8&t=1278s): Before/after of context-rich copy button payload
