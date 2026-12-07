---
title: The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran
channel: AI Engineer
url: https://www.youtube.com/watch?v=jluFLznjXSo
video_id: jluFLznjXSo
published: '2026-12-05'
duration: '27:22'
topics:
- agents
- rag
- mcp-tools
- agent-memory
- evals
- startups-product
- infra-cost
- coding-agents
- ux-for-ai
relevance: 3
status: active
superseded_by: []
---

# The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran

[![The New Job of the Data Team Is Providing Context to AI — George Fraser, Fivetran](../assets/thumbs/jluFLznjXSo.webp)](https://www.youtube.com/watch?v=jluFLznjXSo)

**AI Engineer** · 2026-12-05 · 27:22 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=jluFLznjXSo)

## Summary

George Fraser (Fivetran, now merged with dbt Labs) argues that the data team's new job is providing context to AI agents by reusing the existing warehouse and dbt models rather than wiring agents to source systems via a web of MCP connectors. He proposes a simple 'agents' schema standard (a root table of markdown blobs describing tables, columns and joins) as a database map, uses built-in warehouse vector indexes for unstructured data, and demos an F1 analyst agent in Gemini over BigQuery that runs hybrid structured/vector queries. The takeaway: agents plus a well-modeled database with in-database metadata beats bespoke context catalogs, and works better as models get smarter.

## Key insights

- Connecting an analytics agent directly to many source systems via MCP servers (the 'MCP web') fails in practice because source data is messy, query languages like SOQL, JQL or Slack search are weak, and you cannot join across systems; MCP tools remain useful for taking actions or fetching freshly updated individual records.
  - _Relies on:_ Salesforce SOQL, Jira JQL and Slack MCP search cited as poor query surfaces _(as of 2026-12-05)_
- Ramp, Stripe (Kai), DoorDash (Vera), OpenAI and Anthropic have built in-house data agents that connect to the same modeled warehouse used for BI rather than to raw systems of record.
  - _Relies on:_ Ramp uses dbt + Snowflake; Stripe agent named Kai; DoorDash agent named Vera _(as of 2026-12-05)_
- Give the agent a map of the database by creating an 'agents' schema containing a 'root' table of markdown blobs that describes the other metadata tables (e.g. tables, columns, joins); the agent's system prompt simply says to read agents.root first, so it picks up schema changes automatically.
  - _Relies on:_ AGENTS schema standard documented at fivetran.com/docs/context-layer/agents-schema; Demo agent schema had 3 tables: tables, joins, columns describing ~30 normalized tables; Fivetran production populates it from Looker model metadata _(as of 2026-12-05)_
- Skip a separate vector database: use the warehouse's built-in vector index (embedding generated incrementally in a dbt model) so agents can write hybrid queries combining a vector search predicate with structured filters like year and session type.
  - _Relies on:_ BigQuery VECTOR_SEARCH function used; dbt model vectorizes F1 glossary and transcripts and creates a vector index _(as of 2026-12-05)_
- Evals for the data agent are simple multiple-choice questions with known answers (10 options, one correct) in Python run in CI to guard against regressions.
  - _Relies on:_ 10-option multiple-choice eval format; runs in CI _(as of 2026-12-05)_
- The full F1 demo pipeline (two Fivetran connectors written by Codex via the connector SDK skill, BigQuery, dbt, Gemini agent) took about 5 hours to build, and in use the agent does reconnaissance queries and asks clarifying questions before writing large multi-join SQL.
  - _Relies on:_ ~5 hours total build time; Fivetran Connector SDK (Python) with a connector SDK skill; Open F1 API as structured source _(as of 2026-12-05)_

## Tools, models & APIs mentioned

- **Fivetran** (product)
- **dbt** (framework)
- **Fivetran Connector SDK** (sdk)
- **BigQuery** (product)
- **Snowflake** (product)
- **Looker** (product)
- **Model Context Protocol** (protocol)
- **Gemini** (model)
- **Claude** (model)
- **ChatGPT** (product)
- **Codex** (product)
- **AGENTS schema** (protocol)
- **AGENTS.md** (other)
- **Open F1 API** (api)

## How this applies to AX / design systems

The 'agents.root' pattern is a direct analogue for developer portals and design systems: a machine-readable root markdown index describing components, tokens and their relationships that agents read first, kept in the same source of truth as the docs. In AX terms, the demo's visible thinking trace, reconnaissance query and clarifying question ('positions gained') are good references for a data-agent UI showing SQL/tool steps and disambiguation before answering. Otherwise it is mostly data-stack background.

_Relevance 3/5: Useful background on how data agents get grounded context and on agents.md-style metadata conventions, but focused on data engineering rather than AX, design systems or developer portal UX._

## Best moments

- [6:26](https://www.youtube.com/watch?v=jluFLznjXSo&t=386s): Why the 'MCP web' approach fails for analytics context
- [11:04](https://www.youtube.com/watch?v=jluFLznjXSo&t=664s): Introduces the agents schema / root table as agents.md for databases
- [19:52](https://www.youtube.com/watch?v=jluFLznjXSo&t=1192s): Hybrid vector + structured query example in BigQuery
- [23:31](https://www.youtube.com/watch?v=jluFLznjXSo&t=1411s): Live demo: thinking trace, recon query and clarifying question
- [26:33](https://www.youtube.com/watch?v=jluFLznjXSo&t=1593s): Closing argument that the data team should own context
