# MCP & tools

> Model Context Protocol, tool use, function calling, connectors, agent-to-tool interfaces.

_270 active · 0 stale · synthesis updated 2026-12-27_

## Current best understanding

**MCP is the de facto agent-to-tool standard, and its UI layer is now the main design surface (Dec 2026).** AAIF reports 86% adoption and more than 5B downloads, and OpenAI has converged on MCP, MCP Apps, Agent Skills, Agent Plugins and AGENTS.md. For AX and AI component work, the key surfaces are:

- **MCP Apps:** a resource URI links a tool to its HTML UI, and the front end calls `update model context` and `send message`.
- **ChatGPT/Codex plugin extensions:** entry points for sidebar, side panel, full page and composer; read-only @-mention search tools; settings rendered from read/update tools; onboarding skills in plugin.json.
- **WebMCP:** in origin trial (Dec 2026). It offers imperative JS and declarative HTML APIs, plus `readOnly`, untrusted-content and consequential hints. It is reported as 2.5–7.5x faster than DOM actuation, and ChatGPT plugins now expose front-end WebMCP tools.

Approval UX converges on a few patterns. Read-only tools are auto-approved. Destructive tools get an intent check and per-call consent (annotations are required for OpenAI submission, and unannotated MCP tools are treated as destructive). Interactive connectors (Claude: Adobe, Atlassian, Box) approve each action. Teams default to drafts rather than sends, and keep irreversible actions behind human UI (Sentry omits delete-project). Newly added connector tools should default to blocked.

**Protocol and identity.** The July 2026 MCP spec (2026-07-28) made the core stateless: discover replaces initialize, list responses carry a TTL, and tasks, skills, roots and sampling moved to extensions or were deprecated. Releases are twice-yearly, with the next due end of March 2027; it is expected to include i18n via SEP-2792. Extensions such as events (ChatGPT is the first client), skills over MCP (Claude Code beta), tasks and code mode are diverging across clients, so check MCPJam's capability matrix before relying on one.

Auth is OAuth 2.1 with Protected Resource Metadata (RFC 9728). CIMD is replacing Dynamic Client Registration. Enterprise-Managed Authorization (ID-JAG) is live in Claude.

The production security pattern is consistent across vendors: zero-credential sandboxes, egress-proxy credential injection with allow lists (Google Credentials API, Claude vault), and gateway-enforced policy with registries, per-agent identity and a kill switch. Two threats are confirmed: poisoned tool descriptions and supply-chain attacks (for example, the spoofed postmark-mcp package).

**Tool design and packaging.** Use a single skill (a SKILL.md folder with progressive disclosure) for one workflow. Use a plugin.json bundle when a domain needs multiple skills, MCP servers and rules. Agent Plugins is the cross-client format, with hooks targeted for v1.1. Google's Modern Web Guidance 1.0 ships web expertise as skills. Skill curation, not availability, is now the bottleneck.

Guidance on tool counts conflicts. Netlify and OpenAI say harness tool search makes 500 tools fine, while Looker says to keep it to about 50 and use a CLI beyond that.

Several agent-experience practices are well supported:

- Cap and paginate outputs, saying how to get more.
- Add selection flags where agents repeatedly pipe output.
- Treat help text, skills and errors as the interface.
- Give CLI parity to every UI action.
- Return "unknown" and IDs from write tools.
- Mint idempotency keys in the orchestrator.
- Grade tool trajectories and real end state, not the agent's self-report.

Code mode is rising (Codex, OpenCode, Cloudflare origin), but embedded runtimes isolate only the glue code, not the tools it calls.

## Latest active insights

