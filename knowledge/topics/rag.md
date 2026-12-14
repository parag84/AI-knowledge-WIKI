# RAG & retrieval

> Retrieval-augmented generation, embeddings, search, context engineering over documents.

_45 active · 0 stale · synthesis updated 2026-12-14_

## Current best understanding

**For AX and developer portals (Dec 2026):** agents now usually web-search before they web-fetch, even when given a docs URL. That makes docs content a leading indicator of agent-experience quality, and agents change faster than models, so measure against agents. Frontier models are typically 4–8 months stale, so tasks touching APIs, prices or libraries need live retrieval. Retrieval should return query-specific excerpts of about 500 characters rather than whole pages, which is about 16x fewer tokens per Exa. Agent queries average ~12 words with constraints such as dates and versions, so semantic search wins on Exa's ATLAS benchmark: 56% versus 28% for keyword search and 9% closed-book. Provenance is the main UI hook:
- OpenAI's Responses API `file_search` returns `file_citation` annotations, and vLLM's Agentic API is reported to be roughly on par.
- Claude Data shows certified-query badges on charts.
- Extraction pipelines make per-field source, confidence and run mandatory.

**Grounding beats raw access.** Agents over structured data perform best on a curated semantic layer rather than raw tables or many MCP sources:
- Labels, descriptions and synonyms in LookML.
- Verified queries and glossary links: Google QueryData and Knowledge Catalog's context sets and value linking (Dec 2026).
- Lineage-bearing dataset cards and an `agents.root` map table.
- Machine-readable primitive catalogs.

Giving agents everything raised accuracy by less than 1% at much higher cost. MCP tools remain useful for actions and fetching fresh individual records.

**Retrieval mechanics are diversifying beyond embed → vector DB → rerank:**
- Warehouse-native hybrid vector plus structured queries (BigQuery `VECTOR_SEARCH`).
- GraphRAG, or graph as a compute step over Postgres, for multi-hop context.
- Model-as-SQL-function scoring and tournament reranking.
- Hierarchical decision search over large taxonomies.
- Recursive LMs that externalize context to millions of tokens.
- Claude-built wikis combined with search.
- Memory layers with deduplication and conflict resolution (Vertex Memory Bank: ~24 versus ~1,400 tokens).
- Fully local GPU vector search: VectorSearch.js plus Gemma 4 searches ~100k paragraphs in ~100 ms.

The common pattern is cheap deterministic steps first, with models only for leftovers.

## Latest active insights

