# MCP & tools

> Model Context Protocol, tool use, function calling, connectors, agent-to-tool interfaces.

_240 active · 0 stale · synthesis updated 2026-12-21_

## Current best understanding

**MCP is the settled agent-to-tool layer (Dec 2026). The design work has moved to the UI and permission surfaces around it.** MCP has passed 5B downloads, and 86% of AAIF respondents use it. OpenAI backs it along with MCP Apps, skills and plugins. The July 2026 spec (2026-07-28) made the core stateless and moved tasks and skills into extensions. The next spec release is due end of March 2027, with i18n (SEP-2792). For Parag the richest surface is **MCP Apps / ChatGPT plugin extensions**:
- A tool links to an HTML UI resource, and entry points add sidebar, side-panel or full-page homes.
- `update model context` turns UI selection into conversational context.
- @-mention search comes from a read-only tool.
- Settings render as native controls through read and update tools.
- As of Dec 18 2026, extensions can request camera, location and microphone permissions, and expose **WebMCP** front-end tools so the agent can manipulate the embedded UI.

WebMCP (origin trial, Dec 2026) is the client-side counterpart to server-side MCP:
- It has an imperative JS API and a declarative HTML-attribute API.
- It has `readOnly`, untrusted-content and consequential hints. The consequential hint means returning to the user before actions like checkout.
- Cited benchmarks put it 2.5–7.5x faster than DOM actuation.
- A polyfill and a React/Vue hook make it adoptable today.

This is directly relevant to Lit and design-system components that could declare their own agent-callable actions.

**Packaging and trust.**
- Skills use three-stage progressive disclosure. Use a single skill for narrow jobs, and a plugin (plugin.json bundling skills, MCP servers and rules) only for whole domains. This was reconfirmed Dec 15 2026 with the Google Cloud Developer plugin.
- OpenAI's plugin portal validates zip submissions and requires tool annotations: read-only tools are auto-approved, destructive ones need explicit consent. It also rescans hosted MCP servers daily, so new tools go live without resubmission.
- Connectors can silently gain capabilities, as when the Gmail connector added a send tool. Treat them as pinned dependencies and default new tools to approval.
- 'Allow' click-fatigue pushes toward auto modes backed by classifiers. Antigravity, for example, offers review, auto and turbo tiers at global, project and conversation levels.
- Real safety comes from:
  - credentials injected at the egress point, never in the sandbox;
  - sandbox-only toolsets;
  - per-user identity (eve's framework-rendered connect card, ChatGPT Sites' builder-vs-visitor identity);
  - enterprise-managed auth (ID-JAG/EMA), CIMD and Protected Resource Metadata.

**Tool design and evals.**
- Context cost is shrinking as harnesses defer or filter tools. Netlify found 500 tools fine, and OpenAI sets no ChatGPT limit. Others still advise ≤50 tools, or a CLI for huge APIs.
- Code mode cuts tokens sharply, for example ~1M to ~60k on a 150-ticket Linear task.
- Write tools should return verifiable IDs and support an 'unknown' result state.
- Evaluate end to end from a user prompt and grade the tool path, not the agent's final text. Server telemetry misleads, and polling tools inflate call counts.

