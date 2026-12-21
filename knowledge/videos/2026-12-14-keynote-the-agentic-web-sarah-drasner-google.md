---
title: 'Keynote: The Agentic Web - Sarah Drasner, Google'
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=8IwsoNrZW1U
video_id: 8IwsoNrZW1U
published: '2026-12-14'
duration: '12:45'
topics:
- mcp-tools
- ux-for-ai
- ai-security
- agents
- evals
- coding-agents
relevance: 5
status: active
superseded_by: []
---

# Keynote: The Agentic Web - Sarah Drasner, Google

[![Keynote: The Agentic Web - Sarah Drasner, Google](../assets/thumbs/8IwsoNrZW1U.webp)](https://www.youtube.com/watch?v=8IwsoNrZW1U)

**Agentic AI Foundation** · 2026-12-14 · 12:45 · relevance 5/5 · [Watch on YouTube](https://www.youtube.com/watch?v=8IwsoNrZW1U)

## Summary

A 12-minute conference keynote by Sarah Drasner (Distinguished Engineer, Google) on how the web is evolving into an 'agentic web' where agents act on users' behalf. She covers layered agent security (origin gating, restricted agent profiles, spotlighting against prompt injection) and demos WebMCP, a browser standard that lets sites expose tools via imperative JS or declarative HTML attributes instead of agents scraping the DOM. The takeaway is that WebMCP is in origin trial, usable now via a polyfill, a React hook and a skill, and positioned as progressive enhancement that also benefits accessibility.

## Key insights

- WebMCP lets a site register tools with structured schemas that the browser exposes to the user's agent, so agents call actions instead of scraping the DOM, accessibility tree or screenshots. It offers two APIs: an imperative JavaScript API and a declarative API using DOM attributes in plain HTML.
  - _Relies on:_ WebMCP imperative API in JS; WebMCP declarative API via HTML DOM attributes; Browser exposes site-registered tools to the user's agent _(as of 2026-12-14)_
- WebMCP tool annotations include a read-only hint, an untrusted-content hint (treat things like user comments as data, not instructions) and a consequential hint telling the agent to return to the user before actions like checkout.
  - _Relies on:_ readOnly hint; untrusted content hint; consequential hint _(as of 2026-12-14)_
- Agent security should be a multi-layered 'Swiss cheese' defense: navigation gating restricts which origins an agent may act on, separate agent profiles limit credentials and spend (e.g. five passwords, $30/week), and spotlighting structurally delimits untrusted content against prompt injection.
  - _Relies on:_ Example agent profile: access to 5 passwords, $30 per week spend limit, no personal info _(as of 2026-12-14)_
- Benchmarks cited from Nakuta show WebMCP is 2.5x to 7.5x faster than DOM actuation, with OpenAI reportedly reporting similar results.
  - _Relies on:_ 2.5x–7.5x faster than DOM actuation (Nakuta benchmarks) _(as of 2026-12-14)_
- WebMCP is client-side and replaces fragile DOM scraping, while MCP is server-side (primarily JSON-RPC 2.0) replacing REST/GraphQL wrappers; they compose, e.g. a WebMCP tool's execute can call an MCP server or REST/GraphQL directly.
  - _Relies on:_ MCP uses JSON-RPC 2.0; Different governing bodies _(as of 2026-12-14)_
- WebMCP is in origin trial and adoptable now via a polyfill, a Chrome-team-maintained React hook (ported to Vue), a scaffolding skill enforcing security best practices, and Chrome DevTools for agents. A Chrome extension using a small evaluation model flags tools whose descriptions overlap when they 'fight' for the same request.
  - _Relies on:_ Stage: origin trial (between proposal and GA); React hook ported to Vue; Chrome extension on Chrome Web Store: 'Jev X WebMCP' (name as transcribed) _(as of 2026-12-14)_
- An in-page agent backed by WebMCP tools enables batch and natural-language operations (scheduling, routines, Gantt generation, theme switching) as progressive enhancement alongside the normal UI, and is a motivating accessibility use case, including for YouTube trials.
  - _Relies on:_ YouTube trialing WebMCP with accessibility as primary motivation _(as of 2026-12-14)_

## Tools, models & APIs mentioned

- **WebMCP** (protocol)
- **Model Context Protocol (MCP)** (protocol)
- **V8** (other)
- **Node.js** (framework)
- **React** (framework)
- **Tailwind** (framework)
- **Vue** (framework)
- **Angular** (framework)
- **Chrome DevTools for agents** (product)
- **WebMCP React hook** (sdk)
- **WebMCP polyfill** (sdk)
- **Jev X WebMCP Chrome extension** (product)

## How this applies to AX / design systems

The declarative WebMCP API (HTML attributes) maps naturally onto Lit/Web Components: a design system could add tool-registration attributes and readOnly/untrusted/consequential hints as first-class component props, so every form or action component is agent-callable by default. The consequential hint is a direct spec hook for approval/confirmation UI in an AI component library. For developer portals, expose doc search and API-try-it actions as WebMCP tools and write a 'WebMCP vs MCP' explainer page. An experiment: build an in-page agent sidebar as progressive enhancement and test tool-description overlap with the extension.

_Relevance 5/5: WebMCP's declarative HTML attributes, consequential/untrusted hints and in-page agent patterns directly affect how Parag would design AX, Web Component libraries and developer portals._

## Best moments

- [2:39](https://www.youtube.com/watch?v=8IwsoNrZW1U&t=159s): Layered agent security: origin gating, restricted agent profiles, spotlighting
- [4:46](https://www.youtube.com/watch?v=8IwsoNrZW1U&t=286s): Side-by-side demo of DOM scraping vs WebMCP tool calls
- [5:49](https://www.youtube.com/watch?v=8IwsoNrZW1U&t=349s): Imperative vs declarative APIs and security hint annotations
- [7:20](https://www.youtube.com/watch?v=8IwsoNrZW1U&t=440s): Live in-page agent demo and accessibility/progressive enhancement argument
- [9:25](https://www.youtube.com/watch?v=8IwsoNrZW1U&t=565s): WebMCP vs MCP differences, origin trial status, polyfill, React hook, skill
