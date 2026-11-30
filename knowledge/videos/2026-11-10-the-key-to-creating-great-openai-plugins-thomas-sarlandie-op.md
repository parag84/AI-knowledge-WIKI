---
title: The Key to Creating GREAT OpenAI Plugins- Thomas Sarlandie, OpenAI
channel: Agentic AI Foundation
url: https://www.youtube.com/watch?v=LDMzI0jGDb0
video_id: LDMzI0jGDb0
published: '2026-11-10'
duration: '11:07'
topics:
- mcp-tools
- ux-for-ai
- agents
- infra-cost
- agent-memory
- ai-security
- model-releases
relevance: 4
status: active
superseded_by: []
---

# The Key to Creating GREAT OpenAI Plugins- Thomas Sarlandie, OpenAI

[![The Key to Creating GREAT OpenAI Plugins- Thomas Sarlandie, OpenAI](../assets/thumbs/LDMzI0jGDb0.webp)](https://www.youtube.com/watch?v=LDMzI0jGDb0)

**Agentic AI Foundation** · 2026-11-10 · 11:07 · relevance 4/5 · [Watch on YouTube](https://www.youtube.com/watch?v=LDMzI0jGDb0)

## Summary

A short keynote from Thomas Sarlandie of OpenAI's plugins team at AGNTCon + MCPCon North America 2026 on what developers get wrong when building MCP servers shipped as ChatGPT plugins. He uses data from OpenAI's public plugin directory to cover tool count, schema size and truncation, the list-and-run anti-pattern, mandatory tool annotations, and server instructions, then previews MCP extensions like MCP apps, events and file upload. The main takeaway is to expose all real tools with lean, hand-reviewed schemas, annotate every tool as read-only or destructive to drive auto-approval versus explicit user approval, and use short server instructions with the key information first.

## Key insights

- OpenAI says there is no limit on the number of MCP tools exposed to ChatGPT. Developers already expose hundreds, and OpenAI is planning for users with dozens of connected servers, each carrying hundreds of tools.
  - _Relies on:_ ChatGPT plugins / MCP servers; no tool count limit; developers expose hundreds of tools _(as of 2026-11-10)_
- Oversized tool schemas get truncated in a fixed order: argument descriptions first, then tool descriptions, then parts of argument trees. When that happens the model may see only 'object' or 'any', so review generated schemas by hand and don't paste whole skills into descriptions.
  - _Relies on:_ some schemas reach megabyte size; truncation order: argument description, tool description, argument trees _(as of 2026-11-10)_
- Exposing only two generic tools (list/help and run command) is an anti-pattern. It adds a discovery call per server, which adds latency, and it hides the real tools from enterprise admins who need per-tool access control.
- Tool annotations are optional in the MCP spec but required for OpenAI plugin submission, and submissions missing annotations on any tool are rejected. Read-only tools get auto-approved for speed, while destructive tools trigger an intent check and explicit user authorization before each call.
  - _Relies on:_ annotations: read-only, destructive; plugin rejected without annotations on all tools _(as of 2026-11-10)_
- Only 56% of plugins in the public directory use server-level instructions, which can explain how to chain tools for complex business logic. OpenAI's docs recommend at most 500 characters, though up to about 1,000 is likely fine; longer text is truncated rather than dropped, so put the most important information first.
  - _Relies on:_ 56% of plugins use server instructions; docs recommend ≤500 characters; ~1,000 characters likely fine; truncated, not removed _(as of 2026-11-10)_
- OpenAI has contributed MCP apps (originally the OpenAI Apps SDK) and announced at Dev Day ChatGPT extensions and support for MCP events. Standardized file upload is the next extension in progress.
  - _Relies on:_ MCP apps originated as OpenAI Apps SDK; ChatGPT extension announced at Dev Day; events supported in ChatGPT; file upload being standardized _(as of 2026-11-10)_

## Tools, models & APIs mentioned

- **ChatGPT** (product)
- **Model Context Protocol** (protocol)
- **MCP apps** (protocol)
- **OpenAI Apps SDK** (sdk)
- **ChatGPT extension** (product)
- **ChatGPT plugin directory** (product)

## How this applies to AX / design systems

The read-only versus destructive split maps directly onto a tool-call approval component: show read-only calls as passive, auto-approved status chips, and use a confirm card that restates user intent for destructive calls. Developer portal docs for MCP servers should include an annotation checklist, guidance on the roughly 500–1,000 character server instruction budget, and a schema-size lint. Admin console design should list individual tools for per-tool permission toggles, which is another reason to steer partners away from list-and-run designs.

_Relevance 4/5: How annotations drive auto-approval versus explicit approval, plus how tools are exposed to admins, directly informs tool-call and approval UI patterns and the MCP and plugin developer documentation Parag designs._

## Best moments

- [2:06](https://www.youtube.com/watch?v=LDMzI0jGDb0&t=126s): No limit on tool count; plans for hundreds of tools per server
- [3:41](https://www.youtube.com/watch?v=LDMzI0jGDb0&t=221s): Exactly how ChatGPT truncates oversized schemas
- [4:42](https://www.youtube.com/watch?v=LDMzI0jGDb0&t=282s): Why the list-and-run pattern hurts latency and admin control
- [6:14](https://www.youtube.com/watch?v=LDMzI0jGDb0&t=374s): Annotations drive auto-approval vs explicit user approval
- [7:52](https://www.youtube.com/watch?v=LDMzI0jGDb0&t=472s): Server instructions: 56% adoption and character limits
