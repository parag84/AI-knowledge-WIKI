# MCP & tools

> Model Context Protocol, tool use, function calling, connectors, agent-to-tool interfaces.

_167 active · 0 stale · synthesis updated 2026-12-07_

## Current best understanding

**Agent UI is now built on MCP (as of Dec 2026).** MCP Apps began as the OpenAI Apps SDK. A tool links to an HTML/React UI through resource-URI metadata. ChatGPT and Codex add extensions on top:
- entry points for the side panel and conversation panel;
- `update model context`, so the user's selection becomes context;
- composer @-mentions backed by a read-only search tool;
- settings exposed through read and update tools;
- onboarding skills and MCP events (webhook triggers).

Claude interactive connectors (Adobe, Atlassian, Box) open the partner app beside the chat, and the user approves each Claude action. ChatGPT Sites run plugins with the builder's identity at build time and the visitor's identity at visit time. The UI must therefore show whose account each action uses. Visitor actions also need a separate permission grant.

The approval pattern that keeps recurring is:
- read-only tools are auto-approved;
- destructive tools need explicit consent;
- prefer drafts and holds over sends;
- agents propose and a separate executor acts;
- new connector tools default to blocked.

OpenAI rejects plugin submissions that lack tool annotations. Anthropic (Dec 6), however, argues that per-call "allow" clicks fail, and recommends auto mode backed by classifiers.

**Protocol and tooling.** The July 2026 spec made MCP stateless:
- server discover replaces the initialize handshake, with no session IDs;
- list responses carry a cache TTL;
- roots and sampling are deprecated;
- tasks and skills moved to extensions.

Auth is OAuth 2.1, with enterprise IdPs and enterprise-managed authorization (EMA). Releases now come every six months, and the next one (end of Q1 2027) is expected to include i18n via SEP-2792.

Clients agree on the core spec but diverge on extensions: events, skills over MCP, tasks, code mode and tool search. MCPJam's capability matrix shows which clients support what. Agent Plugins (Aug 2026; Codex, VS Code, Cursor, Kiro) defines a portable plugin package, and portable hooks are targeted for v1.1. Skills load through progressive disclosure, and curating them is now the hard part.

**Tool design, security and evals.** Keep tool sets small or reveal them on demand. Guidance suggests about 50 tools per server, while OpenAI says ChatGPT has no limit. Watch for schema truncation, cap tool results, and expose fine-grained typed tools rather than generic "run command" tools.

MCP costs more than a CLI but wins on OAuth and admin control. Use plain function tools when you own both ends of the call.

On security:
- enforce scope in server code, not in the prompt;
- pin versions and sign releases, given supply-chain and tool-poisoning risks;
- vault credentials and inject them at egress;
- treat "unknown" as a third result state and use idempotent action IDs.

For evals, grade the tool trajectory and the real end state rather than the agent's self-report. Start with 20–50 cases taken from real failures and re-run them for each model and connector.

## Latest active insights

