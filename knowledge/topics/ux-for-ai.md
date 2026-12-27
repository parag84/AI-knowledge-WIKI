# UX for AI

> Interaction design for AI and agentic products, trust, transparency, generative UI, AX.

_542 active · 0 stale · synthesis updated 2026-12-27_

## Current best understanding

**Supervision is the core AX problem (Dec 2026).** Agents now produce far more than humans can absorb. Agent-using teams ship about 5x more PRs, and larger ones (Linear data, Dec 2026). Review is therefore moving from line-by-line checks to stakes-matched review of plans, evals, traces and outcomes (No Slop Manifesto). The working design pattern has several parts:
- Risk-tiered autonomy ladders (Meta L1–L3, Factory L1–L4 judged by regret-free merge rate).
- A few high-signal gates scoped to irreversible verbs (send, pay, sign, delete, merge), enforced in code or workflow nodes rather than in prompts.
- Decision queues and digests instead of per-item pings.
- Evidence attached to every handoff: video proof, session logs and structured what-was/wasn't-done status.

Case studies agree that per-call 'allow' prompts fail (users click yes) and that loops should cap at about 3 retries before escalating. Bulk actions should offer confidence buckets plus confirm-and-undo, as Gemini does for inbox cleanup (Dec 2026).

**Interfaces are converging on artifacts, not chat.** The pattern now spans:
- ChatGPT Pages, Sites and Spaces.
- Claude Sheets, Whiteboards, Meetings, Install-as-app artifacts, widgets and Duet.
- Gemini agent canvas, embedded Docs and Sites export.

Users steer by spatial annotation (click-to-note, Annotate mode, drag-select scope), inline comments addressed to the agent, and scheduled tasks written in natural language. Generative UI works best from a governed component catalog, for example A2UI with five or six components plus a text fallback. Data stays persistent while views become disposable, n-of-one UIs. WebMCP and MCP Apps, with readOnly, untrusted and consequential hints and plugin entry points, let sites and design-system browsers expose tools and selection context to the user's agent. That makes them directly relevant to Lit component libraries and dev portals. GPT-6.3 Astra (Dec 2026) is claimed to have markedly better layout and typography taste and to respond to mood-level prompts. Asking for 3–5 divergent prototypes first remains the recommended workflow.

**Proactive, persistent agents are shipping.** Examples include Claude Duet, ChatGPT Dots, Gemini agent 'minis' with their own identity and email, and Codex Persistent mode with /goal. Antigravity's /teamwork captures intent first through a scoping interview before running autonomously. Trust levers are:
- Inspectable, editable memory with citations and edit history.
- Rate-limited, urgent-only alerts, with useful silence treated as success.
- Standing goals rather than one-off tasks.
- Draft-first outbound actions.
- Explicit, per-person permissions and identity.

In voice, full-duplex GPT-Live hands work off to backend agents and should stay quiet unless asked.

## Latest active insights

