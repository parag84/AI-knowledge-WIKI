---
title: Experiment with SVG & 3D Design with the Codex Plugin
channel: OpenAI
url: https://www.youtube.com/watch?v=1u0hTd86_HU
video_id: 1u0hTd86_HU
published: '2026-11-24'
duration: '4:56'
topics:
- coding-agents
- mcp-tools
- ux-for-ai
- agents
- evals
relevance: 3
status: active
superseded_by: []
---

# Experiment with SVG & 3D Design with the Codex Plugin

[![Experiment with SVG & 3D Design with the Codex Plugin](../assets/thumbs/1u0hTd86_HU.webp)](https://www.youtube.com/watch?v=1u0hTd86_HU)

**OpenAI** · 2026-11-24 · 4:56 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=1u0hTd86_HU)

## Summary

OpenAI developer advocate Craig Dennis demos the SVG & 3D Design plugin for Codex, aimed at developers with no visual design or Blender skills. He shows how the plugin generates a reference image with OpenAI image models, then turns it into editable SVG code or a 3D model, and refines it through plain-language requests, including driving Blender with built-in checks. The takeaway is that code-based visual assets such as SVG motion graphics, interactive eyes and 3D models are now accessible to non-designers, with the plugin encoding best practices along the way.

## Key insights

- The Codex SVG & 3D Design plugin uses a two-step pipeline: it first generates a raster reference image with OpenAI image models, then builds an editable SVG or 3D model from that reference.
  - _Relies on:_ Plugin name: SVG & 3D Design; Runs inside Codex; Uses OpenAI image models to create a reference image first _(as of 2026-11-24)_
- Because the output is SVG code, interactive behaviour such as a character's eyes following the cursor can be added by changing a small piece of the code rather than redrawing the asset.
  - _Relies on:_ SVG output is editable code; Cursor-following eyes demo _(as of 2026-11-24)_
- The plugin guides Codex through Blender with explicit verification steps, such as checking the model from another angle and reopening the exported file, so the agent self-checks visual output.
  - _Relies on:_ Blender integration; Practices: check model from another angle, reopen the export _(as of 2026-11-24)_
- Assets stay as working files that the user can keep editing (change a shape, open the model in Blender), and further changes can be requested in plain language rather than through a one-shot generation.
  - _Relies on:_ Model can be opened in Blender for manual editing _(as of 2026-11-24)_
- The plugin is positioned as packaging domain best practices so that non-designers can produce visual assets. Its value is described as encoded expertise rather than raw model capability.
  - _Relies on:_ Plugin 'knows best practices'; Companion guide: From concept art to editable SVGs and 3D scenes _(as of 2026-11-24)_

## Tools, models & APIs mentioned

- **Codex** (product)
- **SVG & 3D Design plugin** (product)
- **Blender** (product)
- **OpenAI image models** (model)
- **SVG** (other)

## How this applies to AX / design systems

Parag could test whether the plugin can generate design-system iconography or illustrations as clean SVGs, then check the output against token conventions such as currentColor fills and viewBox standards before wrapping them in Lit icon components. Its pattern of generating, verifying from another angle, then re-opening the export is a useful model for designing agent self-verification and progress UI in AX. For developer portals, interactive SVG explainers like the cursor-following eyes demo could enrich API docs and onboarding.

_Relevance 3/5: It is a light promotional demo, but it touches design-asset generation as code (SVG) inside a coding agent, which sits next to Parag's design-system and component work._

## Best moments

- [2:01](https://www.youtube.com/watch?v=1u0hTd86_HU&t=121s): Cursor-following eyes as a small SVG code change
- [3:04](https://www.youtube.com/watch?v=1u0hTd86_HU&t=184s): How the plugin goes from a reference image to an SVG or 3D model and keeps it editable
- [3:34](https://www.youtube.com/watch?v=1u0hTd86_HU&t=214s): Blender workflow with agent self-checks (another angle, reopening the export)
