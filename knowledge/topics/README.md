# Topics

| Topic | Active | Stale | Updated |
|---|---|---|---|
| [Agents](agents.md) | 672 | 0 | 2026-12-27 |
| [Evals](evals.md) | 322 | 0 | 2026-12-27 |
| [RAG & retrieval](rag.md) | 54 | 0 | 2026-12-27 |
| [MCP & tools](mcp-tools.md) | 270 | 0 | 2026-12-27 |
| [Coding agents](coding-agents.md) | 490 | 0 | 2026-12-27 |
| [UX for AI](ux-for-ai.md) | 542 | 0 | 2026-12-27 |
| [Infra & cost](infra-cost.md) | 309 | 0 | 2026-12-27 |
| [Model releases](model-releases.md) | 96 | 0 | 2026-12-27 |
| [Startups & product](startups-product.md) | 113 | 0 | 2026-12-27 |
| [Agent memory & context](agent-memory.md) | 179 | 0 | 2026-12-27 |
| [AI security](ai-security.md) | 265 | 0 | 2026-12-27 |

## Proposed topics (awaiting approval in `config/topics.yaml`)

- `local-ai` Local & on-device AI: Running models on owned hardware (quantization, inference engines, consumer GPUs) is a recurring theme not captured by infra-cost alone.
- `on-device-ai` On-device / Web AI: Client-side inference in browsers and devices (WebGPU, WebNN, LiteRT) is a recurring theme with distinct UX, privacy and cost tradeoffs that no current topic covers.
- `ai-safety-governance` AI safety & release governance: Covers staged or restricted model releases, safety research publication and corporate governance structures like PBCs, which none of the existing slugs capture.
- `semantic-layer-grounding` Semantic layers & data governance for agents: Grounding agents on governed business definitions, lineage and PII policies is a distinct enterprise-data theme not well covered by RAG or tools alone.
- `i18n-accessibility` Internationalization & accessibility for AI: Multiple talks (MCP i18n SEP, multilingual voice-first users, GBV survivors' coded language) treat language and accessibility as first-class agent design concerns not covered by ux-for-ai alone.
- `agent-experience-dx` Agent experience for tools (AX for CLIs/APIs): Several talks treat agents as the primary users of CLIs, MCP servers and docs (pipe tax, agent mode, skill.md as interface), a design discipline distinct from UX for human users of AI.
- `decision-models` Decision / system-one models: Several talks centre on a new class of single-forward-pass classifier models (Jev, Clef, Cleric, Gemini Decisions API) that are distinct from generative LLMs and drive routing, judging and intent-detection patterns.
- `spec-driven-development` Spec-driven development: Writing and verifying specs/requirements as the primary artifact handed to coding agents is a recurring theme not cleanly covered by coding-agents or evals.
- `realtime-multimodal` Real-time multimodal agents: Live voice/vision streaming agents with interruption and frame handling are a distinct architectural and UX theme not fully covered by agents or ux-for-ai.
- `voice-agents` Voice agents: Full-duplex voice interfaces over agent backends are a distinct design and engineering area that the current taxonomy only partly covers.
- `developer-wellbeing` Developer wellbeing & AI: Talks about burnout, compulsive use and cognitive load from AI tools are a recurring theme that no current topic captures.
- `knowledge-graphs-ontologies` Knowledge graphs & ontologies: Neurosymbolic grounding with RDF/OWL/SHACL is a distinct theme from RAG retrieval and recurs as a guardrail technique for agents.
- `fine-tuning` Fine-tuning & post-training: Talks on LoRA/SFT post-training of open models for agent behavior don't fit cleanly into evals or model-releases.
- `generative-visual-assets` Generative visual assets: AI generation of editable SVG, icon, illustration and 3D assets is a distinct design-tooling theme not covered by the coding-agents or ux-for-ai tags.
- `agent-org-design` Agent organisation & people management: Talks like this treat multi-agent systems as org charts with named roles, one-on-ones, morale and handoffs, which is a recurring theme distinct from technical agent architecture.
- `reliability-sre` Reliability & SRE: SLOs, error budgets, incident management and rollback/roll-forward practices for AI-accelerated systems recur across content and fit only loosely under infra-cost.
- `agent-standards` Agent standards & interoperability: Specs like MCP, A2A, ACP, Agents MD and now agent-runtime standards are a recurring theme distinct from tool use alone.
- `generative-ui` Generative UI: Protocols and patterns like A2UI where agents compose or generate interface components at runtime are a recurring, distinct theme beyond general UX for AI.
- `ai-app-builders` AI app builders / vibe-coded apps: Prompt-to-app platforms like ChatGPT Sites that bundle hosting, database, auth and sharing are a recurring product category that the existing taxonomy doesn't cover cleanly.
- `vibe-coding-app-builders` Prompt-to-app builders: Consumer prompt-to-website/app products (ChatGPT Sites and similar) are a distinct category that doesn't fit cleanly under coding-agents, which is developer-focused.
- `open-standards` Open standards & interoperability: Talks about how agent-ecosystem specs (MCP, Agent Skills, Agent Plugins) are governed and adopted don't fit cleanly under tool-use mechanics.
- `data-pipelines` Data pipelines & entity resolution: Document parsing, deduplication, typed extraction and entity resolution to build agent-ready systems of record is a recurring theme not covered by RAG or memory slugs.
- `cloud-networking` Cloud & Kubernetes networking: Infrastructure networking and cluster security content like Kubernetes network policies doesn't fit the AI-focused taxonomy.
- `voice-ux` Voice & conversational UX: Voice-first agent interactions such as interruption, turn-taking and multimodal handoffs are a recurring theme not explicitly covered by ux-for-ai.
- `proactive-agents` Proactive agents: Agents that initiate contact (briefs, alerts, goal pursuit) are a distinct interaction paradigm from request/response assistants and recur as a product category.
- `ai-for-science` AI for Science: Agent-driven scientific discovery (biology, genome mining, lab validation) is a recurring theme not covered by existing product or agent slugs.
- `ai-safety-policy` AI safety & policy: Covers frontier-risk disclosure norms, CBRN testing and government testimony, which fit none of the existing product- or engineering-focused topics.
- `voice-interfaces` Voice & audio interfaces: Real-time voice agents, TTS voice design and transcription are a recurring interaction modality that ux-for-ai and model-releases only partially cover.
- `open-source-governance` Open source & governance: Several keynotes centre on open weights, neutral foundations and protocol stewardship, which no current slug captures directly.
- `workflow-orchestration` Workflow orchestration: Agent-authored deterministic workflows (DAGs, Airflow, Dagster) are a recurring production pattern that sits between agents and infra but fits neither cleanly.
- `agent-observability` Agent observability: Tracing, spans and run-level telemetry for agents is a recurring theme distinct from evals and general infra cost.
- `content-provenance` Content provenance & watermarking: Watermarking, AI-content detection and provenance (SynthID and similar) is a recurring trust theme that doesn't fit security or UX cleanly.
- `voice-ai` Voice & real-time speech AI: Real-time speech-to-speech translation and voice agents are a recurring theme with distinct UX and latency concerns not covered by existing topics.
- `physical-engineering` AI for hardware & physical engineering: Agents doing CAD, PCB layout and fabrication workflows are a distinct domain that no existing topic covers.
- `accessibility-ai` Accessibility & AI: Voice- and agent-driven computer control for disabled users is a distinct theme that existing UX-for-AI tagging doesn't capture specifically.
- `agentic-web-standards` Agentic web & browser standards: Browser-level specs like WebMCP, co-browsing and in-page agents are a distinct theme from server-side MCP and recur in web/platform talks.
- `multi-owner-agent-networks` Multi-owner agent networks: Agent-to-agent collaboration across different human owners, with identity, accountability and delegated authority, is a distinct theme from single-owner multi-agent orchestration.
- `agent-governance` Agent governance: Enterprise control planes for agents (registries, identity delegation, policy enforcement, gateways, kill switches) are a recurring theme that spans security, observability and ops but is not cleanly covered by a single existing slug.
- `agent-developer-experience` Agent developer experience (AX for tools): Designing CLIs, MCP servers, help text and docs where the primary user is an agent is a recurring theme not fully captured by mcp-tools or ux-for-ai.
- `ai-finops` AI FinOps & spend governance: Token spend attribution, forecasting, budgets and ROI across providers and org hierarchies is a growing theme that infra-cost only partly covers.
- `post-training-rl` Post-training & RL fine-tuning: Fine-tuning and reinforcement learning of agent models is a recurring theme not covered by model-releases or infra-cost.
- `multiplayer-agents` Multiplayer / collaborative agent workflows: Human-agent-human collaboration patterns (shared threads, handoffs, mentions into agent sessions) are an emerging theme that existing slugs only partly cover.
- `accessibility` Accessibility: Accessible output from AI-generated UI (semantic HTML, keyboard support, ARIA discipline) is a recurring theme that no existing topic covers.
