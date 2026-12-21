---
title: What’s new for ChatGPT plugin developers
channel: OpenAI
url: https://www.youtube.com/watch?v=bu_S9DR5cjs
video_id: bu_S9DR5cjs
published: '2026-12-18'
duration: '5:31'
topics:
- mcp-tools
- ux-for-ai
- startups-product
- coding-agents
- infra-cost
- evals
relevance: 4
status: active
superseded_by: []
---

# What’s new for ChatGPT plugin developers

[![What’s new for ChatGPT plugin developers](../assets/thumbs/bu_S9DR5cjs.webp)](https://www.youtube.com/watch?v=bu_S9DR5cjs)

**OpenAI** · 2026-12-18 · 5:31 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=bu_S9DR5cjs)

## Summary

A short OpenAI product walkthrough by Corey Ching covering updates for ChatGPT plugin developers: plugin extensions with WebMCP and device permissions, a revamped submission flow, automatic MCP server updates, and a new analytics dashboard. The demo uses a 3D-model sample plugin (Bits and Bolts) to show front-end tools exposed via WebMCP and microphone access, then walks through zip-based submission with automated validation and Codex-assisted fixes. The main takeaway is that plugin publishing is now continuous for MCP tool changes, and developers get funnel, retention and per-tool usage metrics to diagnose onboarding drop-off.

## Key insights

- WebMCP lets a plugin expose tools directly from its front end, so ChatGPT can manipulate the embedded UI (e.g. rotate a 3D model), alongside the server-side MCP tools used to fetch data.
  - _Relies on:_ WebMCP support added to ChatGPT plugin extensions; Bits and Bolts sample plugin uses a 3D model viewer _(as of 2026-12-18)_
- Plugin extensions can now request native device permissions such as camera, location and microphone, enabling voice-driven interaction inside an embedded plugin UI.
  - _Relies on:_ Permissions mentioned: camera, location, audio/microphone _(as of 2026-12-18)_
- Plugins are submitted as a single zip containing metadata, skills and MCP server config; the portal auto-validates it, flags issues like a missing skill description (which ChatGPT uses to decide when to invoke the skill), and lets you copy issues into Codex to fix them.
  - _Relies on:_ Submission at platform.openai.com/plugins; Zip contains plugin metadata, skills, MCP server configuration; Issues can be copied into Codex _(as of 2026-12-18)_
- Review requires examples of when the plugin should and shouldn't be used, a short video walkthrough, and a test account if auth is needed; after approval the developer chooses when to publish.
  - _Relies on:_ Review details: should/shouldn't-use examples, video walkthrough, test account _(as of 2026-12-18)_
- Hosted MCP servers are rescanned daily so new or changed tools go live after automated checks without resubmission, with a manual rescan trigger and a diff of live vs. changed; metadata or skill changes still need a new zip.
  - _Relies on:_ Daily automatic MCP server scan; Manual scan trigger available _(as of 2026-12-18)_
- The analytics dashboard shows an activation funnel; in sample data, of 100 installs about 50 connected an account and 29 used it successfully, pointing to auth/onboarding as the main drop-off to investigate.
  - _Relies on:_ Sample plugin Inkpollen; 100 installs -> ~50 connected -> 29 successful use over last 90 days; Retention shown at weeks 1, 2 and 4 _(as of 2026-12-18)_
- Per-tool metrics include call count, unique users, latency and error rate; compare calls with unique users because polling tools (e.g. checking if a video is ready) inflate call counts without reflecting feature popularity.
  - _Relies on:_ Metrics: calls, unique users, response time, error rate per tool and skill _(as of 2026-12-18)_

## Tools, models & APIs mentioned

- **ChatGPT** (product)
- **Codex** (product)
- **WebMCP** (protocol)
- **Model Context Protocol (MCP)** (protocol)
- **OpenAI Platform plugins portal** (product)
- **Codex Micro** (product)

## How this applies to AX / design systems

WebMCP's front-end tools mean Lit/Web Components in an embedded agent surface could expose their own controls as agent-callable tools, worth an experiment on a design-system component (e.g. a viewer or form) that registers WebMCP tools. The submission flow is a strong reference for a developer-portal pattern: upload, inline validation with fix recommendations, 'copy to coding agent' action, and a live-vs-pending diff. The analytics page (activation funnel, week 1/2/4 retention, per-tool calls vs. unique users vs. errors) is a good template for an agent/tool observability dashboard in a developer portal, and the permission-request moment for mic/camera is an AX trust pattern to spec in the component library.

_Relevance 4/5: WebMCP front-end tools, plugin extension UI inside ChatGPT, a validation-driven submission flow and a developer analytics dashboard map directly onto AX and developer-portal design work._

## Best moments

- [0:50](https://www.youtube.com/watch?v=bu_S9DR5cjs&t=50s): WebMCP explained: tools exposed from the front end manipulating the 3D model
- [1:02](https://www.youtube.com/watch?v=bu_S9DR5cjs&t=62s): Voice interaction with native device permissions in a plugin extension
- [1:32](https://www.youtube.com/watch?v=bu_S9DR5cjs&t=92s): Zip-based submission with automated validation and copy-to-Codex fixes
- [3:04](https://www.youtube.com/watch?v=bu_S9DR5cjs&t=184s): Daily MCP server rescans and change diffing without resubmission
- [3:37](https://www.youtube.com/watch?v=bu_S9DR5cjs&t=217s): Analytics dashboard: activation funnel, retention, per-tool usage caveat
