---
title: From notes to polished work with ChatGPT
channel: OpenAI
url: https://www.youtube.com/watch?v=K2RBo4Sety4
video_id: K2RBo4Sety4
published: '2026-12-15'
duration: '4:03'
topics:
- ux-for-ai
- startups-product
- agents
- coding-agents
- mcp-tools
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# From notes to polished work with ChatGPT

[![From notes to polished work with ChatGPT](../assets/thumbs/K2RBo4Sety4.webp)](https://www.youtube.com/watch?v=K2RBo4Sety4)

**OpenAI** · 2026-12-15 · 4:03 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=K2RBo4Sety4)

## Summary

A short OpenAI product walkthrough (part of a six-part ChatGPT-at-work series) showing how to turn meeting notes into shareable artifacts inside ChatGPT. The demo goes from notes to an editable Page project plan, to a deck in ChatGPT Slides using a company template, to a published Site with scheduled daily data refreshes, all organized in a shared Space. The takeaway is that ChatGPT is positioning itself as an artifact-producing workspace where users edit directly, annotate inline, and teammates inherit shared project context.

## Key insights

- ChatGPT generates editable in-app documents (Pages) from raw notes, including milestone tables, charts and flow visualizations, with export alternatives to Google Doc, Word or PDF.
  - _Relies on:_ Pages: a doc editable inside ChatGPT; Output alternatives: Google Doc, Word doc, PDF _(as of 2026-12-15)_
- For higher-stakes outputs like a deck to be presented, the demo recommends turning up reasoning to give the model more time. That is a user-facing effort control exposed per task.
  - _Relies on:_ ChatGPT Slides; Adjustable reasoning level in the composer _(as of 2026-12-15)_
- Sites are invoked by @mentioning Sites in the composer. They produce a real website or internal app with its own URL that can be private or shared, and users iterate by annotating the page in ChatGPT's built-in browser.
  - _Relies on:_ Sites invoked via @mention in composer; Sites have their own URL, private or shared; Annotations via built-in browser in ChatGPT _(as of 2026-12-15)_
- A published Site can be given a natural-language scheduled task, such as updating results daily at 9:00 a.m. from connected data. This turns a one-off artifact into a recurring agent job.
  - _Relies on:_ Scheduled update prompt: every day at 9:00 a.m. using connected data _(as of 2026-12-15)_
- Two edit modes are offered side by side: edit the draft directly, or ask ChatGPT to change a specific part. For external Google Docs or files, users sign in through the desktop app's built-in browser and annotate the original next to the conversation.
  - _Relies on:_ Built-in browser in ChatGPT desktop app _(as of 2026-12-15)_
- Spaces hold project artifacts such as plans and slides and can be shared for team access, editing and comments. ChatGPT uses the shared project context when a teammate starts new work there.
  - _Relies on:_ Spaces: shared project containers with comments and shared context _(as of 2026-12-15)_

## Tools, models & APIs mentioned

- **ChatGPT** (product)
- **ChatGPT Pages** (product)
- **ChatGPT Slides** (product)
- **ChatGPT Sites** (product)
- **ChatGPT Spaces** (product)
- **Figma** (product)
- **Google Docs** (product)

## How this applies to AX / design systems

Use the dual edit model (direct edit vs. 'ask to change this part') and the annotate-on-artifact flow as reference patterns for AI component library specs, such as a selection-scoped AI edit affordance and an annotation layer component. The @mention-to-invoke-tool composer pattern and the scheduled-task prompt suggest components for a tool picker and recurring-agent-job confirmation and status in AX. Spaces with inherited project context are a useful model for showing shared-context provenance in a developer portal workspace.

_Relevance 3/5: It shows current artifact-centric AI UX patterns (inline edit vs. ask-to-change, annotations, scheduled agent tasks, shared context spaces), which matter for AX design, but it is a product promo with no design-system or developer-portal depth._

## Best moments

- [0:33](https://www.youtube.com/watch?v=K2RBo4Sety4&t=33s): Notes turned into an editable Page with tables, charts and flow visual
- [1:06](https://www.youtube.com/watch?v=K2RBo4Sety4&t=66s): Turning up reasoning and applying a company slide template
- [2:08](https://www.youtube.com/watch?v=K2RBo4Sety4&t=128s): Sites via @mention, plus annotation-driven iteration in the built-in browser
- [2:43](https://www.youtube.com/watch?v=K2RBo4Sety4&t=163s): Scheduling daily 9am data refresh on the published Site
- [3:15](https://www.youtube.com/watch?v=K2RBo4Sety4&t=195s): Edit modes, external doc annotation and shared Spaces context
