---
title: The Context ft. Byre
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=zRCfh7qjHG8
video_id: zRCfh7qjHG8
published: '2026-12-11'
duration: '36:21'
topics:
- ai-security
- coding-agents
- ux-for-ai
- agents
relevance: 3
status: active
superseded_by: []
---

# The Context ft. Byre

[![The Context ft. Byre](../assets/thumbs/zRCfh7qjHG8.webp)](https://www.youtube.com/watch?v=zRCfh7qjHG8)

**Agentic AI Foundation** · 2026-12-11 · 36:21 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=zRCfh7qjHG8)

## Summary

An episode of The Context livestream from the Agentic AI Foundation featuring Peter Sergeant presenting Byre, an open-source MIT-licensed Docker-based sandbox for coding agents, followed by a panel discussion on sandbox adoption. The core argument is that agents get more useful with more access, but people have "sleepwalked" into giving agents unfettered machine access, and sandboxing should become as expected as a password manager. The main takeaway is that sandbox adoption is blocked by poor ergonomics and credential/auth UX rather than technology, and will be driven by autonomy needs (running many agents) and enterprise/peer pressure more than security education.

## Key insights

- Byre's design principle is that it should be entirely clear at every point exactly what access an agent has been given, with all access explicitly configured; this is a permission-transparency pattern applicable to agent UIs generally.
  - _Relies on:_ Byre scopes an agent to the current working directory by default, with explicit extra mounts, skills, MCPs and transcripts per project _(as of 2026-12-11)_
- Byre is a thin wrapper around Docker: a single 'byre develop' command drops you into your configured agent in the current folder, and you can export the underlying Dockerfiles to stop using it, with no service or lock-in.
  - _Relies on:_ Command: byre develop; MIT licensed, single maintainer; Uses Docker containers, not VMs; threat model is a careless agent, not a targeted escape _(as of 2026-12-11)_
- Developer machines hold large amounts of hidden credentials ('digital toxic waste') in bash history, app caches and editor caches, so attacker-driven agents with cheap inference can mine them far more thoroughly than one-off scans.
  - _Relies on:_ VS Code caches the most recent copy of every file opened; Example of attackers using ~$5 of stolen OpenRouter tokens to sift data _(as of 2026-12-11)_
- Panelists argue sandbox adoption is driven by wanting more autonomy (running many parallel agents unwatched) rather than security; at scale agents stomp on each other, e.g. running pkill and killing host processes.
- The unsolved problem is UX, not isolation tech: credential management, OAuth subscriptions inside sandboxes, and authorization are the hardest parts, and tooling needs to be as easy as running Claude directly.
  - _Relies on:_ Byre currently uses encrypted credentials unlocked by password at launch _(as of 2026-12-11)_
- Byre offers a terminal UI for adding mounts and per-box config because asking developers to edit configuration files adds too much friction to try a comfortable workflow.
  - _Relies on:_ Per-box config files can be edited directly or via TUI _(as of 2026-12-11)_

## Tools, models & APIs mentioned

- **Byre** (product)
- **Docker** (product)
- **Claude Code** (product)
- **Codex** (product)
- **Claude Desktop** (product)
- **Disco Box** (product)
- **OpenRouter** (api)
- **VS Code** (product)
- **Model Context Protocol** (protocol)

## How this applies to AX / design systems

The 'always clear what access you've granted' principle maps directly to AX patterns: an agent permission inventory panel, explicit scope chips on agent sessions, and an easy revoke flow, since speakers note taking access back must be a conscious act. The 'allow it this once' creep suggests designing approval UI that surfaces cumulative grants rather than one-off yes/no prompts. For a developer portal, a 'run agents sandboxed in five minutes' guide and credential/OAuth-in-sandbox docs address the gap the panel identifies.

_Relevance 3/5: Useful background on agent containment and the trust/permission UX around coding agents, but it is developer-tooling focused rather than directly about designing AX, design systems or portals._

## Best moments

- [2:02](https://www.youtube.com/watch?v=zRCfh7qjHG8&t=122s): Byre overview: scoped folders, skills, MCPs, transcripts and adversarial review across agents
- [3:38](https://www.youtube.com/watch?v=zRCfh7qjHG8&t=218s): Digital toxic waste on laptops and the VS Code cache surprise
- [9:21](https://www.youtube.com/watch?v=zRCfh7qjHG8&t=561s): Design principle: always clear what access has been given; slow creep of permissions
- [14:34](https://www.youtube.com/watch?v=zRCfh7qjHG8&t=874s): Sandboxing adoption driven by autonomy and running many agents, not security
- [27:27](https://www.youtube.com/watch?v=zRCfh7qjHG8&t=1647s): Tooling is terrible; sandboxing is a user experience problem, credentials are hardest
