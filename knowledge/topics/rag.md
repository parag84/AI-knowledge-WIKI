# RAG & retrieval

> Retrieval-augmented generation, embeddings, search, context engineering over documents.

_34 active · 0 stale · synthesis updated 2026-12-07_

## Current best understanding

**Curated, machine-readable context beats exhaustive access (Nov–Dec 2026).** Several sources agree that agent accuracy comes from curated context rather than access to everything.

- Anthropic reported a gain of under 1% from giving agents all tables.
- Pointing an analytics agent at a web of MCP servers fails: source data is messy, query languages such as SOQL and JQL are weak, and the agent cannot join across systems. MCP tools stay useful for actions and for fetching fresh individual records.
- What works is a governed semantic layer, such as LookML with labels, descriptions, synonyms and agent-specific explores. It is backed by agent-readable maps:
  - Fivetran's `agents.root` schema standard (Dec 2026)
  - dataset cards that carry lineage
  - Knowledge Catalog lineage graphs
- For Parag's design-system work, the closest parallel is a YAML **primitives catalog** (Dec 2026). It links each component or surface to its code, docs and ADRs, so planning agents can find what to reuse, extend or delete without crawling the codebase.
- Provenance is a recurring theme and a UX signal:
  - certified-query badges on Claude Data charts (Nov 2026)
  - mandatory per-field source page and confidence in extraction pipelines
  - logged, reversible entity merges with a human-review band (0.5–0.95 match score)

**Retrieval architecture is shifting from a standalone vector DB toward hybrid and structural approaches.**

- **Hybrid in the warehouse:** use the warehouse's built-in vector index (BigQuery `VECTOR_SEARCH` via dbt) combined with structured filters.
- **Graph traversal:** GraphRAG and BigQuery Graph assemble complete context across relations. A counter-view keeps Postgres as the system of record and runs graphs only as a compute step, because models write SQL better than Cypher.
- **Reranking with model calls:** exposed as a SQL function in DuckDB, or run as tournament reranking under 1 s. An overnight hill-climbing harness raised the reranking eval score from 0.866 to 0.889.
- **Agent web search:** Exa argues for semantic search returning ~500-character excerpts, which cut tokens about 16x.
- **Fully local RAG:** VectorSearch.js with EmbeddingGemma and Gemma 4 searches about 100k paragraphs in about 100 ms on device.
- **Cheap-first pipelines:** rules, hashing and MinHash run before any model call, then a cheap classifier such as Haiku 5.5 handles leftovers.

**Long context and memory.**

- Treat context as an external variable. Recursive Language Models slice and query it, reaching about 2M tokens on ~500k-token windows. Hierarchical decision-model search over taxonomies avoids loading every option.
- Keep task history separate from rendered prompts.
- Naive vector RAG over chat history can't resolve changed facts. Memory layers need deduplication and conflict resolution, as in Vertex AI Memory Bank (~24 vs ~1,400 tokens). Store exact facts in SQL and meaning in vectors.
- A Claude-built wiki plus search beat raw semantic search (~53%) on the Stainless corpus.

## Latest active insights