- Giving a model curated excerpts of your own writing plus templates and brand design elements makes it 'replicate' rather than 'replace' you. Kiely notes that context windows and token costs mean you send excerpts rather than the whole corpus. ([Inside the No AI Slop Manifesto (with author Philip Kiely)](../videos/2026-12-27-inside-the-no-ai-slop-manifesto-with-author-philip-kiely.md), 2026-12-27, relevance 3/5)
- As models improve, review moves from line-by-line output checks to plans, designs, evals, datasets, and traces and trajectories of agents. Review becomes a holistic, statistical picture of a system's capabilities. ([Inside the No AI Slop Manifesto (with author Philip Kiely)](../videos/2026-12-27-inside-the-no-ai-slop-manifesto-with-author-philip-kiely.md), 2026-12-27, relevance 3/5)
- Match the depth and style of review to the stakes and nature of the artifact. A throwaway website can be checked just by loading it, while mission-critical performance or reliability work needs deep understanding of what is under the hood. ([Inside the No AI Slop Manifesto (with author Philip Kiely)](../videos/2026-12-27-inside-the-no-ai-slop-manifesto-with-author-philip-kiely.md), 2026-12-27, relevance 3/5)
- /teamwork begins with a scoping interview about what to build and how to verify it, producing a prompt the user must approve. It then works autonomously across milestones in a dedicated project folder, with independent critics, challengers and auditors who verify real test runs. ([Subagents, Boost, Workflows, Swarm, or Teamwork? Antigravity multi-agent guide](../videos/2026-12-26-subagents-boost-workflows-swarm-or-teamwork-antigravity-mult.md), 2026-12-26, relevance 4/5)
- /run-workflow has Antigravity generate a short Python script that controls which isolated agents run and in what order, each returning structured JSON. The user approves the script before it runs and can save it in their repo for reuse. ([Subagents, Boost, Workflows, Swarm, or Teamwork? Antigravity multi-agent guide](../videos/2026-12-26-subagents-boost-workflows-swarm-or-teamwork-antigravity-mult.md), 2026-12-26, relevance 4/5)
- The recommended hybrid AI split works as follows. Private, offline and zero-cost tasks run locally. Heavy reasoning, large files, broad world knowledge and media generation escalate to cloud models such as Gemini 4. ([How mobile AI coding changed in 2026: 5 big shifts (iOS & Android)](../videos/2026-12-26-how-mobile-ai-coding-changed-in-2026-5-big-shifts-ios-androi.md), 2026-12-26, relevance 3/5)
- The desktop app became a command center with a built-in browser and PDF viewer next to the chat, scheduled background automations, and a plugin marketplace. The marketplace syncs with the CLI and includes Figma, Linear, Notion, Stripe and Vercel. ([Same model, 3x better: Inside Google Antigravity's first year](../videos/2026-12-24-same-model-3x-better-inside-google-antigravity-s-first-year.md), 2026-12-24, relevance 3/5)
- /teamwork mode first interviews the user to produce a design doc that answers the questions agents will need. The agents then work autonomously and self-organize, which is an intent-capture-before-delegation pattern beyond parallel /swarm. ([Same model, 3x better: Inside Google Antigravity's first year](../videos/2026-12-24-same-model-3x-better-inside-google-antigravity-s-first-year.md), 2026-12-24, relevance 3/5)
- The model is claimed to have much better front-end design taste (typography, color, spacing), and responds to mood-level prompts like a coffee shop site that 'feels like slow Sunday morning' versus a 'busy little espresso bar in Milan' to produce very different designs from the same assets. ([Get the most out of GPT-6.3 Astra](../videos/2026-12-24-get-the-most-out-of-gpt-6-3-astra.md), 2026-12-24, relevance 3/5)
- For multi-file analysis, start from the specific question you want answered (e.g. why orders rose but revenue stayed flat) and ask for a one-page report with a chart plus shown calculations so you can verify the numbers. ([Get the most out of GPT-6.3 Astra](../videos/2026-12-24-get-the-most-out-of-gpt-6-3-astra.md), 2026-12-24, relevance 3/5)
- The video carries no technical or design detail about how dots work: the transcript holds only music and bell sounds for the full 60 minutes. ([Holiday Fireplace with dots](../videos/2026-12-23-holiday-fireplace-with-dots.md), 2026-12-23, relevance 1/5)
- OpenAI is promoting a ChatGPT companion character called a 'dot', positioned as 'a little company' while finishing tasks, which points to a persona or ambient-presence approach to assistant UX. ([Holiday Fireplace with dots](../videos/2026-12-23-holiday-fireplace-with-dots.md), 2026-12-23, relevance 1/5)
- Inside Anthropic, Claude use is multiplayer and public: threads in Claude tag let people see and join each other's sessions. Claude instances also communicate behind the scenes, for example flagging a bug in another person's code. ([Jared Kaplan and Dianne Penn: Building for the next model](../videos/2026-12-22-jared-kaplan-and-dianne-penn-building-for-the-next-model.md), 2026-12-22, relevance 4/5)
- Skills came out of a failed first attempt at Cowork, which aimed to make Claude Code usable for non-coders. The team built skills first to bridge user inputs to good outcomes, then returned to Cowork about nine months later. ([Jared Kaplan and Dianne Penn: Building for the next model](../videos/2026-12-22-jared-kaplan-and-dianne-penn-building-for-the-next-model.md), 2026-12-22, relevance 4/5)
- Research-to-product at Anthropic is iterative, not a one-way handoff. Computer use was tried and failed on Claude 3, began working around 3.5 new/3.6, shipped to the API first for developers, and reached full app form 6+ months later. Who you ship to depends on how reliable the capability is for that user group. ([Jared Kaplan and Dianne Penn: Building for the next model](../videos/2026-12-22-jared-kaplan-and-dianne-penn-building-for-the-next-model.md), 2026-12-22, relevance 4/5)
- Penn says user experience combines tokens and pixels, and teams should stop orienting mainly around static surfaces like onboarding flows. AI products are increasingly dynamic and need UI that adapts to them. ([Jared Kaplan and Dianne Penn: Building for the next model](../videos/2026-12-22-jared-kaplan-and-dianne-penn-building-for-the-next-model.md), 2026-12-22, relevance 4/5)
- Anthropic considers pixel polish overvalued for agent products. The higher-ROI work is 'sweating the tokens': reading user and agent transcripts to understand human–agent flows, because a perfect UI may be obsolete when agent behavior changes in 2–3 months. ([Jared Kaplan and Dianne Penn: Building for the next model](../videos/2026-12-22-jared-kaplan-and-dianne-penn-building-for-the-next-model.md), 2026-12-22, relevance 4/5)
- The speaker recommends re-trying tasks AI previously failed at rather than assuming it still can't, and keeping an experimental mindset because capabilities keep changing. ([Why is AI moving so fast?](../videos/2026-12-22-why-is-ai-moving-so-fast.md), 2026-12-22, relevance 2/5)
- From the user's perspective, model improvements can look like zero progress until the whole chain holds, so long multi-step workflows such as a battery-materials search loop flip from failing to working between model releases. ([Why is AI moving so fast?](../videos/2026-12-22-why-is-ai-moving-so-fast.md), 2026-12-22, relevance 2/5)
- Gemini's canvas has a built-in note feature: click an element, add a note, send it. The pinned context steers iteration, for example removing an unwanted popup or fixing mobile responsiveness on a specific element. ([Build a custom Smart Inbox with Gemini agent (no code)](../videos/2026-12-22-build-a-custom-smart-inbox-with-gemini-agent-no-code.md), 2026-12-22, relevance 4/5)
- Gemini asked for confirmation before a destructive bulk action on 74 Gmail threads, and the action offered undo afterward. This is a working example of a confirm-plus-undo approval pattern for agent bulk operations. ([Build a custom Smart Inbox with Gemini agent (no code)](../videos/2026-12-22-build-a-custom-smart-inbox-with-gemini-agent-no-code.md), 2026-12-22, relevance 4/5)
- User corrections become standing triage rules saved to Gemini's persistent memory. A Rules panel in the app header lets the user view and edit them, and a 'memory updated' indicator confirms the save. The speaker says Gemini also updates memory automatically by reflecting on conversations, which Google calls 'dreaming'. ([Build a custom Smart Inbox with Gemini agent (no code)](../videos/2026-12-22-build-a-custom-smart-inbox-with-gemini-agent-no-code.md), 2026-12-22, relevance 4/5)
- The cleanup view splits low-value mail into 'high confidence safe to clear' and 'low confidence' buckets, each with select-all. A per-item 'flag as important' override is written back as feedback, so bulk actions stay supervised. ([Build a custom Smart Inbox with Gemini agent (no code)](../videos/2026-12-22-build-a-custom-smart-inbox-with-gemini-agent-no-code.md), 2026-12-22, relevance 4/5)
- Because the canvas app is a standalone sandboxed page, its action buttons copy a ready-to-paste prompt with the email's context embedded instead of calling the agent directly. A queue lets the user batch several actions into one paste back to the agent. ([Build a custom Smart Inbox with Gemini agent (no code)](../videos/2026-12-22-build-a-custom-smart-inbox-with-gemini-agent-no-code.md), 2026-12-22, relevance 4/5)
- Wrapping an agent's text triage in a custom canvas UI gives the agent an interface. Prioritized emails show as one flat list with details visible at a glance, plus agent-added tags such as 'due today' and '4:00 p.m. window'. The presenter found this more usable than a chat summary. ([Build a custom Smart Inbox with Gemini agent (no code)](../videos/2026-12-22-build-a-custom-smart-inbox-with-gemini-agent-no-code.md), 2026-12-22, relevance 4/5)

## Open questions

- Will WebMCP and MCP Apps extensions (annotations, entry points, mention search) standardize across ChatGPT, Gemini and Claude, or fragment per host?
- How far can auto-merge and auto-approve go before 'Yolo merge' erodes intent alignment? Is regret-free merge rate the right metric?
- Anthropic argues for 'sweating the tokens' over pixel polish. How much should design-system investment shift toward agent-facing catalogs and skills?
- Do proactive agents (Duet, Dots, minis) keep notification fatigue low at scale, and which rate-limit defaults win?
- Are vendor claims of better design taste (GPT-6.3 Astra) borne out on governed design-system output, or do in-distribution defaults persist?

## Changelog

_No changes yet._