- The Responses API file_search tool with vector stores provides RAG without client-side chunking or embedding, returning file citation annotations. vLLM Agentic API's default implementation is reported to be roughly on par with OpenAI on retrieval benchmarks. ([Keep the Harness, Own Your Inference — Francisco Javier Arceo, Baseten](../videos/2026-12-13-keep-the-harness-own-your-inference-francisco-javier-arceo-b.md), 2026-12-13, relevance 3/5)
- Knowledge Catalog uses context sets, data facets and automated value linking to map Bigtable tables and BigQuery views to business glossary terms, shown as a context graph on one canvas, to prevent hallucination on domain terms like 'network tokens' or 'soft decline code 05'. ([Conversational Analytics for Bigtable: Live NoSQL triage to action in under 5 minutes](../videos/2026-12-10-conversational-analytics-for-bigtable-live-nosql-triage-to-a.md), 2026-12-10, relevance 3/5)
- QueryData grounds natural-language-to-SQL in verified queries, domain instructions and governed schema facets, generating and executing a single read-only GoogleSQL query in one pass; matching a verified query is used to lock in accuracy on wide-column schemas. ([Conversational Analytics for Bigtable: Live NoSQL triage to action in under 5 minutes](../videos/2026-12-10-conversational-analytics-for-bigtable-live-nosql-triage-to-a.md), 2026-12-10, relevance 3/5)
- A curated knowledge loop gathers docs, specs, business decisions, and lessons from past reviews and outages, and feeds them to every agent. This should get coding agents right the first time more often and cut down on review laps. ([Building a Safe Software Factory — Andrew Finch, Sonar](../videos/2026-12-10-building-a-safe-software-factory-andrew-finch-sonar.md), 2026-12-10, relevance 3/5)
- Return query-specific excerpts rather than whole pages. Processing raw pages costs roughly 16x more tokens than a targeted excerpt: the Nobel lithium-ion example needs about 500 characters versus thousands for the full Wikipedia page. Pinner estimates that 10 searches reading 5 pages each at about 16K of HTML per page comes to roughly 860K tokens. ([What Your AI Doesn't Know: The Latest Trends in Agent Searches — Jeffrey Pinner, Exa](../videos/2026-12-10-what-your-ai-doesn-t-know-the-latest-trends-in-agent-searche.md), 2026-12-10, relevance 3/5)
- On Exa's ATLAS benchmark, which only counts fully correct rows, agents scored about 9% with parametric memory only, about 28% with keyword search, and about 56% with semantic retrieval plus partnered and knowledge-graph data. Exa says the semantic setup also cut cost by about 28%. ([What Your AI Doesn't Know: The Latest Trends in Agent Searches — Jeffrey Pinner, Exa](../videos/2026-12-10-what-your-ai-doesn-t-know-the-latest-trends-in-agent-searche.md), 2026-12-10, relevance 3/5)
- Agents query very differently from humans. Exa's mean agent query is about 12 words and 10% are 17+ words, carrying constraints such as dates, versions and places, while humans type about 3 words. Keyword ranking handles these constrained queries poorly, which is why Exa embeds both pages and queries in one vector space. ([What Your AI Doesn't Know: The Latest Trends in Agent Searches — Jeffrey Pinner, Exa](../videos/2026-12-10-what-your-ai-doesn-t-know-the-latest-trends-in-agent-searche.md), 2026-12-10, relevance 3/5)
- Training data covers a tiny slice of available knowledge. The largest models are trained on about 50T tokens, against about 510T tokens of indexed web and about 3,100T including the deep web. ([What Your AI Doesn't Know: The Latest Trends in Agent Searches — Jeffrey Pinner, Exa](../videos/2026-12-10-what-your-ai-doesn-t-know-the-latest-trends-in-agent-searche.md), 2026-12-10, relevance 3/5)
- Frontier models are typically 4 to 8 months out of date: 2-5 months from training cutoff to launch plus a few months until the next model. Tasks that touch changing libraries, APIs, prices or regulations therefore need live retrieval. ([What Your AI Doesn't Know: The Latest Trends in Agent Searches — Jeffrey Pinner, Exa](../videos/2026-12-10-what-your-ai-doesn-t-know-the-latest-trends-in-agent-searche.md), 2026-12-10, relevance 3/5)
- Agents change faster than models, with agent repos shipping hundreds of changes a week, so measure against agents rather than models. Agents now tend to web-search before web-fetching even when given a docs URL, which makes docs content a leading indicator of AX quality. ([Beyond Pass/Fail: Measuring the Full Agent Experience - Sean Roberts, Netlify](../videos/2026-12-10-beyond-pass-fail-measuring-the-full-agent-experience-sean-ro.md), 2026-12-10, relevance 5/5)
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

## Open questions

- Will managed RAG (OpenAI file_search, vLLM Agentic API) make custom chunking and reranking pipelines unnecessary for docs portals, and how well do their citation annotations map to UI patterns?
- How should developer docs be structured so agents that web-search first find and cite accurate excerpts rather than stale pages?
- Graph layers (BigQuery Graph, Relate, Knowledge Catalog context graphs) or relational SQL plus recursive CTEs: which wins as the agent context substrate?
- Does model-as-function scoring and tournament reranking replace vector retrieval at scale, or only for small candidate sets?
- Can certified or verified badges and provenance signals become a reusable design-system component for trust in AI outputs?

## Changelog

_No changes yet._
