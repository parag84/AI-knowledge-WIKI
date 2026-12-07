---
title: Build an automated secure coding loop with CodeMender
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=yWZFXxyJ8NI
video_id: yWZFXxyJ8NI
published: '2026-12-01'
duration: '3:44'
topics:
- coding-agents
- ai-security
- agents
- ux-for-ai
relevance: 3
status: active
superseded_by: []
---

# Build an automated secure coding loop with CodeMender

[![Build an automated secure coding loop with CodeMender](../assets/thumbs/yWZFXxyJ8NI.webp)](https://www.youtube.com/watch?v=yWZFXxyJ8NI)

**Google Cloud Tech** · 2026-12-01 · 3:44 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=yWZFXxyJ8NI)

## Summary

Final episode of Google Cloud Tech's three-part CodeMender series, showing a live end-to-end secure coding loop around a coding agent. The agent writes a threat model, tests and code, then a PreToolUse pre-push hook runs cm find and cm fix, re-runs tests, and escalates unresolved findings to cm verify in an isolated sandbox before denying a push or pulling in a human. The takeaway is a remediation funnel: most pushes come out clean thanks to security skills, a small share needs sandbox verification, only confirmed exploits block the push, and --no-verify plus a GitHub Action keep the loop low-friction.

## Key insights

- Put a PreToolUse hook on the agent's push action. The hook runs cm find, applies cm fix immediately instead of waiting for a full cm verify pass, then re-runs the local test suite to confirm the patch didn't break anything.
  - _Relies on:_ CodeMender CLI commands: cm find, cm fix, cm verify; Hook type: PreToolUse hook triggered on push _(as of 2026-12-01)_
- Escalate only when needed. If a fix fails unit tests or CodeMender can't fully fix the issue, cm verify runs in an isolated sandbox to check whether the vulnerable path is actually reachable.
  - _Relies on:_ cm verify runs in an isolated sandbox; Escalation triggers: fix fails tests, or the finding is not fully fixable _(as of 2026-12-01)_
- The verification result decides the outcome. An unverifiable path gets a note appended to the commit and the engineer decides. A confirmed exploit trace denies the push and triggers human review.
- Giving the agent proactive security skills at each stage (threat model, tests, code) means the vast majority of pushes pass cleanly, so developers never need to run CodeMender manually.
- Treat the local hook as a pre-review helper rather than a hard gate. Developers can bypass it with --no-verify for work-in-progress branches, while issues like hardcoded API keys should stay hard-blocked.
  - _Relies on:_ git --no-verify flag bypasses the pre-push hook _(as of 2026-12-01)_
- A companion GitHub Action scans PR diffs, posts low-friction suggestions and assigns issues back to developers with full context, without slowing the delivery pipeline.
  - _Relies on:_ GitHub Action for CodeMender PR diff scanning _(as of 2026-12-01)_

## Tools, models & APIs mentioned

- **CodeMender** (product)
- **cm CLI (find/fix/verify)** (sdk)
- **GitHub Actions** (product)

## How this applies to AX / design systems

The find → fix → verify → human funnel maps directly onto an AX escalation pattern. Agents act autonomously by default, attach annotations when unsure (the commit note), and only interrupt the person when risk is confirmed. Parag could model this as a tiered status/approval component with states such as clean, auto-fixed, needs-verification, blocked-awaiting-review, and a visible override affordance like --no-verify. For a developer portal, the funnel is a good candidate for a diagram on a 'securing coding agents' guide page.

_Relevance 3/5: The video is about DevSecOps tooling for coding agents, not UX, but its tiered escalation and human-in-the-loop funnel is a useful reference pattern for designing agent supervision and approval UI._

## Best moments

- [0:34](https://www.youtube.com/watch?v=yWZFXxyJ8NI&t=34s): Walkthrough of how the pre-push hook chains cm find, cm fix and tests
- [1:39](https://www.youtube.com/watch?v=yWZFXxyJ8NI&t=99s): Escalation to cm verify in a sandbox and the rules for when a push is denied
- [2:11](https://www.youtube.com/watch?v=yWZFXxyJ8NI&t=131s): Remediation funnel and the human-in-the-loop threshold
- [2:43](https://www.youtube.com/watch?v=yWZFXxyJ8NI&t=163s): Using --no-verify for WIP pushes and connecting to a GitHub Action