- Google's Modern Web Guidance 1.0 packages web platform expertise, best practices and browser compatibility data as skills for coding agents. It is free and works with common coding agents. ([Inside the No AI Slop Manifesto (with author Philip Kiely)](../videos/2026-12-27-inside-the-no-ai-slop-manifesto-with-author-philip-kiely.md), 2026-12-27, relevance 3/5)
- Coding agents become more effective for a specific app when customized in four ways. Use MCP to connect external services (e.g., UI design tools), Agent Skills to teach new tricks, an AGENTS.md file for ground rules and project priorities, and agent swarms (natively supported in Antigravity). ([How mobile AI coding changed in 2026: 5 big shifts (iOS & Android)](../videos/2026-12-26-how-mobile-ai-coding-changed-in-2026-5-big-shifts-ios-androi.md), 2026-12-26, relevance 3/5)
- The desktop app became a command center with a built-in browser and PDF viewer next to the chat, scheduled background automations, and a plugin marketplace. The marketplace syncs with the CLI and includes Figma, Linear, Notion, Stripe and Vercel. ([Same model, 3x better: Inside Google Antigravity's first year](../videos/2026-12-24-same-model-3x-better-inside-google-antigravity-s-first-year.md), 2026-12-24, relevance 3/5)
- Antigravity runs one shared harness across 10 surfaces: a desktop app, editor extensions, a CLI, and a Python SDK. The CLI supports Agent Client Protocol, so it can plug into editors and supervisor software that aren't officially supported. ([Same model, 3x better: Inside Google Antigravity's first year](../videos/2026-12-24-same-model-3x-better-inside-google-antigravity-s-first-year.md), 2026-12-24, relevance 3/5)
- Skills came out of a failed first attempt at Cowork, which aimed to make Claude Code usable for non-coders. The team built skills first to bridge user inputs to good outcomes, then returned to Cowork about nine months later. ([Jared Kaplan and Dianne Penn: Building for the next model](../videos/2026-12-22-jared-kaplan-and-dianne-penn-building-for-the-next-model.md), 2026-12-22, relevance 4/5)
- Because the canvas app is a standalone sandboxed page, its action buttons copy a ready-to-paste prompt with the email's context embedded instead of calling the agent directly. A queue lets the user batch several actions into one paste back to the agent. ([Build a custom Smart Inbox with Gemini agent (no code)](../videos/2026-12-22-build-a-custom-smart-inbox-with-gemini-agent-no-code.md), 2026-12-22, relevance 4/5)
- Third-party connectors like GitHub act as the user (connected-app style), with scoping controlled per provider. The presenter deliberately saves output as Gmail drafts rather than sending, because the agent's tone is only about 95% of the way to his voice. ([Connect Gemini to your data: Search, connectors & no-code apps](../videos/2026-12-22-connect-gemini-to-your-data-search-connectors-no-code-apps.md), 2026-12-22, relevance 4/5)
- Drive search only looks at titles and introductions and makes Gemini open files one by one, which the speaker says works for roughly a hundred documents. The Agent Retrieval connector instead pre-indexes every page from a Cloud Storage bucket for keyword plus semantic search and returns cited answers in seconds, with admins scoping which user groups can access which library. ([Connect Gemini to your data: Search, connectors & no-code apps](../videos/2026-12-22-connect-gemini-to-your-data-search-connectors-no-code-apps.md), 2026-12-22, relevance 4/5)
- Firebase AI Logic lets mobile and web apps call Gemini directly without exposing API keys, and the Firebase Genkit SDK unifies cloud calls with on-device Gemini Nano (Android) and Apple Foundation Models (iOS) for hybrid AI features. ([AI coding in 2026 & what's next in 2027 (from Google engineers)](../videos/2026-12-21-ai-coding-in-2026-what-s-next-in-2027-from-google-engineers.md), 2026-12-21, relevance 3/5)
- Gemini for Workspace connects to Slack, Microsoft 365, Jira, Salesforce, ServiceNow and custom MCP connectors, so the agent-hub pattern isn't limited to Google tools. ([We spent an entire workday without leaving the Gemini agent](../videos/2026-12-21-we-spent-an-entire-workday-without-leaving-the-gemini-agent.md), 2026-12-21, relevance 3/5)
- Krieger has Claude generate n-of-one disposable software. For example, he built a one-email-at-a-time triage artifact on top of the Gmail MCP in about 5 minutes, and he asks Claude Code to create a dashboard suited to each goal-driven workflow. Data and relationships persist while the UI becomes malleable. ([Mike Krieger x David Rosenthal: What's next for startups](../videos/2026-12-21-mike-krieger-x-david-rosenthal-what-s-next-for-startups.md), 2026-12-21, relevance 4/5)
- Closing best practices: demand standard interfaces, give developers agent traces, federate identity across systems, own agent policies and enforce them via a gateway, and run evals for everything. ([Keynote: Shipping Autonomous Agents Safely with Open Standards,... - Rao Surapaneni, Google](../videos/2026-12-21-keynote-shipping-autonomous-agents-safely-with-open-standard.md), 2026-12-21, relevance 3/5)
- Routing all agent actions through a secure agent gateway enables a kill switch when an agent 'goes rogue'. That makes gateway-level enforcement the recommended place for policy. ([Keynote: Shipping Autonomous Agents Safely with Open Standards,... - Rao Surapaneni, Google](../videos/2026-12-21-keynote-shipping-autonomous-agents-safely-with-open-standard.md), 2026-12-21, relevance 3/5)
- Astra natively understands audio and video rather than transcribing or sampling frames; in Codex a preinstalled Video Understanding plugin handles it, while in the API you enable a video tool and the model decides which parts to watch. ([GPT-6.3 Astra for Developers](../videos/2026-12-19-gpt-6-3-astra-for-developers.md), 2026-12-19, relevance 4/5)
- Other updates: Claude on Apple Watch on every plan, redesigned iPhone app on iOS 26+, voice 'quick write' dictation in almost any desktop app plus live translation, and a QuickBooks integration in the US. ([Everything new in Claude this month](../videos/2026-12-19-everything-new-in-claude-this-month.md), 2026-12-19, relevance 4/5)
- Claude can generate a Home Screen widget from a natural-language description, pull data from a connected app (e.g. email) after explicit permission, iterate via redesign prompts, and keep updating while the app is closed. ([Everything new in Claude this month](../videos/2026-12-19-everything-new-in-claude-this-month.md), 2026-12-19, relevance 4/5)
- Per-tool metrics include call count, unique users, latency and error rate; compare calls with unique users because polling tools (e.g. checking if a video is ready) inflate call counts without reflecting feature popularity. ([What’s new for ChatGPT plugin developers](../videos/2026-12-18-what-s-new-for-chatgpt-plugin-developers.md), 2026-12-18, relevance 4/5)
- Hosted MCP servers are rescanned daily so new or changed tools go live after automated checks without resubmission, with a manual rescan trigger and a diff of live vs. changed; metadata or skill changes still need a new zip. ([What’s new for ChatGPT plugin developers](../videos/2026-12-18-what-s-new-for-chatgpt-plugin-developers.md), 2026-12-18, relevance 4/5)
- Plugins are submitted as a single zip containing metadata, skills and MCP server config; the portal auto-validates it, flags issues like a missing skill description (which ChatGPT uses to decide when to invoke the skill), and lets you copy issues into Codex to fix them. ([What’s new for ChatGPT plugin developers](../videos/2026-12-18-what-s-new-for-chatgpt-plugin-developers.md), 2026-12-18, relevance 4/5)
- Plugin extensions can now request native device permissions such as camera, location and microphone, enabling voice-driven interaction inside an embedded plugin UI. ([What’s new for ChatGPT plugin developers](../videos/2026-12-18-what-s-new-for-chatgpt-plugin-developers.md), 2026-12-18, relevance 4/5)
- WebMCP lets a plugin expose tools directly from its front end, so ChatGPT can manipulate the embedded UI (e.g. rotate a 3D model), alongside the server-side MCP tools used to fetch data. ([What’s new for ChatGPT plugin developers](../videos/2026-12-18-what-s-new-for-chatgpt-plugin-developers.md), 2026-12-18, relevance 4/5)
- You can force an agent to act only inside an isolated environment by disabling its built-in local shell/developer extension and exposing only a sandbox MCP server as its toolset. Every file write and command then happens in the container, not on the host. ([The Context ft. OpenSandbox](../videos/2026-12-18-the-context-ft-opensandbox.md), 2026-12-18, relevance 3/5)
- Developers can integrate SynthID image detection through the Gemini Platform API, which is in early preview. Detection is also supported inside Gemini. ([How we ACTUALLY detect if something is AI (SynthID explained)](../videos/2026-12-17-how-we-actually-detect-if-something-is-ai-synthid-explained.md), 2026-12-17, relevance 2/5)
- iMessage access via Linq's sandbox put several attendees on a waitlist, likely because of physical Mac hardware limits. Terminal simulation and Telegram's bot API are lower-friction alternatives, while WhatsApp needs a Meta developer key and Twilio needs KYC and 2FA. ([Build a Personal Agent with Exa Search — Jakub Hojsan, Exa](../videos/2026-12-17-build-a-personal-agent-with-exa-search-jakub-hojsan-exa.md), 2026-12-17, relevance 3/5)
- Exa splits its offering by job: Search for query-to-URLs-and-passages, Contents for fetching static pages from cache or crawl, Agent for deep-research-style orchestrated searches with structured cited output, and Monitors for topic or field change feeds on a cadence. Dynamic JavaScript-rendered pages are better handled by a browser tool such as Kernel. ([Build a Personal Agent with Exa Search — Jakub Hojsan, Exa](../videos/2026-12-17-build-a-personal-agent-with-exa-search-jakub-hojsan-exa.md), 2026-12-17, relevance 3/5)

## Open questions

- Will tool search make large MCP catalogs (500+ tools) safe everywhere, or does the ~50-tool ceiling plus CLI hold for weaker harnesses and on-device models?
- Which MCP extensions (events, skills over MCP, tasks, file upload, code mode) reach cross-client adoption by the March 2027 spec release, and does the Agent Plugins v1.1 hooks design land?
- When will WebMCP move from origin trial to GA, and will non-Chrome browsers and agents adopt its consequential and untrusted-content hints?
- How should approval UI scale: per-call consent vs auto mode with classifiers, given evidence that 'click allow' prompts fail?
- Does code mode's audit and token advantage survive the security caveat that tool calls from sandboxed runtimes still execute on the host?

## Changelog

- 2026-12-14: **superseded** `b0v2zCLOdcM-7`: MCP downloads now >5B (Dec 2026), replacing the 4.17B figure from November
