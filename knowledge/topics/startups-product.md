# Startups & product

> Product strategy, go-to-market, case studies, building AI companies.

_57 active · 0 stale · synthesis updated 2026-12-07_

## Current best understanding

**Agent products are becoming end-user build surfaces, and UX now shapes adoption.** As of Dec 2026, ChatGPT Sites turns prompts into hosted, shareable apps. They include a built-in spreadsheet-like database, file storage, real-time multi-device sync, Sign in with ChatGPT for identity, per-Site analytics and custom URLs, and viewer/editor roles on Business/Enterprise plans. OpenAI claims 8M Sites and over 70% of its staff use them instead of decks. Sign in with ChatGPT also tripled Supabase plugin installs, and plugins are ranked by conversion, active use and retention. There is a broader pattern of per-role, intent-driven micro-apps:
- ArtCraft studios vibe-coding their own UIs
- Prototypes replacing mood boards
- Non-developers building 'chief of staff' agents in hours

The recurring lesson is that poor adoption often comes from the wrong interface, not the wrong model. Extensibility also doubles as product discovery: Antigravity's agent swarms started as a user plugin before joining the core product.

**Design the agent's shape before its intelligence.** First classify the problem as automation, fixed workflow or agent; most enterprise cases need only a workflow (Nov 2026). Lovable found multi-agent worked only once models caught up. Customers buy agents that automate one process end-to-end, for integration, trust and efficacy reasons.
- **Build** what encodes your domain: tool registry, permission gates, phases, budgets.
- **Buy** durable execution: Temporal, Inngest, Restate, or Claude Managed Agents (beta).
- **Data agents** at Ramp, Stripe (Kai), DoorDash (Vera), OpenAI and Anthropic query the modeled BI warehouse, not raw systems.
- **Domain-encoded agents** show measurable lifts, e.g. Monaco's 30%+ re-engagement reply rates.
- **Rollout discipline** matters: Glean uses golden evals, a ~2-week soak with ~1,500 staff, then A/B tests. Google serves model candidates to 100k+ internal engineers.

**Abundant code moves the bottlenecks to absorption, review and demand.** Throughput claims keep climbing:
- Cognition: 40x merged PRs on 2.7x headcount
- Another team: 4x PRs, median merge down from 2.1 days to 3.4 hours
- Ramp: ~75% of code written by Inspect
- Google: ~75% of new code written by AI
- Amp: $100M+ ARR with 21 people

The costs are showing too. Datadog's flat 1–2% incident rate now means more outages, 71% of respondents feel pressure to ship more, and Yegge's users asked for a slower pace. Teams are shrinking to 2–4 person definer/builder pods. That puts weight on release gating, summarization, human-facing changelogs and shared specs/protocols, which are core AX and dev-portal problems. Only the top 20–25% of enterprises see ~2x gains; most see 10–20%.

## Latest active insights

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
- Adoption began with a pilot of about 100 people, and it was quickly clear everyone needed access, despite scientific skeptics. ([How AI is being used in medical research](../videos/2026-12-01-how-ai-is-being-used-in-medical-research.md), 2026-12-01, relevance 2/5)
- To bridge experts and engineers, Monaco shares the same MCP, Slack bot and skills between agents and humans, dogfoods its own product, and embeds its best salesperson as head of agent deployment, with salespeople getting equal vote on what to build. ([Building World-Class GTM into an Agent — Mihail Eric, Monaco](../videos/2026-12-01-building-world-class-gtm-into-an-agent-mihail-eric-monaco.md), 2026-12-01, relevance 3/5)
- Domain-encoded agents produced measurable gains: the re-engagement agent reaches 30%+ reply rates on cold-gone warm leads (~10x a typical cold start), and the lookalike agent gets ~5.8% reply rate versus 2–3% for best-case cold outbound. ([Building World-Class GTM into an Agent — Mihail Eric, Monaco](../videos/2026-12-01-building-world-class-gtm-into-an-agent-mihail-eric-monaco.md), 2026-12-01, relevance 3/5)
- Coding agents raised Datadog's PR volume sharply while the share of incident-causing PRs stayed flat at about 1–2%, so the absolute number of outages grew. The goal shifted away from total incident count toward lowering severity and catching more major problems before merge. ([Don't Merge That: An Agentic Approach to Catching Outages at 10,000... - Joris Bonnefoy, Datadog](../videos/2026-11-29-don-t-merge-that-an-agentic-approach-to-catching-outages-at.md), 2026-11-29, relevance 3/5)
- 71% of respondents feel pressure to produce more simply because AI makes it possible, and only 195 said they never feel it. Some report companies now expect a major ship every day. ([The True Cost of AI Coding — Scott Tolinski, Syntax](../videos/2026-11-29-the-true-cost-of-ai-coding-scott-tolinski-syntax.md), 2026-11-29, relevance 3/5)
- Cloudflare built Clef, a decision model, in response to Jev: it started experimenting 3 days after Jev launched and trained the model over 48 hours in a weekend. It then shipped four models in three weeks, including Cleric. ([Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare](../videos/2026-11-27-why-cloudflare-became-a-neolab-michelle-chen-cloudflare.md), 2026-11-27, relevance 3/5)
- Cloudflare's original Workers AI bet was that models would shrink and network latency would dominate. Models instead grew from about 7B to around 3T parameters, so Cloudflare pivoted to serverless hosting of large open models. ([Why Cloudflare Became a Neolab — Michelle Chen, Cloudflare](../videos/2026-11-27-why-cloudflare-became-a-neolab-michelle-chen-cloudflare.md), 2026-11-27, relevance 3/5)
- Glean's rollout process for any AI change: a golden eval set for every intelligent surface, a soak of about two weeks with roughly 1,500 internal employees and active feedback, then A/B testing with customers. ([Stop Paying LLM Prices for Yes-or-No Answers — Chinmay Goyal, Glean](../videos/2026-11-27-stop-paying-llm-prices-for-yes-or-no-answers-chinmay-goyal-g.md), 2026-11-27, relevance 3/5)
- Liu recommends that team leads who believe AI raises productivity reinvest the saved time in exploration: trying other tools, studying industrial design and consuming the media you are building for, so the team returns with a point of view. ([Execution Is Free. How Ambitious Are You? — Jason Liu, OpenAI](../videos/2026-11-26-execution-is-free-how-ambitious-are-you-jason-liu-openai.md), 2026-11-26, relevance 3/5)
- Because code is now abundant, the bottleneck has moved to demand. Agents can help prioritize which market questions to ask, synthesize and re-rank answers overnight, and allocate limited experiment bandwidth, for example on price elasticity. ([Stop Building Software Factories — Justin McCarthy, Diffusion](../videos/2026-11-26-stop-building-software-factories-justin-mccarthy-diffusion.md), 2026-11-26, relevance 2/5)

## Open questions

- Will ChatGPT Sites-style prompt-built apps with Sign in with ChatGPT displace internal tools and SaaS for enterprise teams, and how will governance and design systems apply to them?
- How should products gate and summarize agent output so users and reviewers can absorb it, and who owns that release UX?
- Are the 10–40x productivity claims (Cognition, Amp) reproducible outside AI-native firms, given that most enterprises report only 10–20% gains?
- As agent swarms and multi-agent setups return (Antigravity), when do they beat single-agent or fixed-workflow designs in reliability and trust?
- Will harness-as-a-service (Claude Managed Agents, Temporal, etc.) become the standard layer, leaving permission and approval UI as the main differentiator?

## Changelog

_No changes yet._
