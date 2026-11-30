# Topics

| Topic | Active | Stale | Updated |
|---|---|---|---|
| [Agents](agents.md) | 284 | 0 | 2026-11-30 |
| [Evals](evals.md) | 139 | 0 | 2026-11-30 |
| [RAG & retrieval](rag.md) | 21 | 0 | 2026-11-30 |
| [MCP & tools](mcp-tools.md) | 116 | 0 | 2026-11-30 |
| [Coding agents](coding-agents.md) | 215 | 0 | 2026-11-30 |
| [UX for AI](ux-for-ai.md) | 197 | 0 | 2026-11-30 |
| [Infra & cost](infra-cost.md) | 133 | 0 | 2026-11-30 |
| [Model releases](model-releases.md) | 40 | 0 | 2026-11-30 |
| [Startups & product](startups-product.md) | 39 | 0 | 2026-11-30 |
| [Agent memory & context](agent-memory.md) | 62 | 0 | 2026-11-30 |
| [AI security](ai-security.md) | 102 | 0 | 2026-11-30 |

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
