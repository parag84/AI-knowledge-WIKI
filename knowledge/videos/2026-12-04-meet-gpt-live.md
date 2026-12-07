---
title: Meet GPT-Live
channel: OpenAI
url: https://www.youtube.com/watch?v=87DwPZhcdTQ
video_id: 87DwPZhcdTQ
published: '2026-12-04'
duration: '3:11'
topics:
- ux-for-ai
- agents
- model-releases
- mcp-tools
- evals
- startups-product
- coding-agents
relevance: 4
status: active
superseded_by: []
---

# Meet GPT-Live

[![Meet GPT-Live](../assets/thumbs/87DwPZhcdTQ.webp)](https://www.youtube.com/watch?v=87DwPZhcdTQ)

**OpenAI** · 2026-12-04 · 3:11 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=87DwPZhcdTQ)

## Summary

An OpenAI course intro video presenting GPT-Live, a new generation of voice models available in ChatGPT and now via the API. It demonstrates full-duplex conversation (listening while speaking, ignoring backchannel acknowledgements but responding to real interruptions) and delegation, where GPT-Live hands complex work to another model or an existing agent backend while the conversation continues. The takeaway is that existing text-based agents and workflows can be given a natural voice front end, and the course covers connection, voice and prompt customization, delegation patterns and evaluation.

## Key insights

- GPT-Live is full duplex: it listens while speaking, keeps going on backchannel cues like "mm" or "yeah", and stops to answer when the user actually interrupts with a question.
  - _Relies on:_ GPT-Live; full duplex voice; available in ChatGPT and via the OpenAI API _(as of 2026-12-04)_
- GPT-Live can delegate complex work to another model or agent and bring the result back into the conversation, and the user can keep talking while that work runs.
  - _Relies on:_ GPT-Live delegation to another model or agent _(as of 2026-12-04)_
- The delegation backend can be an existing text-based application with its own tools and workflows, so teams can add a voice front end to an agent they already have instead of rebuilding it.
  - _Relies on:_ client delegation connects your own agent or workflow to GPT-Live _(as of 2026-12-04)_
- The course names four delegation mechanisms: a built-in Responses integration, Decisions, transcript triggers that fire as the conversation continues, and client delegation.
  - _Relies on:_ Responses integration; Decisions; transcript triggers; client delegation _(as of 2026-12-04)_
- Named production users are Yelp for reservations and food orders, Speak for live language lessons, Fin for customer support, and Cognition, which is adding voice to Devin.
  - _Relies on:_ Yelp; Speak; Fin; Cognition Devin _(as of 2026-12-04)_
- The course ends with evaluating the voice system to check whether the application works as intended, which positions evals as part of shipping voice agents.

## Tools, models & APIs mentioned

- **GPT-Live** (model)
- **ChatGPT** (product)
- **OpenAI Responses API** (api)
- **Devin** (product)
- **Yelp** (product)
- **Speak** (product)
- **Fin** (product)

## How this applies to AX / design systems

Full-duplex turn-taking and async delegation call for new AX components: a voice session surface that shows listening vs speaking state, a "working in background" status for delegated tasks, and a way to surface results that come back mid-conversation. In a Lit-based AI component library, these could be prototyped as a voice-status and delegated-task-card pair that reuses the existing tool-call and approval UI tokens. For developer portals, the four delegation modes (Responses integration, Decisions, transcript triggers, client delegation) suggest a doc page or decision guide that helps developers choose a pattern for adding voice to an existing agent.

_Relevance 4/5: Full-duplex turn-taking and async delegation to a backend agent are new AX patterns for how people supervise and converse with agents, worth experimenting with, though the video is a short overview with little depth._

## Best moments

- [0:30](https://www.youtube.com/watch?v=87DwPZhcdTQ&t=30s): Live demo of full duplex: backchannel acknowledgement vs a real interruption
- [1:03](https://www.youtube.com/watch?v=87DwPZhcdTQ&t=63s): The model looks up course notes while talking, an example of delegation in action
- [1:34](https://www.youtube.com/watch?v=87DwPZhcdTQ&t=94s): Delegation explained, including connecting an existing text agent backend
- [2:05](https://www.youtube.com/watch?v=87DwPZhcdTQ&t=125s): Course outline covering the delegation modes and evaluation
