---
title: Evaluating GPT-Live
channel: OpenAI
url: https://www.youtube.com/watch?v=Sxn7LP2ijrg
video_id: Sxn7LP2ijrg
published: '2026-12-04'
duration: '4:41'
topics:
- evals
- ux-for-ai
- agents
- mcp-tools
relevance: 3
status: active
superseded_by: []
---

# Evaluating GPT-Live

[![Evaluating GPT-Live](../assets/thumbs/Sxn7LP2ijrg.webp)](https://www.youtube.com/watch?v=Sxn7LP2ijrg)

**OpenAI** · 2026-12-04 · 4:41 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=Sxn7LP2ijrg)

## Summary

This is the final lesson of OpenAI's GPT-Live training course, covering how to evaluate a real-time voice application that listens and speaks simultaneously and delegates work to a backend model. It splits evaluation into conversation quality (latency, interruptions, silent gaps during delegation, pacing) and task completion (correct tool calls, saved records, LLM-as-judge), then lays out a Crawl/Walk/Run progression from clean synthetic single requests to realistic recordings to full multi-turn conversations driven by a second GPT-Live instance playing the user. The takeaway is to build a small scenario set, run each case several times, keep passing cases as a regression suite, and feed production failures back into the eval set.

## Key insights

- Evaluate a GPT-Live app on two separate axes: conversation quality (time to spoken response, interruptions, silent gaps while delegating) and task completion (did the request succeed). Metrics flag which exchanges to review, but pronunciation and natural pacing still need human listening.
  - _Relies on:_ GPT-Live listens and speaks at the same time and delegates work to a backend model _(as of 2026-12-04)_
- Task-completion checks can run in code, such as asserting the right tool was called with the right arguments or that a backend record was saved. A separate judge model can then score the transcript for clarity and helpfulness.
- Start with a small scenario set covering four behaviors: answering from existing context, delegating work, asking for a missing detail, and refusing a disallowed action. Each scenario should define the information available, what success looks like and what the assistant must avoid.
- In the Crawl stage, generate a clean request with a text-to-speech model and replay the identical audio after each change, so the input stays fixed. Prior conversation history can be supplied as text. In the Walk stage, keep the same tasks but use real recordings, or synthetic speech with background noise or telephone compression, to test accents and whether the assistant asks for clarification.
  - _Relies on:_ Crawl = single request with clean TTS audio; Walk = realistic recordings or degraded synthetic audio _(as of 2026-12-04)_
- In the Run stage, test full multi-turn conversations by connecting the audio of two GPT-Live instances, one being the assistant under test and one a simulated caller with its own goal. Interruptions and overlapping speech then occur naturally, which lets you test memory and how the assistant handles corrections.
  - _Relies on:_ Run = two connected GPT-Live instances, assistant plus simulated user _(as of 2026-12-04)_
- Run each scenario several times, because model behavior varies between runs. Keep passing cases as a regression suite to rerun after every change, and sample production conversations to find uncovered failures, then reproduce them and add them to the eval set.

## Tools, models & APIs mentioned

- **GPT-Live** (model)
- **OpenAI text-to-speech model** (model)

## How this applies to AX / design systems

The behaviors in the scenario list map directly onto agent UI states a component library should cover: delegation in progress, clarification request, refusal and correction. Parag could define these as named states for voice and chat agent components. The 'silent gap during delegation' metric argues for an explicit working/delegating indicator pattern in AX. For a developer portal, the Crawl/Walk/Run structure is a clean template for an evaluation guide page or an interactive tutorial layout.

_Relevance 3/5: Useful background on how voice agents that delegate to backends are evaluated, with some AX implications (silent gaps, clarification, refusals), but it is not about design systems, components or developer portals._

## Best moments

- [0:33](https://www.youtube.com/watch?v=Sxn7LP2ijrg&t=33s): Conversation-quality metrics: wait time, interruptions, silent gaps during delegation
- [1:04](https://www.youtube.com/watch?v=Sxn7LP2ijrg&t=64s): Code-based checks vs LLM-as-judge for task completion
- [1:35](https://www.youtube.com/watch?v=Sxn7LP2ijrg&t=95s): Scenario types: delegate, clarify, refuse, plus success and must-avoid criteria
- [3:11](https://www.youtube.com/watch?v=Sxn7LP2ijrg&t=191s): Two GPT-Live instances simulating a full-duplex user-assistant conversation
- [3:42](https://www.youtube.com/watch?v=Sxn7LP2ijrg&t=222s): Repeated runs, regression suites and adding production failures to the eval set
