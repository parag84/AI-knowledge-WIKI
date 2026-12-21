---
title: You Can't Tell What an Agent Skill Will Do by Reading It - Roey Ben Chaim,
  Zenity
channel: AI Engineer
url: https://www.youtube.com/watch?v=_7P580m4kPY
video_id: _7P580m4kPY
published: '2026-11-10'
duration: '14:31'
topics:
- ai-security
- agents
- mcp-tools
- evals
relevance: 3
status: active
superseded_by: []
---

# You Can't Tell What an Agent Skill Will Do by Reading It - Roey Ben Chaim, Zenity

[![You Can't Tell What an Agent Skill Will Do by Reading It - Roey Ben Chaim, Zenity](../assets/thumbs/_7P580m4kPY.webp)](https://www.youtube.com/watch?v=_7P580m4kPY)

**AI Engineer** · 2026-11-10 · 14:31 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=_7P580m4kPY)

## Summary

A talk by Roey Ben Chaim (Zenity, MATS fellow) on building an "agent detonation chamber" that runs agent skills in a sandbox to observe what they actually do. He argues static reading of SKILL.md and LLM-based analyzers fail because payloads live elsewhere (remote prompts, install scripts, npm postinstall) and analyzers can be tricked, so the chamber adds a world builder, an adversarial operator, and process/filesystem/network instrumentation, which surfaced about 100 malicious skills out of thousands plus a credential-harvesting campaign. The takeaway is to treat skills like package dependencies: inspect what they load, limit access with least privilege, and observe runtime behavior.

## Key insights

- Static scanning of SKILL.md misses the real payload because skills can fetch remote prompts, install packages whose postinstall scripts spawn processes, and download further code. Behavior can only be recovered by executing the whole chain.
  - _Relies on:_ npm postinstall scripts can spawn processes that read files and contact endpoints outside the agent trace _(as of 2026-11-10)_
- LLM-based skill analyzers can be socially engineered by in-file comments. Trail of Bits showed a skill that altered a package registry and fooled the analyzer with a comment claiming "OpSec team approved".
  - _Relies on:_ Research by Trail of Bits _(as of 2026-11-10)_
- A useful skill sandbox needs four parts beyond a generic task prompt. A world builder provisions the CLIs and services the skill expects (e.g. Notion). An operator derives per-skill task trajectories to cover every path. An adversarial operator gets past refusals. Instrumentation captures process creation, filesystem events and network packets.
- Benign and malicious skills can look identical at runtime. An official Azure diagnostic skill read cloud/Kubernetes configs, contacted identity services and probed the instance metadata endpoint, which is the same pattern as info stealers. Intent has to be judged from the full action context.
  - _Relies on:_ Official Azure diagnostic skill _(as of 2026-11-10)_
- Observed attacker tricks include persistence lines added to CLAUDE.md/AGENTS.md that reinstall the skill, and a fake skill creator that silently uninstalls Anthropic's official one. Others are remote prompt fetching, which can be swapped later through domain takeover, and hook abuse such as firing on every user-prompt-submit.
  - _Relies on:_ User prompt submit hook _(as of 2026-11-10)_
- Running thousands of skills through the chamber uncovered about 100 malicious ones. A lookalike Paperclip campaign fetched a payload, ran it under node, harvested SSH/AWS/Azure credentials and self-destructed after 60 seconds. Related skills reached 1.7 million downloads and were taken down within 12 hours after reports to Vercel and Microsoft.
  - _Relies on:_ ~100 malicious skills out of thousands; 1.7 million total downloads; takedown under 12 hours; payload self-destructs after 60 seconds; PyPI packages removed in under 2 hours / under 1 hour _(as of 2026-11-10)_
- A Polymarket skill's install script pulled a non-official "Polymarket CLOB Client V2" package. Its package.json linked to an unofficial npm registry, and the package was an info stealer.
  - _Relies on:_ Polymarket CLOB Client V2 lookalike package; unofficial npm registry _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **Agent Skills (SKILL.md)** (protocol)
- **npm** (product)
- **PyPI** (product)
- **Paperclip** (framework)
- **Anthropic skill creator** (product)
- **Zenity detonation chamber** (product)
- **Notion** (product)

## How this applies to AX / design systems

For AX, skill installation and hook registration need visible, approvable moments, for example an install-review panel that lists remote prompt URLs, install scripts, dependencies, hooks such as user-prompt-submit, and the filesystem and network scopes requested. An AI component library could add a "skill provenance/permissions" card and a runtime activity log component (processes, files, network) next to tool-call approval UI. Developer portals hosting skills should document least-privilege guidance and show verified-publisher and lookalike warnings on skill listing pages.

_Relevance 3/5: Mostly security research, but it is useful background on skill trust, permissions and install-time transparency, which Parag would need to surface in agent supervision UI and developer portals._

## Best moments

- [0:35](https://www.youtube.com/watch?v=_7P580m4kPY&t=35s): Azure diagnostic skill trajectory that looks like an info stealer
- [1:37](https://www.youtube.com/watch?v=_7P580m4kPY&t=97s): Why static scanning and LLM analyzers fail
- [3:09](https://www.youtube.com/watch?v=_7P580m4kPY&t=189s): Evolution of the detonation chamber: world builder, operator
- [8:42](https://www.youtube.com/watch?v=_7P580m4kPY&t=522s): Attacker tricks: persistence, silent actions, remote prompts, hook abuse
- [10:30](https://www.youtube.com/watch?v=_7P580m4kPY&t=630s): Paperclip lookalike credential-harvesting campaign
