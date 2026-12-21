---
title: 'Teach Gemini how you work: Skills, memory & workflow demos'
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=8NE6HdDcyVU
video_id: 8NE6HdDcyVU
published: '2026-12-15'
duration: '1:34:40'
topics:
- agents
- ux-for-ai
- agent-memory
- mcp-tools
- evals
relevance: 4
status: active
superseded_by: []
---

# Teach Gemini how you work: Skills, memory & workflow demos

[![Teach Gemini how you work: Skills, memory & workflow demos](../assets/thumbs/8NE6HdDcyVU.webp)](https://www.youtube.com/watch?v=8NE6HdDcyVU)

**Google Cloud Tech** · 2026-12-15 · 1:34:40 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=8NE6HdDcyVU)

## Summary

A Google Cloud Live 'Advent of Agents' episode in which six Googlers demo how they teach Gemini for Business their workflows using skills, plugins, persistent memory, scheduled tasks and Workspace connectors. Demos include a self-updating personal wiki in Google Docs with a nightly 'dreaming' reconciliation pass and a comment watcher, a legal redlining skill, multimodal retail safety video audits, a monthly performance-review companion, editable memory with citations and edit history, an orchestrator skill for a YouTube content pipeline, and small-business data analysis. The main takeaway is that recurring work becomes durable when it is packaged as plain-language skills plus inspectable memory and schedules, and when users can steer agents through familiar artifacts such as doc comments and editable memory entries.

## Key insights

- Dale's personal wiki uses a Google Doc as the agent's stateful interface instead of a growing chat or a daily email. The user steers the agent by leaving doc comments, and a watcher that runs every minute replies to and acts on those comments.
  - _Relies on:_ Setup instructions are passed in as a public GitHub link; Comment watcher polls every 1 minute; Wiki sections: top links, priorities, links directory, meeting notes, task list (syncable to Google Tasks) _(as of 2026-12-15)_
- A nightly 'dreaming' pass reconciles yesterday's priorities against today's activity and leaves suggestions or comments in the doc rather than silently rewriting it. This is a background-consolidation pattern for agent memory.
  - _Relies on:_ Dreaming pass scheduled at 2:00 a.m. nightly _(as of 2026-12-15)_
- In Gemini for Business, skills are invoked with a slash command, files are attached with @, and a plugin bundles multiple skills plus custom agents. Industry plugins exist for legal, finance, healthcare and government services. Skills can also be auto-selected when a prompt matches their domain.
  - _Relies on:_ / for skills, @ for files and context; Plugins: legal, finance, healthcare, government services (per speaker, 'four I believe'); Gemini for Legal plugin includes a contract review skill _(as of 2026-12-15)_
- Users can expand the agent's step trace to see which skills ran (workspace search, Google Docs, contract review), which markdown procedures were loaded, and the terminal or Python commands it executed. The contract redlines appear live in the Doc as red strikethroughs with replacement clauses.
  - _Relies on:_ Trace shows the Google Drive/workspace search skill and the Google Docs skill; Agent wrote Python to insert doc commentary _(as of 2026-12-15)_
- Memory is captured implicitly from chat corrections without the user saying 'remember'. It appears in a Customize panel under user preferences, where it can be edited or deleted, and answers include 'memory citations' that link to the source entry, along with a view-edit-history log showing whether the user or Gemini made each change.
  - _Relies on:_ Memory lives under Customize alongside skills, connectors and plugins; The memory citations feature was described as an 'industry first'; View edit history distinguishes user edits from Gemini edits _(as of 2026-12-15)_
- Pedro's performance-review skill reduces hallucination with strict grounding rules: every claimed accomplishment must map to a real file the user authored. It writes outputs to both a Google Doc and a filterable HTML dashboard, saves its last run in memory, and runs monthly so each run only catches up from the previous one.
  - _Relies on:_ Full run took about 5–10 minutes; Monthly self-scheduled run; Connectors described as 'in the hundreds' _(as of 2026-12-15)_
- An orchestrator skill can call other skills, covering a script writer, thumbnail ideas, YouTube metadata and social posts, and finished in about 1 minute 40 seconds. Skills can be edited manually or through a skill-creator flow that previews the change before you commit it.
  - _Relies on:_ Orchestrator invokes 4 sub-skills; Pipeline completed in about 1:40; Skills are plain-text markdown _(as of 2026-12-15)_

## Tools, models & APIs mentioned

- **Gemini for Business (Gemini Enterprise / Gemini agent)** (product)
- **Gemini for Legal plugin** (product)
- **Veo** (model)
- **Google Workspace connectors (Docs, Drive, Gmail, Calendar, Sheets, Tasks)** (api)
- **Gemini Live models** (model)
- **Antigravity custom subagents** (product)

## How this applies to AX / design systems

This is a strong reference set for AI component library patterns. Candidate components include a collapsible step and tool trace, a memory panel with inline edit and delete, memory citation chips that deep-link to their source, an edit-history view that attributes each change to the user or the agent, a scheduled-task card with run history, and a skill-edit preview with a confirm action. Dale's 'artifact as interface' approach suggests an experiment where users steer agents through comments on a shared artifact rather than by chatting. For developer portals, the slash-for-skills and @-for-files convention, along with a clear explanation of skill versus plugin, are good candidates for a docs page on invocation affordances.

_Relevance 4/5: It shows concrete, shipping AX patterns for delegation and supervision that Parag can directly borrow for agent UI components: memory citations, an editable memory panel with edit history, doc-comment steering, step traces, skill previews and scheduled-task history._

## Best moments

- [7:55](https://www.youtube.com/watch?v=8NE6HdDcyVU&t=475s): Personal wiki layout and steering the agent by commenting in the doc
- [8:48](https://www.youtube.com/watch?v=8NE6HdDcyVU&t=528s): Dreaming synthesis pass and comment watcher explained
- [19:46](https://www.youtube.com/watch?v=8NE6HdDcyVU&t=1186s): Inspecting agent steps, skills used and live redlines in the Doc
- [52:07](https://www.youtube.com/watch?v=8NE6HdDcyVU&t=3127s): Editable memory panel created from implicit chat corrections
- [56:06](https://www.youtube.com/watch?v=8NE6HdDcyVU&t=3366s): Memory citations and view-edit-history UI