- Skip a separate vector database: use the warehouse's built-in vector index (embedding generated incrementally in a dbt model) so agents can write hybrid queries combining a vector search predicate with structured filters like year and session type. ([The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran](../videos/2026-12-05-the-new-job-of-the-data-team-is-providing-context-to-ai-geor.md), 2026-12-05, relevance 3/5)
- Give the agent a map of the database by creating an 'agents' schema containing a 'root' table of markdown blobs that describes the other metadata tables (e.g. tables, columns, joins); the agent's system prompt simply says to read agents.root first, so it picks up schema changes automatically. ([The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran](../videos/2026-12-05-the-new-job-of-the-data-team-is-providing-context-to-ai-geor.md), 2026-12-05, relevance 3/5)
- Connecting an analytics agent directly to many source systems via MCP servers (the 'MCP web') fails in practice because source data is messy, query languages like SOQL, JQL or Slack search are weak, and you cannot join across systems; MCP tools remain useful for taking actions or fetching freshly updated individual records. ([The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran](../videos/2026-12-05-the-new-job-of-the-data-team-is-providing-context-to-ai-geor.md), 2026-12-05, relevance 3/5)
- Externalizing context as a variable (file system, database) that the model slices and recursively queries lets models with ~500k-token windows handle contexts of millions of tokens, because each sub-call stays 'locally in distribution'. ([Agent Shapes: From Long-Horizon to Open-Ended — Yacine Mahdid, @deeplearningexplained](../videos/2026-12-05-agent-shapes-from-long-horizon-to-open-ended-yacine-mahdid-d.md), 2026-12-05, relevance 3/5)
- Keep the system of record relational in Postgres and use graphs only as a compute step; models write SQL more fluently than Cypher and two-hop 'who do we know' is a recursive CTE. ([From Filesystems to Databases — Joe Zein, Soal Labs](../videos/2026-12-03-from-filesystems-to-databases-joe-zein-soal-labs.md), 2026-12-03, relevance 3/5)
- Entity resolution uses explicit match thresholds: above 0.95 auto-merges with spot checks, 0.5-0.95 goes to a human, below 0.5 stays separate, and every merge is logged and reversible. ([From Filesystems to Databases — Joe Zein, Soal Labs](../videos/2026-12-03-from-filesystems-to-databases-joe-zein-soal-labs.md), 2026-12-03, relevance 3/5)
- Force structured extraction by passing a Pydantic schema as a JSON-schema tool to Claude, and make provenance mandatory: each field stores source page, confidence and run, enforced with NOT NULL and a foreign key to the document. ([From Filesystems to Databases — Joe Zein, Soal Labs](../videos/2026-12-03-from-filesystems-to-databases-joe-zein-soal-labs.md), 2026-12-03, relevance 3/5)
- Classify files with rules first (extension, folder path, filename, sheet names) and send only leftovers to a cheap model reading one page; around 10 exclusive classes beats 50-100. ([From Filesystems to Databases — Joe Zein, Soal Labs](../videos/2026-12-03-from-filesystems-to-databases-joe-zein-soal-labs.md), 2026-12-03, relevance 3/5)
- Structure the pipeline so every stage tries the cheapest deterministic method first and only escalates leftovers to a model; crawl and dedupe use zero model calls. ([From Filesystems to Databases — Joe Zein, Soal Labs](../videos/2026-12-03-from-filesystems-to-databases-joe-zein-soal-labs.md), 2026-12-03, relevance 3/5)
- Maintain a machine-readable primitives catalog (YAML grouped by surfaces, auth, assistant, runtime, storage, component library) that links each primitive to its code, docs and ADRs, so planning agents can find what exists, what to extend, combine or delete without crawling a huge codebase. ([Closing the Agentic Loop — Kent C. Dodds](../videos/2026-12-02-closing-the-agentic-loop-kent-c-dodds.md), 2026-12-02, relevance 4/5)
- 'Tournament reranking' groups chunks into cohorts that compete pairwise via thousands of cheap fast calls, promoting winners round by round; it stayed under one second total and gave about 15x speed in their RAG pipeline. ([Your Automation Is Overthinking It — Chibi Vikram & Kevin Bernstein, UiPath](../videos/2026-12-02-your-automation-is-overthinking-it-chibi-vikram-kevin-bernst.md), 2026-12-02, relevance 3/5)
- An eval-driven hill-climbing harness, given existing reranking eval sets, a target LLM score and three Jev APIs, ran 14 hours overnight and raised the score from 0.866 (naive call) to 0.889 by discovering new call strategies. ([Your Automation Is Overthinking It — Chibi Vikram & Kevin Bernstein, UiPath](../videos/2026-12-02-your-automation-is-overthinking-it-chibi-vikram-kevin-bernst.md), 2026-12-02, relevance 3/5)
- Agent accuracy is driven by the semantic context: add human-friendly labels, descriptions and synonyms in LookML, and consider extending an existing explore into an agent-specific explore. ([Publish Looker Conversational Analytics to Gemini for Enterprise](../videos/2026-12-01-publish-looker-conversational-analytics-to-gemini-for-enterp.md), 2026-12-01, relevance 3/5)
- RDFS domain/range lets you infer types from relations (an 'orders' triple implies Customer and Product), and OWL adds transitive, inverse ('orders'/'orderedBy'), functional properties and owl:sameAs to merge entities; relations can themselves carry provenance metadata. ([Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley](../videos/2026-11-29-ontologies-as-guardrails-for-agents-frank-coyle-uc-berkeley.md), 2026-11-29, relevance 3/5)
- Jump-start ontologies by borrowing terms from existing vocabularies (schema.org for orders/customers, FOAF for social networks, SKOS for concept arrangement, PROV-O for provenance with entities, activities and agents); his OntoExplorer tool suggests relevant ontologies from a domain description. ([Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley](../videos/2026-11-29-ontologies-as-guardrails-for-agents-frank-coyle-uc-berkeley.md), 2026-11-29, relevance 3/5)
- Replace the embed, vector DB, retrieve and rerank pipeline with a model call exposed as a SQL function. A DuckDB SELECT scores each resume's probability of matching natural-language criteria and orders by that score; it scanned 117 records in 2.3 s of wall time. ([Autocomplete for Actions: System One from the UI to the DB — Scott Roberts, Workday](../videos/2026-11-28-autocomplete-for-actions-system-one-from-the-ui-to-the-db-sc.md), 2026-11-28, relevance 5/5)
- LLM-generated synthetic enterprise data is too clean for training: it lacks nulls, legacy fields, duplicates, skew and cross-system disagreement, and rarely reaches a scale that forces pagination and aggregation. ([Why would I ever Fine-Tune a Model? - Ariel Shulman, Nvidia](../videos/2026-11-26-why-would-i-ever-fine-tune-a-model-ariel-shulman-nvidia.md), 2026-11-26, relevance 3/5)
- On 25 questions over the anonymized corpus of Stainless, the company Anthropic acquired, raw semantic search scored about 53%. A Claude-built wiki improved as more dreaming tokens were spent, and wiki plus search together beat search alone. ([1,000 Claude Agents Formalized Fermat's Last Theorem — Lance Martin, Anthropic](../videos/2026-11-25-1-000-claude-agents-formalized-fermat-s-last-theorem-lance-m.md), 2026-11-25, relevance 3/5)
- Each saved dataset is exposed to agents as a simple Markdown-like card with description, dependencies (lineage) and schema; the speaker calls lineage a must-have for agents, saying without it they 'hallucinate badly'. ([Data Agents over S3: Build the Missing Semantic Layer for Files - Dmitry Petrov, DataChain](../videos/2026-11-22-data-agents-over-s3-build-the-missing-semantic-layer-for-fil.md), 2026-11-22, relevance 3/5)
- Citing an Anthropic blog post, the speaker says giving agents access to everything (all tables, all dbt files) raised accuracy by less than 1% while greatly increasing time spent, so context should be curated rather than exhaustive. ([Data Agents over S3: Build the Missing Semantic Layer for Files - Dmitry Petrov, DataChain](../videos/2026-11-22-data-agents-over-s3-build-the-missing-semantic-layer-for-fil.md), 2026-11-22, relevance 3/5)
- A GPU-executed, fully local vector database can search around 100,000 paragraphs in about 100 ms. Pairing it with a local Gemma 4 gives fully client-side RAG with no data leaving the device and no per-token cost, which suits medical, legal and finance use cases. ([Web AI at the Edge: Local Vector Search, Gemma 4, & hybrid cloud routing](../videos/2026-11-20-web-ai-at-the-edge-local-vector-search-gemma-4-hybrid-cloud.md), 2026-11-20, relevance 4/5)
- Keep the full task history (every tool call, success/failure, platform event) separate from the prompt, then render prompts per model so compaction/summarization can differ by context length. ([What it takes to set intelligence free — Fabian Hedin, CTO, Lovable](../videos/2026-11-19-what-it-takes-to-set-intelligence-free-fabian-hedin-cto-lova.md), 2026-11-19, relevance 4/5)
- BigQuery Graph lets you define graph relationships over existing BigQuery tables and query connected records with GQL (graph query language); the same facts could be fetched with table joins, but defined relationships make multi-hop queries easier. ([Why everyone is talking about graphs in AI (and when to skip them)](../videos/2026-11-19-why-everyone-is-talking-about-graphs-in-ai-and-when-to-skip.md), 2026-11-19, relevance 4/5)
- Vector RAG can return a matching record that lacks facts the task needs; GraphRAG starts from a relevant record and follows relationships (order→payment, order→customer→refund history summary) to assemble complete context. ([Why everyone is talking about graphs in AI (and when to skip them)](../videos/2026-11-19-why-everyone-is-talking-about-graphs-in-ai-and-when-to-skip.md), 2026-11-19, relevance 4/5)
- Claude Data lets data teams certify queries, and any chart built on a certified query shows a certified badge. The badge acts as a provenance and trust signal on AI-generated visualizations, and live sharing shows up-to-date dashboards to viewers who lack data-source access. ([Five brand new ways to use Claude at work](../videos/2026-11-18-five-brand-new-ways-to-use-claude-at-work.md), 2026-11-18, relevance 4/5)

## Open questions

- Graph layer or relational core: is native graph querying (BigQuery Graph, GraphRAG) worth it when models write SQL more reliably than Cypher or GQL?
- Will an agent-context metadata standard such as Fivetran's AGENTS schema or primitives catalogs converge, including for design systems and component libraries?
- How should provenance and trust signals (certified badges, field-level confidence, reversible merges) be shown consistently in agent UIs?
- Do LLM-call reranking and recursive context externalization replace embedding pipelines at scale, or only for small corpora and offline jobs?
- Where is the right boundary between MCP tools for actions and fresh records, and curated warehouse context for analytics?

## Changelog

_No changes yet._
