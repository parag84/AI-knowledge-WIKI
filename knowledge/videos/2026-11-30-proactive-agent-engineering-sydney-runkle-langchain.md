---
title: Proactive Agent Engineering — Sydney Runkle, LangChain
channel: AI Engineer
url: https://www.youtube.com/watch?v=cjiIvQqN5eI
video_id: cjiIvQqN5eI
published: '2026-11-30'
duration: '29:31'
topics:
- agents
- agent-memory
- ux-for-ai
- coding-agents
- ai-security
relevance: 5
status: active
superseded_by: []
---

# Proactive Agent Engineering — Sydney Runkle, LangChain

[![Proactive Agent Engineering — Sydney Runkle, LangChain](../assets/thumbs/cjiIvQqN5eI.webp)](https://www.youtube.com/watch?v=cjiIvQqN5eI)

**AI Engineer** · 2026-11-30 · 29:31 · relevance 5/5 · [Watch on YouTube](https://www.youtube.com/watch?v=cjiIvQqN5eI)

## Summary

A LangChain talk by Sydney Runkle on proactive agents, which act on events and schedules rather than only responding to prompts, followed by audience Q&A. She argues that once agents pursue goals and hand work back to people, human attention becomes the scarce resource, and protecting it depends on memory (seed context, human feedback, outcomes, nightly 'dreaming' distillation) and on review-oriented UX. The main takeaway is to engineer for the 'Goldilocks' level of proactiveness: value useful silence, put agents where people already work, make interfaces async and built for review, and grant autonomy progressively as the agent earns trust.

## Key insights

- Proactive agents are triggered by environment events (for example an incoming email) or by schedules, and those schedules can be set by the user or by the agent itself in service of a long-term goal. This flips the relationship so that the agent hands work to the human, not the other way round.
  - _Relies on:_ Trigger types: real-world events, user-set schedules (e.g. 9am meeting digest), agent-set schedules _(as of 2026-11-30)_
- Design notifications around a 2x2 of notify vs. stay silent against relevant vs. not relevant. Treat 'useful silence' as a success state, and treat a user's non-response that has no consequence as a signal to keep suppressing similar pings.
- Memory can be built from three signals: a 'memory seed' from existing precedent such as past emails, human feedback (heavy edits, outright rejections, and drafts never sent all count as signal), and real-world outcomes such as whether a sent email got a reply.
- 'Dreaming' is a nightly job that reviews an agent's traces and feedback and distills them into a memory file. For example, her personal preference for all-lowercase slides was learned by LangChain's 'content studio' design agent without her asking. Her first dreaming job was too 'memory happy' and stored feedback that didn't generalise, so she recommends pairing frequent update jobs with separate cleanup and deduplication jobs.
  - _Relies on:_ LangChain internal agent: content studio (on-brand slide generation) _(as of 2026-11-30)_
- Agent UX should be review-focused: for example a bulk draft-review inbox rather than individual Slack pings. It should live where people already work (she does 90% of her coding through Slack), be async by default, interrupt only when something is urgent, and otherwise queue items for review.
  - _Relies on:_ Speaker does ~90% of her coding via Slack _(as of 2026-11-30)_
- 'Progressive disclosure of autonomy' means gradually weaning an agent off human approval as memory captures the user's preferences and the agent earns trust. It is paired with explicit domain constraints, because goal-driven loops tend to over-optimise the stated goal.
- At LangChain, procedural memory lives in skills, semantic memory in files, and episodic memory in search over past threads. Org memory always overrides personal memory and is gated through role-based just-in-time context assembly plus PR review by the GTM engineering team, while personal memory updates have no guardrails.
  - _Relies on:_ LangChain GTM agent used by hundreds of people; RBAC/ABAC-based just-in-time context assembly _(as of 2026-11-30)_

## Tools, models & APIs mentioned

- **LangChain** (framework)
- **Claude Cowork** (product)
- **ChatGPT** (product)
- **Slack** (product)
- **Google Slides** (product)
- **Muse** (product)

## How this applies to AX / design systems

Several ideas could become AX design-system patterns: a bulk review/approval inbox component, an urgency-tiered notification model (interrupt vs. queue vs. silent), and an 'autonomy level' control that loosens approval gates over time. These map naturally onto Lit components for approval cards, draft diff and edit views that capture feedback as a signal, and a memory-inspector panel that separates org memory from personal memory. The org-over-personal precedence model is also a useful analogy for how design-token governance could feed agents, for example brand tokens that override personal flair.

_Relevance 5/5: It speaks directly to agentic UX: notification thresholds, review interfaces, approval loops and progressive autonomy are core AX design decisions Parag makes._

## Best moments

- [5:55](https://www.youtube.com/watch?v=cjiIvQqN5eI&t=355s): The shift from giving agents work to agents giving you work, and why attention becomes scarce
- [10:38](https://www.youtube.com/watch?v=cjiIvQqN5eI&t=638s): Email example of the three memory signals: seed, feedback and outcomes
- [12:12](https://www.youtube.com/watch?v=cjiIvQqN5eI&t=732s): Dreaming pipelines and the lowercase-slides preference example
- [14:13](https://www.youtube.com/watch?v=cjiIvQqN5eI&t=853s): Notify vs. silence 2x2 and the idea of useful silence
- [15:21](https://www.youtube.com/watch?v=cjiIvQqN5eI&t=921s): Review-focused interfaces, working where users already are, and progressive disclosure of autonomy
