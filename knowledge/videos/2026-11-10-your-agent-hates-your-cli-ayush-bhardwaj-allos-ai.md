---
title: Your Agent Hates Your CLI - Ayush Bhardwaj, Allos AI
channel: AI Engineer
url: https://www.youtube.com/watch?v=rS36lYuvXQ8
video_id: rS36lYuvXQ8
published: '2026-11-10'
duration: '12:20'
topics:
- mcp-tools
- coding-agents
- ux-for-ai
- evals
- ai-security
- agent-memory
- infra-cost
relevance: 4
status: active
superseded_by: []
---

# Your Agent Hates Your CLI - Ayush Bhardwaj, Allos AI

[![Your Agent Hates Your CLI - Ayush Bhardwaj, Allos AI](../assets/thumbs/rS36lYuvXQ8.webp)](https://www.youtube.com/watch?v=rS36lYuvXQ8)

**AI Engineer** · 2026-11-10 · 12:20 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=rS36lYuvXQ8)

## Summary

A short AI Engineer talk by Ayush Bhardwaj (Allos AI) analysing roughly 20,000 agent tool calls from his own coding-agent transcripts to see how agents work around CLI output. He shows that recurring pipes into head, tail, grep, sed and Python act as silent bug reports, and walks through fixing his chat-history CLI with selection flags, compact output, batch inspection, loud failure summaries and a rewritten skill file. The takeaway is that agent transcripts are product analytics: read the workarounds, ship slices and limits, teach them in skill/help text, and measure turns and correct answers rather than just tokens.

## Key insights

- About a quarter of agent CLI calls pipe output into filters, rising above half for read-heavy commands, and 83% of pipes fell into patterns repeated at least 10 times — a signal that the tool lacks selection flags.
  - _Relies on:_ ~20,000 tool calls analysed across 14 CLIs; 25% of calls piped into head/grep/tail/Python/sort/wc; git show and cargo test piped 62% each; 83% of pipes matched a pattern seen at least 10 times _(as of 2026-11-10)_
- Piping hides failures: without pipefail a pipeline returns the last command's exit code, and tail can cut the error entirely, so tools should fail loudly by ending output with a short failure summary and a path to the full log.
  - _Relies on:_ bash without pipefail returns exit code of last command; Claude Code GitHub issue where tail showed harmless lines and Claude reported success _(as of 2026-11-10)_
- Skill files, help text and error messages are the agent's interface and stale docs are bugs: after a flag became a no-op, 95 of 95 searches still passed it until the skill was rewritten, after which none did.
  - _Relies on:_ 95/95 searches used the no-op --deep flag while the skill still recommended it; 2 sessions with rewritten skill used no deep flag and tried new flags on first read _(as of 2026-11-10)_
- Adding context-window selection, a compact one-line-per-hit mode and multi-session inspect cut the pipe rate on his chat-history tool from 82% to about a quarter; one session was 1.2M characters in full versus ~3,000 around the match.
  - _Relies on:_ compact mode ~6x smaller than JSON; pipe rate fell from 82% to ~25%; full session 1.2 million characters vs ~3,000 for match context _(as of 2026-11-10)_
- Measure correct answers and turns, not only tokens: DuckDB's agent mode cut output read by 59% but that was only ~0.5% of total tokens so cost and runtime didn't improve, whereas a cloud-cost tool's compact CLI plus skill moved hard questions from 0/6 to 6/6 and cut cost 41%.
  - _Relies on:_ DuckDB agent mode: 59% less output read, ~0.5% of total tokens; cloud cost tool: 0/6 to 6/6 hard questions, 41% cost reduction; Claude Code sets an environment variable tools can detect _(as of 2026-11-10)_
- Recorded agent calls become replay tests: rerun them against old and new builds, treat what the agent did next as a rough answer key, flag retries with different arguments as failures, and hold out cases to score fixes.
- Large outputs should print less by default and say how to get more (e.g. 'showing 20 of 300, add offset'), and flags must be taught: agents used gh list --limit 81% of the time but cargo test quiet mode only ~1 in 10 runs.
  - _Relies on:_ gh list --limit used 81% of the time; cargo test quiet used ~1 in 10 runs; 55% of pipelines used only head/tail/sed downstream _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **chat-history** (product)
- **Claude Code** (product)
- **Codex** (product)
- **Cursor** (product)
- **Sanity MCP server** (product)
- **DuckDB** (product)
- **GitHub CLI** (product)
- **Cargo** (product)
- **Model Context Protocol** (protocol)

## How this applies to AX / design systems

For AI developer portals, treat SKILL.md, help text and error messages as first-class UX surfaces with a docs-staleness review, since agents follow outdated instructions literally. API and tool outputs documented in the portal should follow an 'agent mode' pattern: truncated-by-default responses with 'showing N of M, use offset' hints and failure summaries at the end. In AX design, the pipe-tax analysis is a usability-testing method—run a transcript audit of agents calling your MCP server or CLI and log retries as friction. For AI component libraries, tool-call UI could surface the agent's post-call filtering so humans can see when output was trimmed and an error may have been hidden.

_Relevance 4/5: Treats agents as users of tools and docs, directly informing how Parag could design agent-facing developer portal content, skill files and tool output conventions, though it is CLI-focused rather than UI-focused._

## Best moments

- [2:06](https://www.youtube.com/watch?v=rS36lYuvXQ8&t=126s): How pipes mask failing tests and hide errors from the model; 'fail loudly' advice
- [4:41](https://www.youtube.com/watch?v=rS36lYuvXQ8&t=281s): Three before/after examples turning pipe patterns into CLI features
- [6:47](https://www.youtube.com/watch?v=rS36lYuvXQ8&t=407s): No-op flag experiment showing skill files are the interface
- [7:29](https://www.youtube.com/watch?v=rS36lYuvXQ8&t=449s): Turning transcripts into replay evals with held-out cases
- [9:22](https://www.youtube.com/watch?v=rS36lYuvXQ8&t=562s): Agent mode in DuckDB and why token savings didn't reduce cost
