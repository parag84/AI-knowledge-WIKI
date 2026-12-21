---
title: Designing a Drone from Scratch with Codex
channel: OpenAI
url: https://www.youtube.com/watch?v=lmYbIq5JTno
video_id: lmYbIq5JTno
published: '2026-12-15'
duration: '5:33'
topics:
- coding-agents
- mcp-tools
- agents
- ux-for-ai
relevance: 2
status: active
superseded_by: []
---

# Designing a Drone from Scratch with Codex

[![Designing a Drone from Scratch with Codex](../assets/thumbs/lmYbIq5JTno.webp)](https://www.youtube.com/watch?v=lmYbIq5JTno)

**OpenAI** · 2026-12-15 · 5:33 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=lmYbIq5JTno)

## Summary

A short OpenAI demo in which Tony Loehr uses Codex with the Physical Engineering plugin to design Lantern 65, a 65 mm indoor quadcopter, covering both the CAD frame and a custom flight controller PCB. Codex models the frame around BETAFPV 0702SE II motors, wires an ICM gyroscope over SPI to an STM F405, lays out a four-layer board in KiCad, runs checks, and catches eight frame collisions in the 3D viewer before anything is ordered. The takeaway is that a coding agent with a domain plugin can carry a hardware project from design through BOM, STL and Gerber files to a JLCPCB quote, with automated checks and visual review catching fit problems early.

## Key insights

- Codex can be extended with domain plugins: the open-source Physical Engineering plugin lets it drive CAD modeling and KiCad PCB layout, not just code.
  - _Relies on:_ Physical Engineering plugin hosted at github.com/openai/community-plugins/tree/main/plugins/physical-engineering; KiCad used for schematic-to-footprint mapping and its 3D viewer _(as of 2026-12-15)_
- The agent ran design-rule style checks, flagged traces too close to the board edge, fixed them, and re-ran the checks until they passed. This is a check, fix, recheck loop the user can supervise.
  - _Relies on:_ four-layer PCB; 26 fitted components; four mounting holes matched to the frame _(as of 2026-12-15)_
- Passing checks did not guarantee physical fit. Only the combined 3D view of board and frame showed corner and canopy-post collisions, which were fixed with fillets and scalloping. Visual verification complemented automated checks.
  - _Relies on:_ eight collisions found in CAD per video description; KiCad 3D viewer _(as of 2026-12-15)_
- Codex produced a complete bill of materials plus STL and Gerber fabrication files, so the boards could be quoted directly from a vendor.
  - _Relies on:_ JLCPCB quote for five assembled boards; BETAFPV 0702SE II motors; STM F405 flight controller; ICM gyroscope over SPI; C03 V2 camera; 1S battery, so no BMS needed _(as of 2026-12-15)_
- The frame modeling followed a stated procedure, 'ribs first, screw holes last'. Codex modeled one motor seat and repeated it four times, leaving clearance and tolerance for rotor guards and 3D printing.
  - _Relies on:_ 65 mm indoor quadcopter _(as of 2026-12-15)_

## Tools, models & APIs mentioned

- **Codex** (product)
- **Physical Engineering plugin** (other)
- **KiCad** (product)
- **JLCPCB** (product)

## How this applies to AX / design systems

This applies mainly as an AX pattern reference. Automated checks plus a combined visual review caught errors the checks alone missed, which suggests agent approval UIs should pair pass/fail results with a rendered preview of the artifact. The plugin-extends-agent model could also guide how a developer portal documents Codex/agent plugins. Otherwise it has little direct bearing on design systems or Lit components.

_Relevance 2/5: This is a hardware-design showcase for Codex plugins, so it touches agent workflows only indirectly and says little about AX, design systems or developer portals._

## Best moments

- [0:33](https://www.youtube.com/watch?v=lmYbIq5JTno&t=33s): 'Ribs first, screw holes last' approach to modeling the frame
- [1:35](https://www.youtube.com/watch?v=lmYbIq5JTno&t=95s): KiCad layout and agent-run checks that fix traces too close to the edge
- [2:41](https://www.youtube.com/watch?v=lmYbIq5JTno&t=161s): 3D viewer reveals collisions between the board and the frame
- [3:41](https://www.youtube.com/watch?v=lmYbIq5JTno&t=221s): BOM, STL and Gerber generation
- [4:43](https://www.youtube.com/watch?v=lmYbIq5JTno&t=283s): JLCPCB quote and design review
