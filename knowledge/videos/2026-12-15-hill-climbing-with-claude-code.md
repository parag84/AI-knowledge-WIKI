---
title: Hill climbing with Claude Code
channel: Claude
url: https://www.youtube.com/watch?v=rjI-Xieb9v8
video_id: rjI-Xieb9v8
published: '2026-12-15'
duration: '5:58'
topics:
- evals
- coding-agents
- infra-cost
- ux-for-ai
relevance: 4
status: active
superseded_by: []
---

# Hill climbing with Claude Code

[![Hill climbing with Claude Code](../assets/thumbs/rjI-Xieb9v8.webp)](https://www.youtube.com/watch?v=rjI-Xieb9v8)

**Claude** · 2026-12-15 · 5:58 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=rjI-Xieb9v8)

## Summary

A short Claude tutorial showing how to use evals and a hill-climbing loop in Claude Code to improve an AI support assistant, using a Claude Code skill for building evals. It opens with a score rising from 62% to 91% while replies actually got worse (delivery date buried in paragraph three), then walks through five fixes: replace vague checks, use real production inputs, measure noise, split train/test to catch overfitting, and set floors for trade-offs. The takeaway is that an eval is only a proxy for production, so you have to tighten the proxy before trusting a rising score.

## Key insights

- Vague grading criteria like 'thorough and helpful' make an LLM grader reward longer replies. Replace them with specific behavioural checks such as 'leads with what the customer needs', and find the vague ones by reading replies and looking for grades you disagree with.
  - _Relies on:_ Hill climbing took the example score from 62% to 74%, 83% and 91% while the reply quality regressed _(as of 2026-12-15)_
- Eval inputs written from an FAQ mostly cover the happy path. Swap them for real, anonymized questions from past support chats so edge cases like changing the address on an already-shipped order get tested.
- Measure eval noise by running the unchanged eval several times and taking the gap between the lowest and highest score. Only keep a change if it improves the score by more than that gap.
  - _Relies on:_ The example eval scored around 70% with a noise gap of about 4 points _(as of 2026-12-15)_
- To catch overfitting, randomly split inputs into a train set and a test set. Let Claude read only the train set, but score every change on both and keep it only if both rise by more than the noise. Adding example replies to the prompt raised only the train score, so that change was reverted.
  - _Relies on:_ Over three rounds the test score went from 70 to 85 _(as of 2026-12-15)_
- When hill climbing on cost, optimise one goal and set a floor for everything else, equal to the current score minus the noise. In the demo, lowering the effort level and switching to a cheaper model both stayed above the floor and were kept, while a second effort reduction fell below it and was undone.
  - _Relies on:_ Test score 85 minus 4-point noise gave a floor of 81; Cost levers used: the model's effort level and a cheaper model _(as of 2026-12-15)_
- Each hill-climbing round in Claude Code works the same way: read the replies that failed a check, edit the assistant's prompt, rerun the eval, and keep the change only if the score improves. A Claude Code skill automates this loop for apps on the Claude API and can be adapted to other projects.
  - _Relies on:_ Claude Code skill for eval design and hill climbing; Linked article: claude.dev/blog/automating-eval-design-and-hillclimbing _(as of 2026-12-15)_

## Tools, models & APIs mentioned

- **Claude Code** (product)
- **Claude API** (api)
- **Claude Code eval/hill-climbing skill** (other)

## How this applies to AX / design systems

UX criteria can become concrete grader checks, for example 'answer in the first sentence', 'cites a source' or 'asks for approval before an irreversible action'. That turns AX guidelines into regression tests for agent prompts behind chat components. A good first experiment is a design-system doc page with eval rubrics for streaming-reply and tool-call UI patterns, plus floors so cost tuning can't quietly degrade response structure. The same train/test and noise discipline could also guide A/B tests of AI answers in the developer portal.

_Relevance 4/5: Evals that grade agent replies on UX qualities like 'leads with what the customer needs' map directly onto how Parag could specify and measure AX quality in chat and agent components._

## Best moments

- [0:00](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=0s): The score climbs to 91% while the reply gets worse, a compelling framing of the proxy problem
- [1:02](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=62s): Clear explanation of the hill-climbing loop and why it only measures the proxy
- [2:05](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=125s): A vague 'thorough and helpful' check is replaced with 'leads with what the customer needs'
- [3:36](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=216s): Train/test split to catch overfitting, with results
- [4:05](https://www.youtube.com/watch?v=rjI-Xieb9v8&t=245s): A floor-based approach to cost trade-offs (effort level, cheaper model)