## Latest active insights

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
- Antigravity offers permission tiers (request review, auto, turbo) at global, project and conversation levels, plan mode, browser sub-agent, an image-generator sub-agent to visualize clickable UI before coding, /learn to turn a conversation into a reusable skill, and mobile remote control of desktop agents. ([DevFest 12 hour live stream](../videos/2026-12-16-devfest-12-hour-live-stream.md), 2026-12-16, relevance 3/5)
- Advanced and higher-tier features include: functional validation against Jira, Linear or Slack context; a 'knowledge' feature that learns conventions and false positives from feedback weighted by reviewer seniority; cross-repo and cross-PR breakage analysis with a repository dependency graph; and agentic security via a partnership with OpenAI ('Daybreak'), for issues such as prompt injection. ([Hands-on Gitar: An AI Code Verification Agent for Your CI — Taylor Luttrell-Williams, Sonar](../videos/2026-12-16-hands-on-gitar-an-ai-code-verification-agent-for-your-ci-tay.md), 2026-12-16, relevance 3/5)
- A Kiro Crew app goes beyond an agent plugin (skills + MCP servers). It also bundles cron jobs, memory, calls to the harness API, and a UI bundle that renders a custom interface. ([Build Your First Kiro Crew App — Arundeep Nagaraj & Dan Kiuna, AWS](../videos/2026-12-16-build-your-first-kiro-crew-app-arundeep-nagaraj-dan-kiuna-aw.md), 2026-12-16, relevance 4/5)
- All of the accumulated rules (opening, logging, fast sync, full refresh) were packaged into a reusable Gemini Skill called "command center". The skill can be saved, viewed, shared with teammates, includes auto-written tests, and is listed under sidebar > Customize, with schedules shown under Scheduled. ([How to make a self-updating work tracker in Gemini (no code)](../videos/2026-12-15-how-to-make-a-self-updating-work-tracker-in-gemini-no-code.md), 2026-12-15, relevance 4/5)
- Most Agents CLI commands are framework-agnostic, and the framework-specific remainder is handled by an Extension System driven by one config file, so teams don't have to fork the CLI. ([Why AI agent prototypes fail in production (and how Agents CLI fixes it)](../videos/2026-12-15-why-ai-agent-prototypes-fail-in-production-and-how-agents-cl.md), 2026-12-15, relevance 3/5)
- Codex can be extended with domain plugins: the open-source Physical Engineering plugin lets it drive CAD modeling and KiCad PCB layout, not just code. ([Designing a Drone from Scratch with Codex](../videos/2026-12-15-designing-a-drone-from-scratch-with-codex.md), 2026-12-15, relevance 2/5)
- The Google Cloud Developer plugin grounds answers in live docs via the Developer Knowledge MCP server, adds IAM and billing guardrails, and gives on-demand access to 150+ Google Cloud skills; the installed version shown lists five skills, one rule and one MCP server. ([Prompts vs skills: Why long prompts fail AI coding agents](../videos/2026-12-15-prompts-vs-skills-why-long-prompts-fail-ai-coding-agents.md), 2026-12-15, relevance 4/5)
- Use a single standalone skill for narrow workflows like PR formatting or a database migration; wrapping one skill in a plugin is overkill. Plugins pay off when a domain needs multiple skills, live MCP servers and routing rules bundled via a plugin.json manifest. ([Prompts vs skills: Why long prompts fail AI coding agents](../videos/2026-12-15-prompts-vs-skills-why-long-prompts-fail-ai-coding-agents.md), 2026-12-15, relevance 4/5)
- A skill is just a portable folder containing a SKILL.md with short metadata describing when to use it, Markdown instructions on how to do the job, and optional folders for helper scripts or reference docs. ([Prompts vs skills: Why long prompts fail AI coding agents](../videos/2026-12-15-prompts-vs-skills-why-long-prompts-fail-ai-coding-agents.md), 2026-12-15, relevance 4/5)
- Suggestions are generated from data the user uploaded or connected. A pay stub reveals existing 401(k) contributions, which prompts a suggestion to contribute more, and receipts pulled automatically from email reveal deductible charity donations. ([Getting started with Tax Checkup in ChatGPT](../videos/2026-12-15-getting-started-with-tax-checkup-in-chatgpt.md), 2026-12-15, relevance 3/5)
- Grounding the agent in an existing example improves format fidelity. You give it the team's existing Page by pasting the link or @mentioning it in the composer, and point it at the data sources (Notion, email, Slack). ([Let ChatGPT take on the work you do often](../videos/2026-12-15-let-chatgpt-take-on-the-work-you-do-often.md), 2026-12-15, relevance 4/5)
- A published Site can be given a natural-language scheduled task, such as updating results daily at 9:00 a.m. from connected data. This turns a one-off artifact into a recurring agent job. ([From notes to polished work with ChatGPT](../videos/2026-12-15-from-notes-to-polished-work-with-chatgpt.md), 2026-12-15, relevance 3/5)
- In Gemini for Business, skills are invoked with a slash command, files are attached with @, and a plugin bundles multiple skills plus custom agents. Industry plugins exist for legal, finance, healthcare and government services. Skills can also be auto-selected when a prompt matches their domain. ([Teach Gemini how you work: Skills, memory & workflow demos](../videos/2026-12-15-teach-gemini-how-you-work-skills-memory-workflow-demos.md), 2026-12-15, relevance 4/5)

## Open questions

- Will WebMCP move from origin trial to GA, and will clients beyond ChatGPT and Chrome expose site-registered tools consistently?
- Daily auto-rescans that let new tools go live without resubmission seem to conflict with the advice to pin connectors. Will hosts default newly appeared tools to blocked or approval-required?
- How many tools is too many: harness-side filtering and OpenAI's 'no limit', or the ~50-tool ceiling and progressive disclosure?
- Will extensions (events, skills over MCP, tasks, plugin UI entry points, file upload) converge across clients, or stay host-specific, as MCPJam's capability matrix suggests?
- Will hooks be standardised via Agent Plugins v1.1's portable tool profile, given Claude Code's 33 events versus Cursor's ~18?

## Changelog

- 2026-12-14: **superseded** `b0v2zCLOdcM-7`: MCP downloads now >5B (Dec 2026), replacing the 4.17B figure from November