- Credentials can be vaulted so they stay out of both the agent loop and the sandbox and are injected only at the egress point. MCP tunnels can keep MCP traffic off the public internet, alongside self-hosted sandboxes. ([Machine Trust — CJ Avilla, Anthropic](../videos/2026-12-06-machine-trust-cj-avilla-anthropic.md), 2026-12-06, relevance 4/5)
- Asking users to click "allow" on tool calls doesn't work. The speaker recommends auto mode or an automated approval system, backed by online classifiers and offline checks. ([Machine Trust — CJ Avilla, Anthropic](../videos/2026-12-06-machine-trust-cj-avilla-anthropic.md), 2026-12-06, relevance 4/5)
- Connecting an analytics agent directly to many source systems via MCP servers (the 'MCP web') fails in practice because source data is messy, query languages like SOQL, JQL or Slack search are weak, and you cannot join across systems; MCP tools remain useful for taking actions or fetching freshly updated individual records. ([The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran](../videos/2026-12-05-the-new-job-of-the-data-team-is-providing-context-to-ai-geor.md), 2026-12-05, relevance 3/5)
- Agent swarms in Antigravity began as a user-built plugin through the extensibility system before being folded into the core product, so extensibility doubles as product discovery. ([Judgement Is the Last Job — Ishaan Dey, Google DeepMind](../videos/2026-12-05-judgement-is-the-last-job-ishaan-dey-google-deepmind.md), 2026-12-05, relevance 4/5)
- The GPT Realtime family unified audio processing, audio generation and tool-calling decisions in one model, cutting latency and preserving audio nuance, but still operates in discrete turns. ([Evolution of voice agents](../videos/2026-12-04-evolution-of-voice-agents.md), 2026-12-04, relevance 4/5)
- The agent receives the catalog plus a 'skill' teaching it the A2UI language; its output is a series of composition steps, and a client-side A2UI renderer decodes them so one definition renders differently on phone, web or watch. ([Generative UI with A2UI](../videos/2026-12-04-generative-ui-with-a2ui.md), 2026-12-04, relevance 5/5)
- Patel says clients are converging on core spec capabilities but diverging on extensions such as MCP events, skills over MCP, tasks, code mode and progressive tool search. Behavior now depends more on client and harness than on model, so 'try it yourself' beats generic best-practice lists. ([The Context ft. MCPJam](../videos/2026-12-04-the-context-ft-mcpjam.md), 2026-12-04, relevance 4/5)
- MCPJam's OAuth debugger presents the MCP OAuth flow as an explicit step-by-step state machine across protocol versions and client registration methods. Each failed step (for example, the protected resource metadata request) comes with a fix prompt you can paste into a coding agent. ([The Context ft. MCPJam](../videos/2026-12-04-the-context-ft-mcpjam.md), 2026-12-04, relevance 4/5)
- MCPJam publishes an open-source 'Can I use'-style capability matrix for MCP clients. It shows per-capability adoption percentages (elicitation, MCP Apps, MCP events, tasks, skills over MCP, pagination following), so you can check whether to build a feature before relying on it. ([The Context ft. MCPJam](../videos/2026-12-04-the-context-ft-mcpjam.md), 2026-12-04, relevance 4/5)
- Client environment means three layers: model, agent harness and host application. Products that share a harness can still differ at the host layer, for example ChatGPT, ChatGPT desktop and Codex sharing the OpenAI runtime but exposing different capabilities. ([The Context ft. MCPJam](../videos/2026-12-04-the-context-ft-mcpjam.md), 2026-12-04, relevance 4/5)
- Patel frames MCP quality as a 'user value chain' with stages you test one by one: connection/auth, tool discovery, tool selection, argument passing, response usability, and error recovery by the agent. ([The Context ft. MCPJam](../videos/2026-12-04-the-context-ft-mcpjam.md), 2026-12-04, relevance 4/5)
- Identical server-side logs (same tool calls, latency, sessions) can come from conversations where one user got what they wanted and another didn't. Server telemetry alone can't measure MCP success, so you need end-to-end evals that start from a user prompt. ([The Context ft. MCPJam](../videos/2026-12-04-the-context-ft-mcpjam.md), 2026-12-04, relevance 4/5)
- Sites can trigger actions in the visitor's tools, such as a button that creates Gmail drafts from a template the visitor built. Creating drafts rather than sending keeps the final send step with the user. ([Connect tools to your Site | Getting Started with ChatGPT Sites · Ep. 3](../videos/2026-12-04-connect-tools-to-your-site-getting-started-with-chatgpt-site.md), 2026-12-04, relevance 4/5)
- If no suitable plugin exists for a tool, the video suggests using computer use so that Codex or ChatGPT can still gather the data when building or updating a Site. ([Connect tools to your Site | Getting Started with ChatGPT Sites · Ep. 3](../videos/2026-12-04-connect-tools-to-your-site-getting-started-with-chatgpt-site.md), 2026-12-04, relevance 4/5)
- Visitor-side actions need a separate permission grant beyond signing in to ChatGPT: the visitor explicitly allows the Site to use their ChatGPT Slack connection. In the Slack demo, the visitor reviews the drafted message before it is posted, which is a human-in-the-loop approval pattern. ([Connect tools to your Site | Getting Started with ChatGPT Sites · Ep. 3](../videos/2026-12-04-connect-tools-to-your-site-getting-started-with-chatgpt-site.md), 2026-12-04, relevance 4/5)
- ChatGPT Sites use plugins in two modes: at build time with the builder's own connected accounts, and at visit time with the visitor's own connected accounts. Designers should make clear in the UI whose identity each action uses. ([Connect tools to your Site | Getting Started with ChatGPT Sites · Ep. 3](../videos/2026-12-04-connect-tools-to-your-site-getting-started-with-chatgpt-site.md), 2026-12-04, relevance 4/5)
- Task-completion checks can run in code, such as asserting the right tool was called with the right arguments or that a backend record was saved. A separate judge model can then score the transcript for clarity and helpfulness. ([Evaluating GPT-Live](../videos/2026-12-04-evaluating-gpt-live.md), 2026-12-04, relevance 3/5)
- Automations, triggered by cron or webhooks (e.g. PR review requesting changes), can be created by the human or proposed by the orchestrator when it spots repeated workflows, subject to approval. Dex caps the workstream at two open PRs at a time to avoid overloading CI review bots. ([Stop Prompting, Start Delegating — Ross Cefalu & Dex Horthy, Factory](../videos/2026-12-04-stop-prompting-start-delegating-ross-cefalu-dex-horthy-facto.md), 2026-12-04, relevance 4/5)
- The Responses delegation settings (backend model, instructions and tools) can be changed throughout a session. ([Built-in delegation with Responses](../videos/2026-12-04-built-in-delegation-with-responses.md), 2026-12-04, relevance 4/5)
- Responses runs hosted tools such as web search itself. For custom tools such as an order lookup, the app receives events, checks whether the action is allowed, runs it, sends the result back and tells the backend to continue; the backend's response then returns to GPT-Live automatically. ([Built-in delegation with Responses](../videos/2026-12-04-built-in-delegation-with-responses.md), 2026-12-04, relevance 4/5)
- Built-in delegation connects GPT-Live to Responses or Decisions and passes conversation context automatically, so you don't need to collect the transcript yourself. Client delegation has your app prepare the context and run the backend work, which suits an existing agent or workflow, or cases where you want to review or change results before they reach GPT-Live. ([Built-in delegation with Responses](../videos/2026-12-04-built-in-delegation-with-responses.md), 2026-12-04, relevance 4/5)
- A second server-side WebSocket connection, called a sideband, attaches to the same GPT-Live session. It lets the server receive transcripts and delegation requests and send information back, while the browser keeps handling the mic and playback. ([Build your first voice application with GPT-Live](../videos/2026-12-04-build-your-first-voice-application-with-gpt-live.md), 2026-12-04, relevance 3/5)
- Besides two simultaneous audio tracks, the WebRTC connection has a data channel carrying transcript segments, session updates and delegation-related events. The app can also send commands on it, such as ending the conversation. ([Build your first voice application with GPT-Live](../videos/2026-12-04-build-your-first-voice-application-with-gpt-live.md), 2026-12-04, relevance 3/5)
- Delegation is governed by per-app connection plus approval rules. Users review what the Dot can access before connecting an account, can change connections anytime, and can require confirmation before specific actions such as sending a drafted email. ([Getting started with dots](../videos/2026-12-04-getting-started-with-dots.md), 2026-12-04, relevance 4/5)
- The course names four delegation mechanisms: a built-in Responses integration, Decisions, transcript triggers that fire as the conversation continues, and client delegation. ([Meet GPT-Live](../videos/2026-12-04-meet-gpt-live.md), 2026-12-04, relevance 4/5)

## Open questions

- Per-action human approval versus auto mode with classifiers: which should an agentic UX default to, and for which actions?
- Tool count ceiling: does OpenAI's 'no limit' stance hold, or do the ~50-tool guidance and progressive disclosure win across clients?
- Will clients converge on MCP extensions (events, skills over MCP, tasks, code mode), or will per-host divergence persist?
- Will Agent Plugins v1.1 portable hooks actually be adopted by Claude Code and Cursor?
- Will SEP-2792 i18n ship in the Q1 2027 MCP release, and how will MCP App UIs localize?

## Changelog

_No changes yet._
