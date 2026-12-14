---
title: Everything new in Claude this month
channel: Claude
url: https://www.youtube.com/watch?v=EuOg5f_Egns
video_id: EuOg5f_Egns
published: '2026-11-23'
duration: '4:29'
topics:
- model-releases
- agents
- ux-for-ai
- mcp-tools
- coding-agents
- ai-security
- agent-memory
relevance: 4
status: active
superseded_by:
- 2026-12-12-how-to-get-the-most-out-of-claude-duet
---

# Everything new in Claude this month

[![Everything new in Claude this month](../assets/thumbs/EuOg5f_Egns.webp)](https://www.youtube.com/watch?v=EuOg5f_Egns)

**Claude** · 2026-11-23 · 4:29 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=EuOg5f_Egns)

## Summary

A 4.5-minute monthly product recap from Anthropic covering new Claude models and apps, including Claude Fable 5.2, the proactive agent app Claude Duet, Meetings, Whiteboards, Sheets, Data, interactive connectors, Claude Code desktop updates and Personal Finance. The recurring pattern is Claude moving into where work already happens: it joins meetings, co-edits sheets, opens partner apps beside the chat and messages users first, while showing exactly what it will do and waiting for approval before sensitive actions. The main takeaway is model routing: Opus 5.5 is the daily driver, Fable 5.2 is for the most ambitious work, and Sonnet or Haiku 5.5 are for smaller scope.

## Key insights

- ~~Claude Duet inverts the prompt-response model. It sends a morning brief, monitors connected apps and messages the user only when something needs attention, and it runs background tasks on its own virtual machine so the user's laptop doesn't need to stay on.~~ ~~superseded~~ → replaced by [How to get the most out of Claude Duet](../videos/2026-12-12-how-to-get-the-most-out-of-claude-duet.md): Claude Duet is now out of research preview (Dec 2026), no longer waitlist-only
  - _Relies on:_ Claude Duet is a research preview with a waitlist; Initial availability: Pro, Max and Ultra subscribers in the US; Runs tasks on its own virtual machine _(as of 2026-11-23)_
- Before a sensitive action such as sending a message or making a payment, Duet shows exactly what it is about to do and waits for approval. This is a concrete approval-gate pattern for delegated agents.
  - _Relies on:_ Approval is required for sensitive actions like sending messages or paying _(as of 2026-11-23)_
- Interactive connectors open partner apps in full beside the conversation. Because the user is already signed in, either the user or Claude can make changes, and the user approves each Claude action as it happens.
  - _Relies on:_ Launch partners: Adobe, Atlassian, Box; Rolling out on web and desktop on all plans _(as of 2026-11-23)_
- In Claude Sheets, Claude edits the same cells as human teammates, and each AI edit is outlined as it lands. This gives a visible attribution pattern for agent edits in shared artifacts.
  - _Relies on:_ Claude Whiteboards and Claude Sheets are in beta; They join Docs, Slides and Design, which launched in September; No file upload is needed _(as of 2026-11-23)_
- Claude Meetings joins a Google Meet as a participant everyone can see. It builds docs and whiteboards live during the call, and it saves the transcript, summary and screen descriptions but never the audio.
  - _Relies on:_ Works with Google Meet via the calendar in Claude; Beta on Team and Enterprise plans; No audio is stored _(as of 2026-11-23)_
- The stated model routing is Opus 5.5 for most coding and knowledge work, Fable 5.2 for the most ambitious open-ended technical work, and Sonnet 5.5 or Haiku 5.5 for smaller scope. Anthropic says Fable 5.2 built a bootable operating system from an empty folder in eight days.
  - _Relies on:_ Claude Fable 5.2 is faster than Fable 5.1; Fable 5.2 is available on all paid plans; Opus, Sonnet and Haiku 5.5 are new; Fable 5.2 built a bootable OS in 8 days _(as of 2026-11-23)_
- Claude Code on desktop now tracks every session in one sidebar. Typing /btw opens a side chat that can read the whole conversation so far without adding anything back into it.
  - _Relies on:_ /btw command; Single session sidebar in Claude Code desktop _(as of 2026-11-23)_

## Tools, models & APIs mentioned

- **Claude Fable** 5.2 (model)
- **Claude Opus** 5.5 (model)
- **Claude Sonnet** 5.5 (model)
- **Claude Haiku** 5.5 (model)
- **Claude Duet** (product)
- **Claude Meetings** (product)
- **Claude Whiteboards** (product)
- **Claude Sheets** (product)
- **Claude Data** (product)
- **Interactive connectors** (product)
- **Claude Code** (product)
- **Personal Finance in Claude** (product)
- **Google Meet** (product)

## How this applies to AX / design systems

Duet's 'show exactly what it's about to do, then wait' behavior is a reference for an action-preview/approval component in an AI component library, worth specifying as a Lit web component with states for pending, approved and rejected. The Sheets pattern of outlining each AI edit as it lands suggests design tokens for agent-attribution highlights in co-edited surfaces. Interactive connectors, which open apps beside the chat with per-action approval, and the /btw side chat, which reads context without writing back, are useful layout and context patterns for a developer portal's assistant. Duet's proactive morning brief and attention-only notifications are worth benchmarking against an AX framework for agent-initiated messaging.

_Relevance 4/5: Several shipped AX patterns map directly onto agentic UX and AI component library work: proactive agent messaging, pre-action approval previews, live co-editing with visible edit outlines, and side-by-side interactive connector panes._

## Best moments

- [0:32](https://www.youtube.com/watch?v=EuOg5f_Egns&t=32s): Claude Duet: proactive agent, background VM and the approval-before-sensitive-action pattern.
- [1:36](https://www.youtube.com/watch?v=EuOg5f_Egns&t=96s): Meetings builds docs and whiteboards live, and Sheets shows AI edits outlined as they land.
- [2:42](https://www.youtube.com/watch?v=EuOg5f_Egns&t=162s): Interactive connectors open partner apps beside the chat with per-action approval.
- [3:13](https://www.youtube.com/watch?v=EuOg5f_Egns&t=193s): Claude Code desktop session sidebar and the /btw side-chat tip.
- [3:44](https://www.youtube.com/watch?v=EuOg5f_Egns&t=224s): Personal Finance's read-only trust model, followed by guidance on which model to use when.
