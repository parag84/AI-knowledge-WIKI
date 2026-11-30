---
title: Your Sub-Agents Are a Distributed System. Treat Them Like One. - Girish Konda,
  Microsoft
channel: AI Engineer
url: https://www.youtube.com/watch?v=DxP5aW4VknQ
video_id: DxP5aW4VknQ
published: '2026-11-10'
duration: '23:01'
topics:
- agents
- mcp-tools
- ux-for-ai
- ai-security
- agent-memory
- infra-cost
- evals
relevance: 4
status: active
superseded_by: []
---

# Your Sub-Agents Are a Distributed System. Treat Them Like One. - Girish Konda, Microsoft

[![Your Sub-Agents Are a Distributed System. Treat Them Like One. - Girish Konda, Microsoft](../assets/thumbs/DxP5aW4VknQ.webp)](https://www.youtube.com/watch?v=DxP5aW4VknQ)

**AI Engineer** · 2026-11-10 · 23:01 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=DxP5aW4VknQ)

## Summary

A talk by Girish Konda (Microsoft principal engineer) arguing that orchestrator/sub-agent architectures are classic distributed systems and inherit their failures: partial failure reported as success, dirty reads of guesses from shared context, unbounded fanout, and retries that duplicate side effects. He maps each failure to established distributed-systems concepts (FLP, failure detectors, isolation levels, quorums, RPC semantics, fencing tokens, CAP/PACELC) with examples from his open-source MCP Pacemaker bridge and the MCP and A2A specs. His proposed SAFE handoff model (Source facts, At-most-once effects, Fanout budgets, Explicit outcomes) is enforced in orchestrator code, and he is explicit about its costs and where it doesn't fit.

## Key insights

- Make sub-agent failure a value rather than text. Every handoff should return a structured status covering what was done, what was not done, the evidence and any side effects, and it should end in a named state such as partial, stale or unknown. Otherwise the orchestrator will read fluent text as success.
  - _Relies on:_ A2A task end states: completed, failed, canceled, rejected, or input-required; MCP tool result has isError flag _(as of 2026-11-10)_
- Treat a timeout as a suspicion, not a failure. Record it as 'unknown' and keep the real cause. In MCP Pacemaker, a server that downloads itself on first run hit the call timeout and looked broken, so initialize got its own timeout. A crash during a call was being masked by the timeout, so the timeout is now recorded only when the process is still alive.
  - _Relies on:_ MCP Pacemaker 30-second call timeout; FLP impossibility result 1985; Chandra & Toueg unreliable failure detectors 1996 _(as of 2026-11-10)_
- Asking three sub-agents that read the same shared context is not a quorum. Their agreement is one unsupported guess counted three times. Every fact passed between workers should be a record with source, version, scope and three timestamps (data current, read, used), and freshness should be checked at the moment of use.
  - _Relies on:_ Example freshness limit of 5 minutes; Weighted voting 1979: read quorum + write quorum > total; 1995 critique of ANSI SQL isolation levels defines dirty read _(as of 2026-11-10)_
- Give every side effect an identity and bind each approval to that exact action for a single use, like a fencing token. Check it at the gate in code, not in the prompt. After the call, read the effect back by its identity, because 'submitted is not confirmed'.
  - _Relies on:_ MCP idempotentHint is only a hint and defaults to false; Kleppmann fencing token pattern _(as of 2026-11-10)_
- Give the orchestrator a fanout budget for each downstream: a concurrency gate, a bounded wait, and a refusal it can see and count as a failure. Reserve capacity before the asynchronous start, because reserving after it is a check-then-act race that overbooks the cap.
  - _Relies on:_ MCP Pacemaker gates package-manager cold starts at 2 concurrent by default; Gate wait bounded at 15 seconds, then proceeds ungated; Session cap: new session waits up to 10 seconds then refused; Concurrent npx starts sharing one cache hit npm lock errors _(as of 2026-11-10)_
- Treat agent output as untrusted input. The orchestrator should check schema, evidence, freshness and recomputed numbers, and refuse with a reason instead of passing the text along with a warning. In his example, 10 errors in 1,000 requests versus 6 in 600 is the same rate, so the claim that the error rate fell is refused.
- SAFE is not worth the overhead when sub-agents only draft text that a person reviews before anything happens. It also assumes a single orchestrator. It does not make facts true, give exactly-once delivery, or roll back work; undo requires designed compensation steps.
  - _Relies on:_ Sagas paper 1987; CAP and PACELC tradeoffs _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **MCP Pacemaker** (product)
- **Model Context Protocol** (protocol)
- **A2A** (protocol)
- **npx / npm** (other)

## How this applies to AX / design systems

For an AI component library, the SAFE outcome states map directly to a tool-call status component. It should show distinct visual states for completed, partial, stale, unknown and 'potentially executed – go check', instead of a binary success/error badge. Approval UI should bind to one exact action identity and be single-use, then show a separate 'confirmed by read-back' state after 'submitted'. Citation and evidence chips could carry provenance (source, version, read time) and a freshness indicator that flags inferences, which have no source, differently from observations. A developer portal doc page on handoff contracts could document these states as design tokens and status enums shared across Lit components.

_Relevance 4/5: The explicit outcome states (completed, failed, stale, unknown, potentially executed), single-use action-bound approvals and source/freshness records are exactly the states and controls an AX tool-call, approval and supervision UI has to represent._

## Best moments

- [3:34](https://www.youtube.com/watch?v=DxP5aW4VknQ&t=214s): Half-finished sub-agent illustration: three paths with very different amounts of work all reported as benign with the same confidence
- [6:06](https://www.youtube.com/watch?v=DxP5aW4VknQ&t=366s): Making failure a value: structured status, plus how A2A and MCP already provide status slots
- [10:17](https://www.youtube.com/watch?v=DxP5aW4VknQ&t=617s): SAFE handoff model defined letter by letter
- [11:33](https://www.youtube.com/watch?v=DxP5aW4VknQ&t=693s): Provenance record and freshness-check example with timestamps
- [19:06](https://www.youtube.com/watch?v=DxP5aW4VknQ&t=1146s): Treating agent output as untrusted input; error-rate recomputation refusal example
