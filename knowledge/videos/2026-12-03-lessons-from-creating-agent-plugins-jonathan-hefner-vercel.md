---
title: Lessons from Creating Agent Plugins - Jonathan Hefner, Vercel
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=wz9xCv_UHts
video_id: wz9xCv_UHts
published: '2026-12-03'
duration: '25:05'
topics:
- mcp-tools
- agents
- coding-agents
- ai-security
- startups-product
relevance: 3
status: active
superseded_by: []
---

# Lessons from Creating Agent Plugins - Jonathan Hefner, Vercel

[![Lessons from Creating Agent Plugins - Jonathan Hefner, Vercel](../assets/thumbs/wz9xCv_UHts.webp)](https://www.youtube.com/watch?v=wz9xCv_UHts)

**Agentic AI Foundation** · 2026-12-03 · 25:05 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=wz9xCv_UHts)

## Summary

Jonathan Hefner (Vercel), who helped develop the Agent Plugins, Agent Skills and MCP specifications, gives a talk on how open standards actually get adopted, using Agent Plugins as the case study. He argues that a spec requirement is a promise to consumers that only holds if implementers commit to it, and he illustrates this with a hooks proposal built on a 'portable tool profile', a native-input escape hatch, client namespaces in plugin.json, and pushing concerns like skill dependencies into build and distribution layers. The takeaway is to define the smallest useful shared contract, involve implementers early, leave room for namespaced experimentation, and prefer being 'simply wrong' over 'elaborately wrong'.

## Key insights

- Agent Plugins defines a common package structure so one plugin bundling skills and MCP servers can be published to multiple agent clients. It launched with four initial implementers who committed before release.
  - _Relies on:_ Agent Plugins launched in August; Initial implementers named: OpenAI Codex, VS Code, Cursor, AWS Kiro (transcribed 'Qero'); A compatible clients page on the agent plugins website lists more clients now _(as of 2026-12-03)_
- The proposed hooks design has clients translate their native tool calls into a 'portable tool profile' (operation kind plus target path) instead of standardizing payload contents. A hook handler can then allow or deny file edits across clients without parsing each client's replace-text or patch format.
  - _Relies on:_ Hook example event: before tool call; Portable tool profile deliberately omits the edit contents _(as of 2026-12-03)_
- Original tool names and inputs stay available as an escape hatch, but each use ties a plugin to specific clients and erodes portability. The standard's portable surface should cover enough ordinary needs that reaching for the escape hatch is the exception.
- Client-specific configuration belongs under each client's own namespace, either in the extensions field of plugin.json or in namespaced directories. This stops a popular client's format, such as a top-level hooks.json, from squatting on names a future portable standard would need, and lets maintainers converge on behavior clients have already tried.
  - _Relies on:_ plugin.json has an extensions field for namespaced client config _(as of 2026-12-03)_
- Skill dependencies such as shared scripts or related skills should be solved by build tools, publishers (packs) or packaging formats, not by new skill front-matter fields. Adding fields would commit every compliant tool to versioning and conflict-resolution semantics.
  - _Relies on:_ Agent Skills spec describes a skills directory with a metadata field and allows additional files _(as of 2026-12-03)_
- Hooks are described as the 'thorniest' part of Agent Plugins. A public hooks PR (around PR 89) was opened to the agent plugins repo, with the aim of making hooks the headline feature of version 1.1.
  - _Relies on:_ Hooks PR approx. #89 in the agent plugins repo; Target release: Agent Plugins v1.1 _(as of 2026-12-03)_
- The best way to get implementer buy-in is to involve implementers early so their product vision is represented, rather than handing them a wish-list spec. Failing that, the author should ask whether they would say yes to the proposal if they stood in the implementer's shoes.

## Tools, models & APIs mentioned

- **Agent Plugins** 1.1 (planned) (protocol)
- **Agent Skills** (protocol)
- **Model Context Protocol (MCP)** (protocol)
- **OpenAI Codex** (product)
- **VS Code** (product)
- **Cursor** (product)
- **AWS Kiro** (product)
- **Gemini CLI** (product)

## How this applies to AX / design systems

The 'portable profile plus escape hatch' pattern is a good model for design-system component APIs: give Lit components a small portable prop contract and namespaced slots or extension points for product-specific needs, while tracking how often teams reach for the escape hatch. The namespaced-extensions approach suggests governance rules for design tokens, such as product-prefixed tokens that can later be promoted into core once they converge. For AX, the portable tool profile (operation kind plus path) is exactly the data an approval or permission UI needs, so a tool-call approval component could be designed around that normalized shape. A developer-portal doc page explaining Agent Plugins compatibility per client would also be useful.

_Relevance 3/5: Its lessons on spec governance, escape hatches and namespacing map directly onto design-system and component-API governance, and the Agent Plugins and hooks spec matters for developer portals, but it isn't about UX itself._

## Best moments

- [3:40](https://www.youtube.com/watch?v=wz9xCv_UHts&t=220s): Hooks proposal and the portable tool profile concept
- [5:13](https://www.youtube.com/watch?v=wz9xCv_UHts&t=313s): Escape hatch trade-off and the risk to portability
- [10:55](https://www.youtube.com/watch?v=wz9xCv_UHts&t=655s): Namespaces in plugin.json extensions and why they protect future choices
- [14:34](https://www.youtube.com/watch?v=wz9xCv_UHts&t=874s): Advice on getting implementers to buy in
- [17:17](https://www.youtube.com/watch?v=wz9xCv_UHts&t=1037s): Launch implementers and how the coalition was formed
