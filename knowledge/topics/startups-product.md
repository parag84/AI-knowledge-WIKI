# Startups & product

> Product strategy, go-to-market, case studies, building AI companies.

_89 active · 0 stale · synthesis updated 2026-12-21_

## Current best understanding

**For AX and developer-portal work (Dec 2026):** agent platforms are turning into app-store-style ecosystems with explicit funnels. The ChatGPT plugin directory had about 4,000 plugins by Nov 2026. It ranks suggestions by conversion after install, active usage and retention. Submissions moved to `plugin.json` with automated checks. Review asks for should/shouldn't-use examples, a video walkthrough and a test account. In sample analytics, roughly 100 installs became about 50 account connections and 29 successful uses. That puts auth and onboarding as the main drop-off, which is a design problem. Sign in with ChatGPT tripled Supabase's plugin installs. ChatGPT Sites reportedly hosted 8M sites by Nov 2026, with a built-in database, analytics and role-based sharing. Artifact remixing ('Make my own' on an Explore page, company-scoped in beta) points to galleries plus intent-based remixing as the entry pattern. For personal agents, the base of model, memory, search and browser is commoditizing. Proactivity, meaning when to interrupt the user, is the differentiating ~20% and is an AX design question.

**Org adoption and throughput:** gains come from changing workflows, not from bolting AI on. Amazon saw 1.1–1.2x from bolt-on use versus a median 4.5x for teams that changed how they work. McKinsey found the top 20–25% of enterprises at about 2x. Patterns that work:
- Pairing an AI-first engineer with a domain expert on one workflow (Uber: 15h to 30 min).
- Tiger teams and hackathons rather than mandates.
- A shared company-wide agent baseline (Ramp's Inspect, about 75% of code).
- Narrow, process-specific agents. Most enterprise problems still fit fixed workflows.

Label-driven issue factories are spreading: Omnigent, Kiro at about 195 issues a day, and Factory, where 99% of PRs are Droid-written. Output now outruns review and absorption, though:
- Review and merge time rose more than 50% (Harvard/Jellyfish data).
- Datadog's incident count grew with PR volume.
- Yegge's users asked for a slower pace.

So release gating, summarization and 'reports, not PRs' outputs are emerging as UX needs.

**Strategy:** with code abundant, the bottleneck moves to demand and product shape. Recommended practices:
- Subtract-first roadmaps.
- Reserve factories for brownfield work.
- Use working prototypes and generative mockups to align stakeholders.
- Use extensibility as product discovery (Antigravity swarms began as a user-built plugin).

Vendors are converging on open standards: OpenAI backs MCP, MCP Apps, Agent Skills and AGENTS.md. Large enterprises such as LVMH run central multi-model platforms with direct vendor partnerships, so individual units can build their own agents without lock-in.

## Latest active insights

- A new Explore page lets users browse artifacts others made and select 'Make my own' to remix them by describing changes, with company-scoped Explore pages for Team and Enterprise. ([Everything new in Claude this month](../videos/2026-12-19-everything-new-in-claude-this-month.md), 2026-12-19, relevance 4/5)
- Self-serve credit-card access uses prepaid credits. Admins must turn on pay-as-you-go above quota, or usage stops when quota runs out. The common gotcha is that only the admin gets access by default, so licenses must be assigned to everyone else. ([How to build multi-model swarms in Google Antigravity](../videos/2026-12-18-how-to-build-multi-model-swarms-in-google-antigravity.md), 2026-12-18, relevance 4/5)
- The analytics dashboard shows an activation funnel; in sample data, of 100 installs about 50 connected an account and 29 used it successfully, pointing to auth/onboarding as the main drop-off to investigate. ([What’s new for ChatGPT plugin developers](../videos/2026-12-18-what-s-new-for-chatgpt-plugin-developers.md), 2026-12-18, relevance 4/5)
- Review requires examples of when the plugin should and shouldn't be used, a short video walkthrough, and a test account if auth is needed; after approval the developer chooses when to publish. ([What’s new for ChatGPT plugin developers](../videos/2026-12-18-what-s-new-for-chatgpt-plugin-developers.md), 2026-12-18, relevance 4/5)
- Naga says top-down mandates like "adopt AI" fail. What worked was a tiger team with a two-day decision rule (escalate to the CTO on day two), plus top engineers coaching others and hackathons; Uber's biggest internal AI assistant came out of a hackathon in India. ([Running agents across Uber](../videos/2026-12-18-running-agents-across-uber.md), 2026-12-18, relevance 3/5)
- Pairing an AI-first engineer with a functional expert to automate one specific workflow worked better than spreading AI across everyone. A weekly finance capital-allocation process across cities dropped from about 15 hours to about 30 minutes. ([Running agents across Uber](../videos/2026-12-18-running-agents-across-uber.md), 2026-12-18, relevance 3/5)
- The company hired a dedicated AI lead and framed adoption as reframing roles from task lists to problems to solve. The aim is to use AI to expand people's ideas rather than replace them. ([How PerfectTed is making AI everyone’s advantage with ChatGPT and Codex](../videos/2026-12-17-how-perfectted-is-making-ai-everyone-s-advantage-with-chatgp.md), 2026-12-17, relevance 2/5)
- ChatGPT-generated visual mockups for a multi-channel marketing campaign came very close to the final photography. This suggests generative mockups work as a pre-production alignment tool. ([How PerfectTed is making AI everyone’s advantage with ChatGPT and Codex](../videos/2026-12-17-how-perfectted-is-making-ai-everyone-s-advantage-with-chatgp.md), 2026-12-17, relevance 2/5)
- Hand-drawn pencil and pen illustrations plus text measurements were turned into supplier-ready technical drawings for a product gift set using ChatGPT. ([How PerfectTed is making AI everyone’s advantage with ChatGPT and Codex](../videos/2026-12-17-how-perfectted-is-making-ai-everyone-s-advantage-with-chatgp.md), 2026-12-17, relevance 2/5)
- Anthropic plans to publish the conjectures and offer grants to external scientists to test them in the lab. ([The latest from our biology team](../videos/2026-12-17-the-latest-from-our-biology-team.md), 2026-12-17, relevance 3/5)
- The speaker frames personal agents as 80% easy composition of model, memory, search and browser use. The differentiating 20% is proactivity, meaning deciding when something is important enough to trigger a message. ([Build a Personal Agent with Exa Search — Jakub Hojsan, Exa](../videos/2026-12-17-build-a-personal-agent-with-exa-search-jakub-hojsan-exa.md), 2026-12-17, relevance 3/5)
- The engineers estimate a comparable in-place migration would traditionally need about 20 experienced engineers over roughly two years. This team had around 15 people, many part-time and without Rust experience, and it 'felt like 100'. ([Migrating the Messages API from Python to Rust](../videos/2026-12-16-migrating-the-messages-api-from-python-to-rust.md), 2026-12-16, relevance 3/5)
- Deutsche Telekom co-developed the feature with OpenAI while the model was still being built, feeding back network integration findings. The team credits this with lower latency and better translation quality, compared with its older cycle of a year or more. ([How Deutsche Telekom is transforming telecommunications with OpenAI](../videos/2026-12-16-how-deutsche-telekom-is-transforming-telecommunications-with.md), 2026-12-16, relevance 2/5)
- The original OpenAI translation demo was turn-by-turn and imperfect, yet still convincing enough to start a production effort. This shows how a rough demo can justify an early bet. ([How Deutsche Telekom is transforming telecommunications with OpenAI](../videos/2026-12-16-how-deutsche-telekom-is-transforming-telecommunications-with.md), 2026-12-16, relevance 2/5)
- Deutsche Telekom placed real-time translation inside the phone network itself, so callers don't need a separate app. Each person speaks their own language and the other party hears a translation. ([How Deutsche Telekom is transforming telecommunications with OpenAI](../videos/2026-12-16-how-deutsche-telekom-is-transforming-telecommunications-with.md), 2026-12-16, relevance 2/5)
- Kiro's own repo receives about 195 issues a day. A label-driven 'software factory' routes each one: bugs go through reproduce, fix and merge, while feature requests go through triage using 'five whys' and principles. Issues escalate to a 'needs triage/needs human' state only when a human is required. ([Build Your First Kiro Crew App — Arundeep Nagaraj & Dan Kiuna, AWS](../videos/2026-12-16-build-your-first-kiro-crew-app-arundeep-nagaraj-dan-kiuna-aw.md), 2026-12-16, relevance 4/5)
- Reports, not PRs, are the main value: at least half of customers just want a validated pain point they can hand to their own agent, so the pipeline outputs either a mergeable PR or a report. ([Our Agents Shipped 6,000 PRs. Now They Build Features — Alex Lebedev, PostHog](../videos/2026-12-15-our-agents-shipped-6-000-prs-now-they-build-features-alex-le.md), 2026-12-15, relevance 4/5)
- Privacy is positioned as a product feature: the live screen video and microphone audio are not retained or used for training. Access launches on Pro and Business Premium plans on Mac first, with a holiday promotion for Plus and Business Standard users. ([Introducing Skydive in ChatGPT: Use your computer at the speed of thought](../videos/2026-12-14-introducing-skydive-in-chatgpt-use-your-computer-at-the-spee.md), 2026-12-14, relevance 4/5)
- The media side of the partnership covers both licensing curated content from LVMH titles into ChatGPT and using ChatGPT to transform newsroom workflows so journalists spend less time on admin. ([LVMH and OpenAI | Bringing AI to every Maison](../videos/2026-12-14-lvmh-and-openai-bringing-ai-to-every-maison.md), 2026-12-14, relevance 2/5)
- LVMH moved from accessing OpenAI via Azure OpenAI (~3 years) to a direct partnership whose main value is access to OpenAI product, R&D and forward-deployed engineers; over 1,000 LVMH tech employees, especially product owners and managers, use Codex. ([LVMH and OpenAI | Bringing AI to every Maison](../videos/2026-12-14-lvmh-and-openai-bringing-ai-to-every-maison.md), 2026-12-14, relevance 2/5)
- The generic flagship agent MaIA is open to every employee and Maison, with adoption reported at roughly 60,000–70,000 weekly users. ([LVMH and OpenAI | Bringing AI to every Maison](../videos/2026-12-14-lvmh-and-openai-bringing-ai-to-every-maison.md), 2026-12-14, relevance 2/5)
- LVMH runs a central internal AI platform/framework with multi-model access (including Chinese model partners for China) so each of its Maisons can build its own business-specific agents, while keeping autonomy rather than depending on one vendor. ([LVMH and OpenAI | Bringing AI to every Maison](../videos/2026-12-14-lvmh-and-openai-bringing-ai-to-every-maison.md), 2026-12-14, relevance 2/5)
- Omnigent's own repo uses an issue pipeline where an agent first reproduces a reported issue and hands the repro to an 'OmniResolve' agent that proposes a PR and works with maintainers, motivated by roughly 4,400 PRs in a month. ([Agentic Code Review with Omnigent — Elise Gonzales & Bradford Chang, Databricks](../videos/2026-12-13-agentic-code-review-with-omnigent-elise-gonzales-bradford-ch.md), 2026-12-13, relevance 3/5)
- In one October week Factory shipped ~800 PRs to dev, 99% written and 100% reviewed by Droid; 52% of shipped PRs come from workstreams, with a Slack bug-report workstream merging 53 PRs/week and a flaky-test workstream ~40. ([Earning Autonomy: From Missions to Workstreams — Luke Alvoeiro, Factory](../videos/2026-12-12-earning-autonomy-from-missions-to-workstreams-luke-alvoeiro.md), 2026-12-12, relevance 4/5)
- Onboarding carries over existing Claude account memory, skills and connected apps. To get past a blank start, it suggests the prompt 'What could you take on for me this week?' ([How to get the most out of Claude Duet](../videos/2026-12-12-how-to-get-the-most-out-of-claude-duet.md), 2026-12-12, relevance 5/5)

## Open questions

- Will proactive personal agents (Duet, Muse, Poke) settle on shared interruption and notification patterns, or stay vendor-specific?
- Can review and release-gating UX keep pace with agent PR volume, or will incident severity keep rising (Datadog, Jellyfish data)?
- Is the developer gap between perceived and measured productivity (92% say they ship faster vs ~14% more work delivered) closing as workflows change?
- Will plugin and app directories (ChatGPT plugins, Sites, artifact Explore) reward ecosystems built on open MCP, or recreate per-vendor lock-in through auth and entitlements?
- Do thin vertical agent wrappers survive model releases, or does value shift to domain-encoded workflows and data?

## Changelog

_No changes yet._
