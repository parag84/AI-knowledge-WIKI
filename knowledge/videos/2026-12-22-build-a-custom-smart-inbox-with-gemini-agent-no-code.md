---
title: Build a custom Smart Inbox with Gemini agent (no code)
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=TmPGepej5Cw
video_id: TmPGepej5Cw
published: '2026-12-22'
duration: '23:49'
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

# Build a custom Smart Inbox with Gemini agent (no code)

[![Build a custom Smart Inbox with Gemini agent (no code)](../assets/thumbs/TmPGepej5Cw.webp)](https://www.youtube.com/watch?v=TmPGepej5Cw)

**Google Cloud Tech** · 2026-12-22 · 23:49 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=TmPGepej5Cw)

## Summary

A Google Cloud Tech 'Build It' episode where Devin Chasanoff builds a no-code Smart Inbox web app inside Gemini agent's canvas from a cluttered Gmail inbox. He iterates the layout by prompting and pinning on-canvas notes, adds suggested action buttons that copy context-rich prompts into a batch queue, adds a confidence-grouped cleanup view with user-editable triage rules stored in Gemini's persistent memory, then saves the app to Drive with a scheduled weekday routine. The main takeaway is that agent output can be turned into a personal, generative UI that hands structured prompts back to the agent, with memory and scheduling making it a recurring workflow tool.

## Key insights

- Wrapping an agent's text triage in a custom canvas UI gives the agent an interface. Prioritized emails show as one flat list with details visible at a glance, plus agent-added tags such as 'due today' and '4:00 p.m. window'. The presenter found this more usable than a chat summary.
  - _Relies on:_ Gemini agent canvas; Gemini for business; ~99 unread fake emails _(as of 2026-12-22)_
- Because the canvas app is a standalone sandboxed page, its action buttons copy a ready-to-paste prompt with the email's context embedded instead of calling the agent directly. A queue lets the user batch several actions into one paste back to the agent.
  - _Relies on:_ Canvas is sandboxed to the individual chat; Buttons: draft reply, check calendar, mark as read, custom prompt, add to queue _(as of 2026-12-22)_
- The cleanup view splits low-value mail into 'high confidence safe to clear' and 'low confidence' buckets, each with select-all. A per-item 'flag as important' override is written back as feedback, so bulk actions stay supervised.
  - _Relies on:_ 74 emails bulk marked read in one batch; Inbox went from 99 to 21 unread _(as of 2026-12-22)_
- User corrections become standing triage rules saved to Gemini's persistent memory. A Rules panel in the app header lets the user view and edit them, and a 'memory updated' indicator confirms the save. The speaker says Gemini also updates memory automatically by reflecting on conversations, which Google calls 'dreaming'.
  - _Relies on:_ Gemini persistent memory with 'memory updated' indicator; Google internal term 'dreaming' for memory reflection _(as of 2026-12-22)_
- Gemini asked for confirmation before a destructive bulk action on 74 Gmail threads, and the action offered undo afterward. This is a working example of a confirm-plus-undo approval pattern for agent bulk operations.
  - _Relies on:_ Confirmation prompt before bulk mark-read of 74 threads; Undo available after execution _(as of 2026-12-22)_
- Gemini's canvas has a built-in note feature: click an element, add a note, send it. The pinned context steers iteration, for example removing an unwanted popup or fixing mobile responsiveness on a specific element.
  - _Relies on:_ Canvas 'add note' / 'send note' annotation feature _(as of 2026-12-22)_
- Saving the canvas app to Google Drive makes it available in any chat, for example by asking 'open my smart inbox'. A scheduled routine every weekday at 7:30 a.m. Eastern rescans unread mail, applies the saved rules and refreshes the file.
  - _Relies on:_ Saved to Google Drive; Scheduled routine weekdays 7:30 a.m. ET _(as of 2026-12-22)_

## Tools, models & APIs mentioned

- **Gemini agent** (product)
- **Gemini Canvas** (product)
- **Gemini for business** (product)
- **Gmail** (product)
- **Google Drive** (product)
- **Google Workspace** (product)

## How this applies to AX / design systems

Several patterns here could become AI component library primitives: a confidence-bucketed bulk-action list with select-all and per-item override, an action queue/batch tray, and a visible, editable 'rules / memory' panel. The 'pin a note to an element' interaction is a useful reference for annotation-based feedback components. In a developer portal, the 'copy context-rich prompt' button is a cheap pattern to try: a 'copy for agent' button on API reference items. Also worth noting for the team: confirm-plus-undo on agent bulk operations as the approval-UI baseline.

_Relevance 4/5: The demo shows concrete AX patterns Parag works on: generative UI over agent output, confidence-grouped bulk actions, visible editable memory rules, inline annotation feedback and confirmation for bulk actions. It is a consumer no-code demo, not design-system or dev-portal guidance._

## Best moments

- [7:56](https://www.youtube.com/watch?v=TmPGepej5Cw&t=476s): Pinning a note to a canvas element to steer iteration
- [10:33](https://www.youtube.com/watch?v=TmPGepej5Cw&t=633s): Action buttons that copy context-rich prompts and the batch queue
- [12:09](https://www.youtube.com/watch?v=TmPGepej5Cw&t=729s): Cleanup view grouped by high and low confidence
- [15:46](https://www.youtube.com/watch?v=TmPGepej5Cw&t=946s): Rules panel and persistent memory ('dreaming') explained
- [19:29](https://www.youtube.com/watch?v=TmPGepej5Cw&t=1169s): Confirmation before bulk action on 74 threads, then undo
