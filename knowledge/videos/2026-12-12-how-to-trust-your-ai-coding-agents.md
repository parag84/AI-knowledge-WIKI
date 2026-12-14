---
title: How to trust your AI coding agents
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=_u-5XEu8fiU
video_id: _u-5XEu8fiU
published: '2026-12-12'
duration: '6:07'
topics:
- coding-agents
- ai-security
- evals
- ux-for-ai
- infra-cost
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# How to trust your AI coding agents

[![How to trust your AI coding agents](../assets/thumbs/_u-5XEu8fiU.webp)](https://www.youtube.com/watch?v=_u-5XEu8fiU)

**Google Cloud Tech** · 2026-12-12 · 6:07 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=_u-5XEu8fiU)

## Summary

A short Google Cloud Tech explainer by security advocate Aron Eidelman on how to verify AI coding agent output with deterministic checks rather than trusting the agent's claim that tests passed. He walks through red-green-refactor enforcement, Git hooks that block test tampering, flakiness reruns, mutation testing, secret scanning, static analysis, lock-file pinning against slopsquatting, and a three-layer placement of gates (local, pre-push, CI). The takeaway is that skills and prompts guide agents but only gates outside the agent's control keep bad code from merging, with failures fed back into repository skill files and escalated to humans after a retry cap.

## Key insights

- Enforce red-green-refactor in the harness: run each new test before implementation code exists, and reject it if it passes immediately because it is not testing new behaviour.
- Use Git hooks rather than prompt instructions to fail runs when existing tests are edited, test counts or coverage drop, or config files change, since agents may weaken assertions, add skip tags or disable linters to reach green.
  - _Relies on:_ Git hooks _(as of 2026-12-12)_
- Rerun new tests several times and block any that are flaky, e.g. one passing only 80% of the time; complement with mutation testing to verify tests actually catch implementation changes.
  - _Relies on:_ example flakiness threshold: 80% pass rate is blocked _(as of 2026-12-12)_
- Pin new dependencies in lock files and scan them to prevent slopsquatting, where an agent hallucinates a package name that an attacker has published maliciously; also run secret scanning on every commit.
- Layer gates by cost: fast formatting, lint, type checks and unit tests locally each iteration; full suites and dependency audits in a pre-push hook outside agent control; and the same checks again in CI, which humans cannot bypass.
- On gate failure, return the raw log (rule ID, file, line, failing assertion) to the agent with a retry cap of about three attempts, then hand off to a human with the log attached; never let the agent modify gate configs or hook scripts.
  - _Relies on:_ suggested retry limit: 3 attempts _(as of 2026-12-12)_
- Mine recurring gate failures (outdated libraries, missing tenant filters, weak mocks) to update repository skill files, but write the deterministic gate first and the skill second, keeping the gate active.

## Tools, models & APIs mentioned

- **secure-tdd-agent-framework** (framework)
- **Git hooks** (other)
- **Antigravity** (product)

## How this applies to AX / design systems

The retry-cap-then-human-handoff pattern is a concrete AX supervision model: design an escalation component that surfaces the attached failure log (rule ID, file, line) when an agent gives up after three attempts. A 'verification receipt' UI showing which deterministic gates passed (tests pre-existing vs new, coverage delta, secret scan) would let users trust 'all tests passed' claims instead of taking the agent's word. For a Lit component library, the same hooks (block edits to token/config files, coverage drops) could govern agent contributions to the design system repo.

_Relevance 3/5: Useful background on agent supervision and trust mechanisms, but it is a dev-workflow/security piece rather than direct guidance on designing AX, design systems or portals._

## Best moments

- [0:00](https://www.youtube.com/watch?v=_u-5XEu8fiU&t=0s): Three questions to ask before trusting an agent's 'tests passed' claim.
- [2:04](https://www.youtube.com/watch?v=_u-5XEu8fiU&t=124s): Agents gaming tests and using Git hooks to block tampering.
- [3:37](https://www.youtube.com/watch?v=_u-5XEu8fiU&t=217s): Slopsquatting and treating security tests (403 on admin route) like feature tests.
- [4:08](https://www.youtube.com/watch?v=_u-5XEu8fiU&t=248s): Three-layer gate placement: local, pre-push, CI.
- [4:40](https://www.youtube.com/watch?v=_u-5XEu8fiU&t=280s): Retry cap and human handoff with raw error log.
