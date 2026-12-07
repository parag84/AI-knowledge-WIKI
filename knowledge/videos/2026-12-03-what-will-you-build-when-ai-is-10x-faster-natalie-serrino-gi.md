---
title: What Will You Build When AI Is 10x Faster? — Natalie Serrino, Gimlet Labs
channel: AI Engineer
url: https://www.youtube.com/watch?v=5cLSqc4i3WY
video_id: 5cLSqc4i3WY
published: '2026-12-03'
duration: '17:31'
topics:
- infra-cost
- ux-for-ai
- agents
- ai-security
- coding-agents
- mcp-tools
- evals
relevance: 3
status: active
superseded_by: []
---

# What Will You Build When AI Is 10x Faster? — Natalie Serrino, Gimlet Labs

[![What Will You Build When AI Is 10x Faster? — Natalie Serrino, Gimlet Labs](../assets/thumbs/5cLSqc4i3WY.webp)](https://www.youtube.com/watch?v=5cLSqc4i3WY)

**AI Engineer** · 2026-12-03 · 17:31 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=5cLSqc4i3WY)

## Summary

A keynote by Natalie Serrino, co-founder of Gimlet Labs, arguing that AI inference latency, not just capability, determines what builders can create. She draws on web-era latency research, explains the speed-vs-throughput Pareto tradeoff, demos heterogeneous inference across accelerator types, shows tool calls becoming the bottleneck once inference speeds up, and contrasts an async security agent with an inline one that blocks an exploit in the request path. The takeaway is to design now for ultrafast inference: online, in-path agents and new interaction patterns like 'tab complete for everything' rather than only async delegation.

## Key insights

- Human latency thresholds still apply to agents. About 100 ms feels instant, 1 second preserves the train of thought, and around 10 seconds users context-switch. The median coding agent turn is far past that, so most agent turns break flow.
  - _Relies on:_ ~100 ms feels instant; 1 s keeps train of thought; 10 s triggers switching to another task; median coding agent turn = 63 seconds (data from June) _(as of 2026-12-03)_
- Web-era companies such as Amazon, Yahoo, Google and Bing found that even 100 ms of added delay measurably cut clicks, return visits and revenue. Users also didn't fully come back after the delay was removed, so latency is a retention issue and not only a comfort issue.
  - _Relies on:_ 100 ms added delay had demonstrable bottom-line impact _(as of 2026-12-03)_
- Faster tokens and more tokens are fundamentally at odds under a fixed energy budget. Splitting a model across heterogeneous accelerators, for example GPU plus SRAM-centric chips, pushes the Pareto frontier toward more and faster tokens despite the network overhead.
  - _Relies on:_ Gimlet splits models across GPU and SRAM-centric accelerators; current speeds in the low hundreds of tokens/sec _(as of 2026-12-03)_
- In a real two-minute Figma-editing agent turn, 80% of the time was inference and 18% was tool calls. With 10x faster inference, tool calls would grow to 67% of the turn, so tool-call efficiency becomes the next bottleneck.
  - _Relies on:_ 80% inference / 18% tool calls in the sample turn; 67% tool calls after a simulated 10x inference speedup; demo used Figma with a coding agent _(as of 2026-12-03)_
- A security agent fast enough to sit in the request path can block an exploit inline instead of detecting it after the fact. In the demo it blocked a node-tar file-overwrite upload that an async monitor caught too late.
  - _Relies on:_ real node tar arbitrary file overwrite vulnerability; async defender detected the attack but the site was already compromised _(as of 2026-12-03)_
- Agent turn timelines that color-code inference, tool calls and user input are an effective way to show where time goes within a single agent turn.
  - _Relies on:_ red = inference, green = tool calls, blue = user input _(as of 2026-12-03)_

## Tools, models & APIs mentioned

- **Gimlet Labs inference cloud** (product)
- **Figma** (product)
- **SquirrelMail** (product)
- **node-tar** (sdk)
- **Token Mint Factory** (other)

## How this applies to AX / design systems

The 100 ms / 1 s / 10 s thresholds against a 63-second median agent turn give a concrete basis for AX patterns. Examples include progress and plan previews, interruptible turns, and notify-on-complete for turns likely to exceed 10 seconds. The color-coded turn timeline (inference, tool calls, user input) could become a reusable component in an AI component library or developer portal, showing developers where latency goes. The move from async to in-path agents and 'tab complete for everything' suggests prototyping inline, low-latency suggestion and approval UI alongside long-running delegation UI.

_Relevance 3/5: Mostly about inference infrastructure, but the latency-thresholds framing, the turn timeline visualization and the online-agent interaction ideas give useful background for agentic UX design._

## Best moments

- [1:45](https://www.youtube.com/watch?v=5cLSqc4i3WY&t=105s): Agent turn timeline visualization splitting inference, tool calls and user input
- [4:50](https://www.youtube.com/watch?v=5cLSqc4i3WY&t=290s): Latency psychology thresholds compared with the 63 s median coding agent turn
- [10:35](https://www.youtube.com/watch?v=5cLSqc4i3WY&t=635s): Tool calls become the bottleneck: the 80/18 split shifting to 67% tool calls
- [13:13](https://www.youtube.com/watch?v=5cLSqc4i3WY&t=793s): Security demo contrasting an async defender with an inline defender
- [16:19](https://www.youtube.com/watch?v=5cLSqc4i3WY&t=979s): Vision of new interaction patterns such as tab complete for everything
