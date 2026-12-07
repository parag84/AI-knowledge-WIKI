---
title: Built-in delegation with Responses
channel: OpenAI
url: https://www.youtube.com/watch?v=KaJxrRVUeDE
video_id: KaJxrRVUeDE
published: '2026-12-04'
duration: '3:10'
topics:
- agents
- mcp-tools
- ux-for-ai
- model-releases
- ai-security
relevance: 4
status: active
superseded_by: []
---

# Built-in delegation with Responses

[![Built-in delegation with Responses](../assets/thumbs/KaJxrRVUeDE.webp)](https://www.youtube.com/watch?v=KaJxrRVUeDE)

**OpenAI** · 2026-12-04 · 3:10 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=KaJxrRVUeDE)

## Summary

A short OpenAI training lesson on how GPT-Live, a voice model, delegates complex requests to a backend model while it keeps talking with the user. It compares built-in delegation (to Responses or Decisions, with conversation context supplied automatically) against client delegation (your app prepares context and runs the backend work), then walks through configuring Responses delegation and handling custom tool calls. The main takeaway is that the voice model only needs to know when to delegate, while detailed task instructions, tools and permission checks live in the backend model and your application.

## Key insights

- GPT-Live can hand a request to a backend model and keep listening and speaking while that model works. For example, it can delegate an order-status lookup and then explain the result when it comes back.
  - _Relies on:_ GPT-Live; delegation to backend model while conversation continues _(as of 2026-12-04)_
- Built-in delegation connects GPT-Live to Responses or Decisions and passes conversation context automatically, so you don't need to collect the transcript yourself. Client delegation has your app prepare the context and run the backend work, which suits an existing agent or workflow, or cases where you want to review or change results before they reach GPT-Live.
  - _Relies on:_ built-in integrations: Responses, Decisions; client delegation: app prepares context and returns result _(as of 2026-12-04)_
- With either approach, the application still manages permissions, runs custom tools and keeps the record of what actually happened. One example is confirming a refund succeeded before telling the user it is completed.
- Keep the voice model's prompt limited to when to delegate. The detailed instructions for completing the work belong in the backend model's prompt, and the backend model is chosen independently of the voice model.
  - _Relies on:_ backend model chosen independently of voice model _(as of 2026-12-04)_
- Responses runs hosted tools such as web search itself. For custom tools such as an order lookup, the app receives events, checks whether the action is allowed, runs it, sends the result back and tells the backend to continue; the backend's response then returns to GPT-Live automatically.
  - _Relies on:_ Responses hosted tools: web search; custom tool loop: check permission, execute, return result, continue _(as of 2026-12-04)_
- The Responses delegation settings (backend model, instructions and tools) can be changed throughout a session.
  - _Relies on:_ Responses settings mutable mid-session _(as of 2026-12-04)_

## Tools, models & APIs mentioned

- **GPT-Live** (model)
- **Responses** (api)
- **Decisions** (api)
- **web search (hosted tool)** (other)

## How this applies to AX / design systems

This front-agent/back-agent split is a clear AX pattern: the UI needs a 'working in background' state while the conversation continues, plus a separate 'verified result' state shown only after the app confirms the action (such as the refund example). In an AI component library, that suggests a delegation-status component and a tool-call card with permission-check and confirmation steps driven by backend events. On a developer portal, a doc page comparing built-in and client delegation, with an event-flow diagram for the custom tool loop, would help developers choose between them.

_Relevance 4/5: The lesson defines a concrete delegation-and-supervision pattern for agents (a front conversational agent hands work to a backend agent, with app-side permission checks and result verification), and that maps directly onto AX design for status, approval and trust UI._

## Best moments

- [0:32](https://www.youtube.com/watch?v=KaJxrRVUeDE&t=32s): Built-in vs client delegation comparison
- [1:15](https://www.youtube.com/watch?v=KaJxrRVUeDE&t=75s): App responsibilities: permissions, custom tools, verifying outcomes before reporting
- [1:33](https://www.youtube.com/watch?v=KaJxrRVUeDE&t=93s): Configuring Responses delegation: model, instructions, tools
- [2:13](https://www.youtube.com/watch?v=KaJxrRVUeDE&t=133s): Event flow and custom tool-call loop
