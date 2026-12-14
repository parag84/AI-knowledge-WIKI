---
title: What could AI help us discover?
channel: Anthropic
url: https://www.youtube.com/watch?v=eog15BLdmh4
video_id: eog15BLdmh4
published: '2026-12-11'
duration: '36:05'
topics:
- agents
- ux-for-ai
- evals
- model-releases
- mcp-tools
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# What could AI help us discover?

[![What could AI help us discover?](../assets/thumbs/eog15BLdmh4.webp)](https://www.youtube.com/watch?v=eog15BLdmh4)

**Anthropic** · 2026-12-11 · 36:05 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=eog15BLdmh4)

## Summary

An Anthropic podcast episode (Inside Anthropic, hosted by Alex Albert) about using Claude-powered multi-agent systems to accelerate scientific discovery, framed by the penicillin story and Dario Amodei's 'compressed 21st century' idea. It walks through a biology discovery prototype where a coordinator, a planning 'professor' agent and hundreds to thousands of 'grad student' sub-agents mined reverse transcriptase families and surfaced a novel CRISPR-like gene family in about 21 hours, then discusses whether the model's 'Eureka' reasoning reflects curiosity, drawing on the interpretability team. The takeaway is that hierarchical agent teams with human escalation points, inspectable reasoning logs and replayable runs can turn tedious genome mining into supervised discovery, with newer models succeeding far more reliably.

## Key insights

- The discovery system uses a hierarchical multi-agent structure. A coordinator agent manages the project, a 'professor' agent plans the work and breaks it into chunks, and hundreds to thousands of 'grad student' sub-agents carry out the subtasks.
  - _Relies on:_ Roles: coordinator, 'professor' planner, 'grad student' sub-agents; Sub-agent count can reach hundreds or thousands depending on task complexity; The human scientist gives a high-level mission, e.g. 'look through this family of proteins… find cool stuff and report back' _(as of 2026-12-11)_
- Sub-agents are given tools to write and execute code, search and download from the internet, and query databases and literature. They also leave shared notes for each other, for example warning other agents not to use a buggy tool.
  - _Relies on:_ Tools: code execution, web search/download, database and literature access; Agents left 'breadcrumbs' flagging an erroneous tool written by the scientist _(as of 2026-12-11)_
- Human oversight works through escalation and ranking. The lead agents flag decisions they can't resolve ('should we stop?'), the system produces many reports and ranks them by its own quality assessment, and humans review the top results.
  - _Relies on:_ Leadership agents escalate ambiguous direction choices to the human; Reports are self-ranked by the agents before human review _(as of 2026-12-11)_
- The reasoning traces ran to millions of words, far too much for a person to read. To audit how the discovery happened, the scientist used a second Claude to search all the transcripts for where the agents discussed the new gene family.
  - _Relies on:_ Agent reasoning traces totalled 'millions of words'; A separate Claude instance was used to summarise and search the inter-agent and internal dialogue _(as of 2026-12-11)_
- To check that the result was real, the team saved the run, reset the agents' memory and replayed the discovery thousands of times. Older models made the discovery about 5% of the time, while the newer models 'Fable and Mythos' made it about 95% of the time.
  - _Relies on:_ Novel CRISPR-like + reverse transcriptase gene family found ~21 hours into the original run; Replayed 'like thousands' of times; Older models ~5% success; Fable and Mythos ~95% _(as of 2026-12-11)_
- The interpretability team argues that the model's Eureka-style outputs are not surface-level mimicry. In their view they depend on internal representations of what counts as surprising relative to the state of the field, though whether the model 'feels' surprise is still an open question.
  - _Relies on:_ Example: the intermediate representation for Texas appears when the model is asked for the capital of the state containing Dallas _(as of 2026-12-11)_

## Tools, models & APIs mentioned

- **Claude** (model)
- **Fable** (model)
- **Mythos** (model)

## How this applies to AX / design systems

This is a strong reference pattern for an AX supervision console. It suggests a mission brief input, a role hierarchy view (coordinator, planner, sub-agents), an escalation and approval queue for 'should we continue?' decisions, and a ranked report inbox. The 'ask a second agent about the trace' technique points to a trace-query component, a natural-language search over agent reasoning logs with citations back to specific steps, which fits an AI component library alongside tool-call and approval UI. Replayable runs with success-rate stats also suggest a 'rerun and compare' pattern that builds trust in agent findings.

_Relevance 3/5: It isn't a design talk, but it gives a concrete case study of supervising and trusting a large hierarchical agent team (escalation, inspectable reasoning, ranked reports), which is useful AX background._

## Best moments

- [12:07](https://www.youtube.com/watch?v=eog15BLdmh4&t=727s): Explains the coordinator, professor and grad-student agent hierarchy.
- [22:27](https://www.youtube.com/watch?v=eog15BLdmh4&t=1347s): Memory wipe and replaying the discovery thousands of times to validate it.
- [24:10](https://www.youtube.com/watch?v=eog15BLdmh4&t=1450s): The agents leave notes warning each other about a buggy tool, and the team describes how agents escalate decisions to the human.
- [29:46](https://www.youtube.com/watch?v=eog15BLdmh4&t=1786s): A second Claude is used to mine millions of words of agent reasoning to explain the discovery.
- [33:59](https://www.youtube.com/watch?v=eog15BLdmh4&t=2039s): Success-rate comparison: about 5% on older models versus about 95% on Fable and Mythos.
