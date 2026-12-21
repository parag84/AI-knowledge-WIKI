---
title: 'Prompts vs skills: Why long prompts fail AI coding agents'
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=_2uQUmZHmCA
video_id: _2uQUmZHmCA
published: '2026-12-15'
duration: '4:45'
topics:
- coding-agents
- mcp-tools
- agent-memory
- agents
relevance: 4
status: active
superseded_by: []
---

# Prompts vs skills: Why long prompts fail AI coding agents

[![Prompts vs skills: Why long prompts fail AI coding agents](../assets/thumbs/_2uQUmZHmCA.webp)](https://www.youtube.com/watch?v=_2uQUmZHmCA)

**Google Cloud Tech** · 2026-12-15 · 4:45 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=_2uQUmZHmCA)

## Summary

A short Google Cloud Tech explainer by Remigiusz Samborski on why long system prompts degrade AI coding agents and how the open Agent Skills specification (SKILL.md) fixes this. It explains the skill folder structure, three-stage Progressive Disclosure (Discovery, Activation, Execution), and when to bundle skills, rules and MCP servers into a plugin.json plugin, then demos installing the Google Cloud Developer plugin in Antigravity and via the agy CLI. The takeaway is to package workflows as small, lazily loaded skills and reserve plugins for complex domains that need multiple skills plus live MCP servers.

## Key insights

- Putting large rule sets (e.g. 50 pages of team docs) into a system prompt bloats context and makes coding agents worse; package them as skills instead.
  - _Relies on:_ Agent Skills specification open-sourced December 2025; Supported in Claude Code, Codex, Antigravity and most major coding harnesses _(as of 2026-12-15)_
- A skill is just a portable folder containing a SKILL.md with short metadata describing when to use it, Markdown instructions on how to do the job, and optional folders for helper scripts or reference docs.
  - _Relies on:_ SKILL.md file format: metadata header + Markdown body; Optional scripts and reference doc folders _(as of 2026-12-15)_
- Progressive Disclosure loads skills in three stages: Discovery (only name and description at startup), Activation (full SKILL.md when the prompt matches the description), and Execution (extra files or scripts only when that step needs them), so 100+ skills can be available without clogging context.
  - _Relies on:_ Three stages: Discovery, Activation, Execution _(as of 2026-12-15)_
- Use a single standalone skill for narrow workflows like PR formatting or a database migration; wrapping one skill in a plugin is overkill. Plugins pay off when a domain needs multiple skills, live MCP servers and routing rules bundled via a plugin.json manifest.
  - _Relies on:_ plugin.json manifest bundles skills, rules and MCP servers _(as of 2026-12-15)_
- The Google Cloud Developer plugin grounds answers in live docs via the Developer Knowledge MCP server, adds IAM and billing guardrails, and gives on-demand access to 150+ Google Cloud skills; the installed version shown lists five skills, one rule and one MCP server.
  - _Relies on:_ Google Cloud Developer plugin; Developer Knowledge MCP server; Over 150 Google Cloud skills; Installed plugin shows 5 skills, 1 rule, 1 MCP server; Install via Antigravity Customizations > Build with Google, or 'agy plugin install' _(as of 2026-12-15)_

## Tools, models & APIs mentioned

- **Agent Skills (SKILL.md)** (protocol)
- **Claude Code** (product)
- **Codex** (product)
- **Antigravity** (product)
- **agy CLI** (product)
- **Google Cloud Developer plugin** (product)
- **Developer Knowledge MCP server** (api)
- **plugin.json** (other)
- **GKE** (product)
- **Cloud Run** (product)

## How this applies to AX / design systems

Parag could author a design-system skill (SKILL.md) that teaches coding agents how to use Lit components, tokens and governance rules, with the description tuned so it activates only on UI tasks and reference docs loaded at Execution. For a richer setup, a plugin.json bundling component-usage skills, a lint rule and a docs MCP server mirrors Google's plugin and could become an installable 'design system for agents'. On developer portals, a docs page offering one-click skill/plugin install plus a docs MCP endpoint is a concrete pattern to prototype. The Discovery/Activation/Execution model also suggests UI for showing users which skills an agent has loaded, an AX transparency affordance.

_Relevance 4/5: Agent Skills and plugin manifests are a direct way to encode design-system and component-library rules for coding agents, and the progressive-disclosure model applies to how developer portals should expose docs to agents._

## Best moments

- [0:00](https://www.youtube.com/watch?v=_2uQUmZHmCA&t=0s): Problem framing: why long prompts and static training data make coding agents fail
- [0:52](https://www.youtube.com/watch?v=_2uQUmZHmCA&t=52s): Anatomy of a SKILL.md folder and the Matrix analogy
- [1:34](https://www.youtube.com/watch?v=_2uQUmZHmCA&t=94s): Progressive Disclosure three-stage loading explained
- [2:04](https://www.youtube.com/watch?v=_2uQUmZHmCA&t=124s): When a single skill is enough vs. when to use a plugin.json plugin
- [3:05](https://www.youtube.com/watch?v=_2uQUmZHmCA&t=185s): Live install of the Google Cloud Developer plugin and grounded GKE vs Cloud Run answer
