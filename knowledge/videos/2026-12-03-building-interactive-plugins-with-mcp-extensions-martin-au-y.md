---
title: Building Interactive Plugins With MCP Extensions - Martin Au-yeung, OpenAI
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=IsLxUZpwlSA
video_id: IsLxUZpwlSA
published: '2026-12-03'
duration: '15:04'
topics:
- mcp-tools
- ux-for-ai
- agents
- agent-memory
- coding-agents
relevance: 5
status: active
superseded_by: []
---

# Building Interactive Plugins With MCP Extensions - Martin Au-yeung, OpenAI

[![Building Interactive Plugins With MCP Extensions - Martin Au-yeung, OpenAI](../assets/thumbs/IsLxUZpwlSA.webp)](https://www.youtube.com/watch?v=IsLxUZpwlSA)

**Agentic AI Foundation** · 2026-12-03 · 15:04 · relevance 5/5 · [Watch on YouTube](https://www.youtube.com/watch?v=IsLxUZpwlSA)

## Summary

A conference talk by Martin Au-yeung from OpenAI's plugin developer platform team showing how to build an interactive ChatGPT plugin in three layers: an MCP server, an MCP app UI and the new MCP extensions. Using a go-kart race replay, he shows a tool returning telemetry JSON, an MCP app rendering it as a chart in the conversation, and extensions that dock the app beside the chat, pass the user's on-screen selection to the model, and offer composer mentions for picking turns. The main takeaway is that MCP extensions let users point, select and drag inside an app instead of typing names and timestamps, which turns tool UIs into native-feeling, context-sharing surfaces.

## Key insights

- An MCP tool is linked to its interactive UI through metadata on the server: a resource URI points to the chart's HTML resource. On the front end, an on-tool-result handler receives the tool's JSON and decides how to render it, using plain HTML/CSS/JS or a framework like React.
  - _Relies on:_ resource URI metadata links a tool to an HTML UI resource; front-end handler runs when the tool result arrives; UI can be built in HTML/CSS/JS or React _(as of 2026-12-03)_
- The conversation panel extension is enabled by adding a thread entry point to the tool's metadata. The host (ChatGPT desktop app) can then show the app beside the chat or full screen, so users don't have to ask the model to reopen it.
  - _Relies on:_ conversation panel extension; thread entry point metadata; example tool: open race; host: ChatGPT desktop app _(as of 2026-12-03)_
- The model app context extension lets the front end push the user's current selection to the model through an update-model-context call. In the demo this was the selected drivers and a playback timestamp of about 24s, so the user could ask "what happened here?" without naming anything.
  - _Relies on:_ model app context extension; update model context call from the front end; content passed: drivers and playback timestamp _(as of 2026-12-03)_
- Composer mentions expose a search tool (e.g. search turns) to the host through mentions/search metadata. Users press tab in the composer to pick from suggested entities instead of typing them, though the speaker called the feature flaky in the live demo.
  - _Relies on:_ composer mentions extension; mentions/search metadata; example tool: search turns; tab in composer triggers suggestions _(as of 2026-12-03)_
- Context can enter a conversation from either side: by selecting inside the app UI, or by mentioning entities in the composer. Designing for both entry points removes the need for users to describe referents in prose.
- OpenAI offers a "plugin creator" plugin that scaffolds an interactive plugin from an existing MCP server and a description, generating the extension metadata for you.
  - _Relies on:_ plugin creator on OpenAI's plugin platform _(as of 2026-12-03)_

## Tools, models & APIs mentioned

- **Model Context Protocol (MCP)** (protocol)
- **MCP Apps** (protocol)
- **MCP extensions** (protocol)
- **ChatGPT desktop app** (product)
- **Plugin creator** (product)
- **React** (framework)

## How this applies to AX / design systems

These extensions define three reusable AX primitives worth adding to an AI component library: a dockable or full-screen app panel next to the chat thread, a "selection as context" chip that shows what will be sent to the model, and an @/tab mention picker in the composer backed by a search tool. Parag could prototype a Lit web component that emits update-model-context payloads from a selectable chart, with a visible context indicator so users can trust what the agent sees. For developer portals, the metadata fields (resource URI, thread entry point, mentions/search) deserve a dedicated doc page with paired UI-to-metadata diagrams.

_Relevance 5/5: The talk shows concrete new interaction patterns for agentic UX: side-panel apps, selection-as-context and composer mentions, all wired through MCP metadata, which maps directly onto Parag's AI component library and AX work._

## Best moments

- [1:02](https://www.youtube.com/watch?v=IsLxUZpwlSA&t=62s): Overview of the three layers: MCP server, MCP app and MCP extensions
- [5:21](https://www.youtube.com/watch?v=IsLxUZpwlSA&t=321s): How resource URI metadata and the on-tool-result handler connect a tool to its chart UI
- [6:24](https://www.youtube.com/watch?v=IsLxUZpwlSA&t=384s): Demo of selecting cars in the replay and asking 'what happened here' with context passed automatically
- [9:02](https://www.youtube.com/watch?v=IsLxUZpwlSA&t=542s): Explanation of the conversation panel, model app context and composer mentions extensions
- [10:36](https://www.youtube.com/watch?v=IsLxUZpwlSA&t=636s): Code-level walkthrough of the thread entry point, update model context and mentions/search metadata
