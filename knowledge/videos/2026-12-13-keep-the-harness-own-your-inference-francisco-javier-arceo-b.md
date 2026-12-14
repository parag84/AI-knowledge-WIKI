---
title: Keep the Harness, Own Your Inference — Francisco Javier Arceo, Baseten
channel: AI Engineer
url: https://www.youtube.com/watch?v=8qaJcrhTraA
video_id: 8qaJcrhTraA
published: '2026-12-13'
duration: '39:43'
topics:
- agents
- coding-agents
- infra-cost
- agent-memory
- rag
- mcp-tools
relevance: 3
status: active
superseded_by: []
---

# Keep the Harness, Own Your Inference — Francisco Javier Arceo, Baseten

[![Keep the Harness, Own Your Inference — Francisco Javier Arceo, Baseten](../assets/thumbs/8qaJcrhTraA.webp)](https://www.youtube.com/watch?v=8qaJcrhTraA)

**AI Engineer** · 2026-12-13 · 39:43 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=8qaJcrhTraA)

## Summary

A conference talk by Francisco Javier Arceo (Baseten FDE, vLLM Agentic API maintainer) on what happens between coding harnesses like Codex and Claude Code and the model server, and how to replicate that server side with open models. He shows that the server is increasingly agentic, handling stateful responses, conversations, compaction, file search, shell/skills/containers and server-side tools, and demos vLLM Agentic API doing web search, RAG with citations and a Codex bug fix against a DGX Spark. The takeaway is that you can keep your favorite harness while owning inference, with state persisted server-side for auditability and disaggregated serving on Kubernetes paving the way for agent swarms.

## Key insights

- The agent loop spans two runtimes: the client harness executes local tool calls like file reads, edits and shell commands, while the server runs its own loop for server-side tools such as web search, file search and shell before returning a payload.
  - _Relies on:_ Codex connects to OpenAI Responses API via WebSocket and POST requests; vLLM Agentic API supports Claude Code and Codex CLI/desktop _(as of 2026-12-13)_
- Stateful APIs send only the marginal turn plus a previous response ID instead of the full history, which improves network efficiency and gives hints for KV and prompt caching in long coding sessions.
  - _Relies on:_ OpenAI Responses API is stateful via previous response ID; Anthropic announced 'messages threads' adopting the same marginal-context pattern (per speaker, the week before the talk) _(as of 2026-12-13)_
- Server-side compaction creates a new compact ID with a summary of prior history, and it should preserve task constraints, unfinished work, retrieved source documents and executed calls while dropping superfluous logs. The full uncompacted history is still retained server-side for audit and traceability.
  - _Relies on:_ Compaction is a sub-API of the Responses API with auto-compaction; Speaker claims frontier compaction is RL-trained; Example compact ID 'cmp_01' _(as of 2026-12-13)_
- The Responses API file_search tool with vector stores provides RAG without client-side chunking or embedding, returning file citation annotations. vLLM Agentic API's default implementation is reported to be roughly on par with OpenAI on retrieval benchmarks.
  - _Relies on:_ Hybrid keyword plus vector search with re-ranker parameters; Benchmarks: NFCorpus, SciFact, ArguAna; Milvus used as vector store in demo; Annotations of type file_citation with file_id _(as of 2026-12-13)_
- vLLM Agentic API normalizes OpenAI Responses and Anthropic Messages contracts over open inference engines and persists state in SQLite locally or PostgreSQL for multi-tenant, sharded deployments.
  - _Relies on:_ Backends: vLLM, SGLang, Dynamo, llm-d; Ollama planned; State stores: SQLite, PostgreSQL; Multi-tenancy supported _(as of 2026-12-13)_
- In disaggregated serving, the agentic API layer of state hydration and tool calling is CPU-bound and should be separated from GPU prefill and decode pods, which llm-d's endpoint picker routes between, so GPU cycles are not wasted.
  - _Relies on:_ llm-d is Kubernetes-native, started by Google, IBM and Red Hat; Demo ran separate prefill and decode pods on a DGX Spark with 128 GB unified memory _(as of 2026-12-13)_
- Agent swarms that branch from a shared cached prefix checkpoint avoid cold-start compute. The speaker expects agents to increasingly spawn and configure their own sub-agents via containers and skills APIs.
  - _Relies on:_ OpenAI reportedly spent about $10M on a Navier-Stokes candidate solution using server-side agents (speaker's claim); Codex already spawns sub-agents _(as of 2026-12-13)_

## Tools, models & APIs mentioned

- **vLLM Agentic API** (framework)
- **vLLM** (framework)
- **OpenAI Responses API** (api)
- **Anthropic Messages API** (api)
- **Codex** (product)
- **Claude Code** (product)
- **SGLang** (framework)
- **NVIDIA Dynamo** (framework)
- **llm-d** (framework)
- **Milvus** (product)
- **PostgreSQL** (product)
- **SQLite** (product)
- **DGX Spark** (product)
- **You.com search** (api)
- **NVIDIA OpenShell** (product)
- **Qwen** (model)
- **GPT-5.6** 5.6 (model)

## How this applies to AX / design systems

The Responses API object shapes shown (message, function_call, function_call_output, compaction items, file_citation annotations) map directly onto AI component library parts, so the citation, tool-call and 'context compacted' indicators in Lit components could be designed against these item types. The two-runtime split suggests AX surfaces should distinguish client-executed actions that need approval from server-executed tools that are only traced. For a developer portal, a 'trace a request through the agent loop' doc page with side-by-side harness and server views, as in the demo, is a strong pattern to borrow.

_Relevance 3/5: Useful background on the server-side agent loop, state and tool-call primitives that AI component libraries and developer portals render, but it is infrastructure-focused with little direct UX guidance._

## Best moments

- [2:32](https://www.youtube.com/watch?v=8qaJcrhTraA&t=152s): Walkthrough of the client/server agent loop between Codex and the Responses API
- [10:26](https://www.youtube.com/watch?v=8qaJcrhTraA&t=626s): Conversations, compaction, files and vector stores as server-side sub-APIs
- [16:55](https://www.youtube.com/watch?v=8qaJcrhTraA&t=1015s): Concrete response, tool call and compaction JSON shapes
- [22:31](https://www.youtube.com/watch?v=8qaJcrhTraA&t=1351s): File search RAG demo with citation annotations and benchmark comparison
- [29:02](https://www.youtube.com/watch?v=8qaJcrhTraA&t=1742s): What must survive compaction, plus full history retention for auditability
