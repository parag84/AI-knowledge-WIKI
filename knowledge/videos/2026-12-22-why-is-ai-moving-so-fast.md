---
title: Why is AI moving so fast?
channel: Claude
url: https://www.youtube.com/watch?v=a3H2yuIFMCg
video_id: a3H2yuIFMCg
published: '2026-12-22'
duration: '4:03'
topics:
- agents
- evals
- ux-for-ai
- model-releases
relevance: 2
status: active
superseded_by: []
---

# Why is AI moving so fast?

[![Why is AI moving so fast?](../assets/thumbs/a3H2yuIFMCg.webp)](https://www.youtube.com/watch?v=a3H2yuIFMCg)

**Claude** · 2026-12-22 · 4:03 · relevance 2/5 · [Watch on YouTube](https://www.youtube.com/watch?v=a3H2yuIFMCg)

## Summary

A short explainer from Anthropic's Hilary on why AI progress feels sudden. She argues that useful tasks are chains of many steps that only succeed if every step holds, so small per-step reliability gains unlock whole tasks abruptly, and that task-length capability has been growing exponentially rather than linearly. The takeaway is to re-test things AI previously failed at and to keep an experimental, adaptable mindset.

## Key insights

- Task success compounds per step: at 95% per-step reliability a 100-step task almost never completes, while 99.9% per-step reliability completes about 9 in 10 times, so small reliability gains produce sudden capability jumps.
  - _Relies on:_ 100-step task; 95% per-step success almost never finishes; 99.9% per-step success finishes ~9 out of 10 times _(as of 2026-12-22)_
- Outside researchers measure capability as the longest software task length (in skilled-human time) that the AI completes about 50% of the time, and this framing is a useful way to scope how much autonomy to delegate.
  - _Relies on:_ Metric: task length at which AI succeeds about as often as it fails _(as of 2026-12-22)_
- Claude's 50%-success task horizon grew from about 4 minutes in early 2024 to about 1 hour a year later and nearly 5 hours by late 2025, with each step larger than the last.
  - _Relies on:_ Early 2024: ~4 minutes; ~Early 2025: ~1 hour; Late 2025: nearly 5 hours _(as of 2026-12-22)_
- From the user's perspective, model improvements can look like zero progress until the whole chain holds, so long multi-step workflows such as a battery-materials search loop flip from failing to working between model releases.
- The speaker recommends re-trying tasks AI previously failed at rather than assuming it still can't, and keeping an experimental mindset because capabilities keep changing.

## Tools, models & APIs mentioned

- **Claude** (model)

## How this applies to AX / design systems

The chain-reliability framing argues for AX patterns that surface per-step progress and failure points, such as step lists, checkpoints and approval gates in long agent runs, so users can see where a chain broke instead of only seeing overall failure. It also suggests designing delegation UI that scopes task length to current model horizons. Beyond that, the video is mostly conceptual background that could be used for team education.

_Relevance 2/5: This is general conceptual background on AI capability growth with only indirect implications for designing agentic UX._

## Best moments

- [0:31](https://www.youtube.com/watch?v=a3H2yuIFMCg&t=31s): The 95% vs 99.9% per-step reliability math showing why task completion jumps suddenly.
- [1:03](https://www.youtube.com/watch?v=a3H2yuIFMCg&t=63s): The battery-search example showing how chains break until a new model makes the whole chain hold.
- [2:03](https://www.youtube.com/watch?v=a3H2yuIFMCg&t=123s): Task-horizon data for Claude: 4 minutes, then 1 hour, then nearly 5 hours.
- [3:07](https://www.youtube.com/watch?v=a3H2yuIFMCg&t=187s): Practical advice: re-test past failures and keep an experimental mindset.
