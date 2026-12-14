---
title: 'Conversational Analytics for Bigtable: Live NoSQL triage to action in under
  5 minutes'
channel: Google Cloud Tech
url: https://www.youtube.com/watch?v=pXzSliUZVS8
video_id: pXzSliUZVS8
published: '2026-12-10'
duration: '4:54'
topics:
- agents
- mcp-tools
- ux-for-ai
- rag
- infra-cost
- ai-security
- agent-memory
relevance: 3
status: active
superseded_by: []
---

# Conversational Analytics for Bigtable: Live NoSQL triage to action in under 5 minutes

[![Conversational Analytics for Bigtable: Live NoSQL triage to action in under 5 minutes](../assets/thumbs/pXzSliUZVS8.webp)](https://www.youtube.com/watch?v=pXzSliUZVS8)

**Google Cloud Tech** · 2026-12-10 · 4:54 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=pXzSliUZVS8)

## Summary

A Google Cloud Tech product walkthrough of Conversational Analytics for Bigtable, framed around an on-call payments lead triaging a UK checkout decline spike at a fictional payments company. The demo shows natural-language questions turned into verified, read-only GoogleSQL with auto-generated charts, grounding via Knowledge Catalog context sets, cost reduction via continuous materialized views, and an external agent using a managed Bigtable MCP server to recommend and then apply a routing fix. The main takeaway is that grounded NL-to-SQL (verified queries, glossary linking, pre-aggregated views) plus read-only execution and compute isolation lets agents safely move from insight to action on live operational data.

## Key insights

- QueryData grounds natural-language-to-SQL in verified queries, domain instructions and governed schema facets, generating and executing a single read-only GoogleSQL query in one pass; matching a verified query is used to lock in accuracy on wide-column schemas.
  - _Relies on:_ QueryData is described as Google Cloud's stateless natural-language-to-SQL engine; Execution is strict read-only with ephemeral token processing; Agent is configured with operational tables, continuous materialized view, domain instructions and verified queries _(as of 2026-12-10)_
- Expanding a 'show thinking' panel reveals the exact verified GoogleSQL being executed in read-only mode, a transparency pattern that lets users audit what the agent ran and trust it cannot mutate production tables.
  - _Relies on:_ 'Show thinking' expander exposes the verified GoogleSQL query; Claim: no prompt can mutate or drop production tables _(as of 2026-12-10)_
- Reading pre-aggregated continuous materialized view counters instead of raw wide-column rows cut per-question context from nearly 150,000 tokens to just over 1,000, a claimed LLM token cost reduction of over 99%.
  - _Relies on:_ ~150,000 tokens per question when streaming raw wide-column rows; ~1,140 tokens (per description) when reading continuous materialized view counters; Over 99% token cost reduction claimed _(as of 2026-12-10)_
- Knowledge Catalog uses context sets, data facets and automated value linking to map Bigtable tables and BigQuery views to business glossary terms, shown as a context graph on one canvas, to prevent hallucination on domain terms like 'network tokens' or 'soft decline code 05'.
  - _Relies on:_ Knowledge Catalog features: Context Sets, Data Facets, Automated Value Linking, context graph; Links operational Bigtable tables and analytical BigQuery views to business glossary _(as of 2026-12-10)_
- Bigtable Data Boost runs conversational analytics and federated BigQuery queries on isolated serverless compute over the storage layer, shielding the primary production cluster from agent-driven load.
  - _Relies on:_ Bigtable Data Boost: isolated serverless compute; Zero-ETL BigQuery federation _(as of 2026-12-10)_
- Any AI agent can connect to Bigtable via a managed remote MCP server; the demo agent shows the active Bigtable MCP connector in a connectors menu, invokes the tool, renders a chart and comparison table, and recommends an action (switch to EMVCo network tokens) that is then applied as a routing rule update in under 4 ms.
  - _Relies on:_ Managed remote MCP server for Bigtable; Routing rule update in under 4 milliseconds; Recommendation: route via EMVCo network tokens; Demo stats: 77.78% approval on regular card numbers vs >96% on network tokens; 83% of failures were soft decline code 05 _(as of 2026-12-10)_

## Tools, models & APIs mentioned

- **Google Cloud Bigtable** (product)
- **Conversational Analytics for Bigtable** (product)
- **QueryData** (api)
- **Knowledge Catalog** (product)
- **BigQuery** (product)
- **Bigtable Data Boost** (product)
- **Bigtable remote MCP server** (protocol)
- **GoogleSQL** (other)

## How this applies to AX / design systems

The demo is a compact reference for an insight-to-action agent flow: NL question, verified query match, inline chart plus table, follow-ups, and a 'show thinking' disclosure that exposes the executed SQL and its read-only status. Parag could model these as AI component library patterns, such as a query/tool-call disclosure component with a 'read-only' or 'verified' trust badge, and a connectors menu showing active MCP connectors. The final step, applying a routing change, notably has no visible approval gate in the narration, which makes a good critique case for designing explicit approval UI before agent-recommended production actions. For developer portals, the verified-queries and glossary-grounding concepts suggest documentation sections explaining how to author grounding context for agents.

_Relevance 3/5: Mostly a data-platform product demo, but its agent UI patterns (show-thinking that exposes the generated query, inline charts, connector menu, insight-to-action flow) are useful reference for AX and AI component design._

## Best moments

- [1:01](https://www.youtube.com/watch?v=pXzSliUZVS8&t=61s): Agent matches a verified query and renders live chart plus table isolating the failing bank
- [1:31](https://www.youtube.com/watch?v=pXzSliUZVS8&t=91s): 'Show thinking' expander reveals the read-only GoogleSQL, a transparency/trust UI pattern
- [2:31](https://www.youtube.com/watch?v=pXzSliUZVS8&t=151s): Knowledge Catalog context graph linking tables to business glossary for grounding
- [3:02](https://www.youtube.com/watch?v=pXzSliUZVS8&t=182s): Token economics: ~150k tokens vs ~1k via continuous materialized views
- [3:34](https://www.youtube.com/watch?v=pXzSliUZVS8&t=214s): External agent with Bigtable MCP connector in a connectors menu recommends and enables an action
