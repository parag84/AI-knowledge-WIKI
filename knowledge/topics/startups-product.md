# Startups & product

> Product strategy, go-to-market, case studies, building AI companies.

_67 active · 0 stale · synthesis updated 2026-12-14_

## Current best understanding

**AI gains come from redesigning the work, not bolting AI on.** As of Dec 2026, Amazon reports that teams which only sped up code generation saw about 1.1–1.2x gains. Teams that changed how they worked saw a median 4.5x, though many got slower first. This matches McKinsey (Nov 2026): most enterprises see 10–20% gains and the top 20–25% see about 2x. Teams are shrinking to 2–4 person pods split into definer and builder roles.

Throughput is now extreme:
- Factory shipped about 800 PRs in one week, 99% written by Droid.
- Omnigent handles about 4,400 PRs a month.
- Cognition reports 40x merged PRs.

The bottleneck has moved to review, release gating and human absorption. Lookahead finds 92% of developers feel faster, against about 14% more work actually delivered, and 68% report higher workload. Patterns worth borrowing for AX:
- issue-to-repro-to-fix agent pipelines (Omnigent's OmniResolve, Amp's apology-and-notify bug loop);
- workstreams that run continuously (Factory's bug-report and flaky-test streams);
- a subtract-first agent role that removes code, with the same discipline applied to the roadmap;
- golden evals plus an internal soak before rollout (Glean, Google Antigravity with 100k+ internal users).

On product and go-to-market:
- **Classify before building.** Decide whether a problem needs automation, a fixed workflow or an agent; most enterprise problems need only a workflow.
- **Sell one process automated end to end** rather than a general agent.
- **Build the domain layer, buy the rest.** Build the tool registry, permission gates and budgets yourself, and buy durable execution (Temporal, Inngest, Restate, or Claude Managed Agents in beta).
- **Standards are consolidating.** OpenAI now backs MCP, MCP Apps, Agent Skills, AGENTS.md and Open Responses instead of its 2023 plugin format.
- **Distribution runs through platforms.** Sign in with ChatGPT, ChatGPT Sites (8M sites, with a built-in database, analytics and roles) and a 4,000-plugin directory ranked by conversion, usage and retention.
- **Onboarding is a design surface.** Claude Duet (Dec 2026) carries over memory, skills and connected apps, and beats the blank start with the prompt 'What could you take on for me this week?'

## Latest active insights

- Omnigent's own repo uses an issue pipeline where an agent first reproduces a reported issue and hands the repro to an 'OmniResolve' agent that proposes a PR and works with maintainers, motivated by roughly 4,400 PRs in a month. ([Agentic Code Review with Omnigent — Elise Gonzales & Bradford Chang, Databricks](../videos/2026-12-13-agentic-code-review-with-omnigent-elise-gonzales-bradford-ch.md), 2026-12-13, relevance 3/5)
- In one October week Factory shipped ~800 PRs to dev, 99% written and 100% reviewed by Droid; 52% of shipped PRs come from workstreams, with a Slack bug-report workstream merging 53 PRs/week and a flaky-test workstream ~40. ([Earning Autonomy: From Missions to Workstreams — Luke Alvoeiro, Factory](../videos/2026-12-12-earning-autonomy-from-missions-to-workstreams-luke-alvoeiro.md), 2026-12-12, relevance 4/5)
- Onboarding carries over existing Claude account memory, skills and connected apps. To get past a blank start, it suggests the prompt 'What could you take on for me this week?' ([How to get the most out of Claude Duet](../videos/2026-12-12-how-to-get-the-most-out-of-claude-duet.md), 2026-12-12, relevance 5/5)
- A dedicated agent role removes code to counter over-engineering. The same subtract-first principle is applied to the roadmap, because saying yes is now cheap and can erode product shape. ([Ship More as a Team of One with Kiro Crew — Doug Clauson, Kiro](../videos/2026-12-11-ship-more-as-a-team-of-one-with-kiro-crew-doug-clauson-kiro.md), 2026-12-11, relevance 3/5)
- Bolting AI onto an existing process and shrinking only code generation yielded about 1.1–1.2x gains at Amazon. Teams that changed how they worked saw a median 4.5x productivity improvement, measured against their own historical baseline. ([Ship More as a Team of One with Kiro Crew — Doug Clauson, Kiro](../videos/2026-12-11-ship-more-as-a-team-of-one-with-kiro-crew-doug-clauson-kiro.md), 2026-12-11, relevance 3/5)
- Clark's stated operating principle is: if you see challenging properties in the technology, tell the world so it can work on them. He frames this as 'technological optimism and appropriate fear.' ([Welcome to Anthropic](../videos/2026-12-11-welcome-to-anthropic.md), 2026-12-11, relevance 2/5)
- Agent search demand is growing fast. Exa went from about 12.5M requests a month two years ago to over 1.3B in October, roughly 100x. It indexes up to about 1M pages a second with about 3 minutes of crawl-to-index latency. ([What Your AI Doesn't Know: The Latest Trends in Agent Searches — Jeffrey Pinner, Exa](../videos/2026-12-10-what-your-ai-doesn-t-know-the-latest-trends-in-agent-searche.md), 2026-12-10, relevance 3/5)
- Block's Open Intelligence Kit breaks Goose into a Rust library for building custom agents, with ACP capability built in. Block's Spiral also offers rolling one-year grants of about $100,000 for open intelligence projects. ([AAIF First Anniversary Party - LIVE from San Francisco](../videos/2026-12-10-aaif-first-anniversary-party-live-from-san-francisco.md), 2026-12-10, relevance 3/5)
- OpenAI says it converged on MCP instead of pushing its 2023 plugins format, because one MCP server working everywhere beats per-vendor plugins. It now backs MCP, MCP Apps, agent skills, agent plugins, AGENTS.md and Open Responses, and experiments with extensions internally before proposing them to the community. ([AAIF First Anniversary Party - LIVE from San Francisco](../videos/2026-12-10-aaif-first-anniversary-party-live-from-san-francisco.md), 2026-12-10, relevance 3/5)
- Lookahead's research found developers perceive much faster shipping, but Harvard/Jellyfish data shows a smaller real gain, with code review as the bottleneck. Perceived code quality, not workload, best predicted job satisfaction. ([AI Engineer Sydney 2026 Keynote Livestream | Day 2](../videos/2026-12-08-ai-engineer-sydney-2026-keynote-livestream-day-2.md), 2026-12-08, relevance 4/5)
- Ramp, Stripe (Kai), DoorDash (Vera), OpenAI and Anthropic have built in-house data agents that connect to the same modeled warehouse used for BI rather than to raw systems of record. ([The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran](../videos/2026-12-05-the-new-job-of-the-data-team-is-providing-context-to-ai-geor.md), 2026-12-05, relevance 3/5)
- In industrial quoting, a technical exec-built multi-phase harness with expert review cut quote turnaround from months to under a day at roughly 95% accuracy; an Opus-driven video editing pipeline of ~12 steps logs every trace to Sentry so another LLM can diagnose failures and drive harness fixes. ([Agent Shapes: From Long-Horizon to Open-Ended — Yacine Mahdid, @deeplearningexplained](../videos/2026-12-05-agent-shapes-from-long-horizon-to-open-ended-yacine-mahdid-d.md), 2026-12-05, relevance 3/5)
- Antigravity's product feedback loop relies on shipping internally to over 100,000 Google employees, close to frontier model research. ([Judgement Is the Last Job — Ishaan Dey, Google DeepMind](../videos/2026-12-05-judgement-is-the-last-job-ishaan-dey-google-deepmind.md), 2026-12-05, relevance 4/5)
- Agent swarms in Antigravity began as a user-built plugin through the extensibility system before being folded into the core product, so extensibility doubles as product discovery. ([Judgement Is the Last Job — Ishaan Dey, Google DeepMind](../videos/2026-12-05-judgement-is-the-last-job-ishaan-dey-google-deepmind.md), 2026-12-05, relevance 4/5)
- Published Sites can be used on a phone and shared with others. Upcoming episodes will cover access control via Sign in with ChatGPT, database and file storage, and embedding OpenAI models such as image generation, voice translation and agents. ([Build your first Site | Getting Started with ChatGPT Sites · Ep. 1](../videos/2026-12-04-build-your-first-site-getting-started-with-chatgpt-sites-ep.md), 2026-12-04, relevance 3/5)
- Creators get per-Site analytics and custom URLs, and the analytics show which pages people find most useful. ([Build Sites others can use | Getting Started with ChatGPT Sites · Ep. 2](../videos/2026-12-04-build-sites-others-can-use-getting-started-with-chatgpt-site.md), 2026-12-04, relevance 3/5)
- On Business and Enterprise plans, sharing works like other workplace tools. Specific workspace members can be granted viewer or editor roles on a Site. ([Build Sites others can use | Getting Started with ChatGPT Sites · Ep. 2](../videos/2026-12-04-build-sites-others-can-use-getting-started-with-chatgpt-site.md), 2026-12-04, relevance 3/5)
- ChatGPT Sites include a built-in database, described as a set of spreadsheets for structured data, plus file storage, and the creator can inspect that data from the ChatGPT Sites tab. Multi-user state therefore needs no external backend, and the demo shows changes syncing across devices and sessions, sometimes in real time. ([Build Sites others can use | Getting Started with ChatGPT Sites · Ep. 2](../videos/2026-12-04-build-sites-others-can-use-getting-started-with-chatgpt-site.md), 2026-12-04, relevance 3/5)
- Results after a year: PR volume went 4x, median time to merge fell from 2.1 days to 3.4 hours, there were fewer threads per PR and fewer reverts, and auditability improved through captured evidence. The first month of rollout is double work. ([Fighting Slop — Ankit Jain, Aviator](../videos/2026-12-04-fighting-slop-ankit-jain-aviator.md), 2026-12-04, relevance 4/5)
- Named production users are Yelp for reservations and food orders, Speak for live language lessons, Fin for customer support, and Cognition, which is adding voice to Devin. ([Meet GPT-Live](../videos/2026-12-04-meet-gpt-live.md), 2026-12-04, relevance 4/5)
- A prompt like 'build a Site where guests upload a photo, choose a style and generate a comic book version' produces a working image-generation app; adding Sign in with ChatGPT lets returning visitors see previous generations. ([Add AI to your Site | Getting Started with ChatGPT Sites · Ep. 4](../videos/2026-12-04-add-ai-to-your-site-getting-started-with-chatgpt-sites-ep-4.md), 2026-12-04, relevance 2/5)
- The best way to get implementer buy-in is to involve implementers early so their product vision is represented, rather than handing them a wish-list spec. Failing that, the author should ask whether they would say yes to the proposal if they stood in the implementer's shoes. ([Lessons from Creating Agent Plugins - Jonathan Hefner, Vercel](../videos/2026-12-03-lessons-from-creating-agent-plugins-jonathan-hefner-vercel.md), 2026-12-03, relevance 3/5)
- Build vs buy: build the tool registry, permission gates, phases and budgets because they encode your domain. Buy the durable loop execution (Temporal, Inngest, Restate, or Claude Managed Agents, which is in beta as harness-as-a-service). ([Build a Coding Agent Harness From an Empty Loop — Tejas Kumar, IBM](../videos/2026-12-03-build-a-coding-agent-harness-from-an-empty-loop-tejas-kumar.md), 2026-12-03, relevance 4/5)
- Deliberate tactile design (small viewfinder, shake gesture, haptics, real-object sounds) was the app's differentiator and drove its viral spread. Soon built it to reduce selfie camera-shyness by making the camera feel like a toy. ([Building Pico Cam with Codex](../videos/2026-12-03-building-pico-cam-with-codex.md), 2026-12-03, relevance 3/5)
- For creative directors, working prototypes replace mood boards when pitching, which removes guessing about the envisioned end result and speeds up getting to 'yes'. ([Unleash your creativity with Codex](../videos/2026-12-02-unleash-your-creativity-with-codex.md), 2026-12-02, relevance 3/5)

## Open questions

- Are throughput claims (40x PRs, 4.5x velocity) real delivered value, or perception inflated by PR counts, given Harvard/Jellyfish's ~14% figure?
- What UX for release gating and summarization lets humans absorb agent output without becoming the bottleneck?
- Will MCP, MCP Apps and AGENTS.md fully displace vendor plugin formats, or will platform directories (ChatGPT plugins, Sites) recreate lock-in?
- Does building in-house replacements for SaaS (e.g. Amp's minimal CRM) generalize beyond small, highly technical teams?
- When is multi-agent orchestration worth it versus a single strong model plus simple workflows?

## Changelog

_No changes yet._
