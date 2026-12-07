---
title: From Filesystems to Databases — Joe Zein, Soal Labs
channel: AI Engineer
url: https://www.youtube.com/watch?v=EQHbmhPT4oY
video_id: EQHbmhPT4oY
published: '2026-12-03'
duration: '26:35'
topics:
- rag
- mcp-tools
- agents
- agent-memory
- ux-for-ai
- infra-cost
- evals
relevance: 3
status: active
superseded_by: []
---

# From Filesystems to Databases — Joe Zein, Soal Labs

[![From Filesystems to Databases — Joe Zein, Soal Labs](../assets/thumbs/EQHbmhPT4oY.webp)](https://www.youtube.com/watch?v=EQHbmhPT4oY)

**AI Engineer** · 2026-12-03 · 26:35 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=EQHbmhPT4oY)

## Summary

Joe Zein of Soal Labs, a data and AI consultancy for private capital, explains how they turn 20+ years of messy private equity folders into a Postgres system of record that agents can query. He walks through an eight-stage, cheapest-method-first pipeline (crawl, dedupe, classify, parse, extract, resolve, load, serve) using hashing, MinHash/LSH, PyMuPDF, VLMs, spaCy, GLiNER, Pydantic-schema tool calls, Splink and graph clustering, each stage paired with a human review screen. The takeaway is that models, harnesses, tools and skills are rented and commoditized, so proprietary context exposed through thin, permission-scoped MCP tools with reviewed writes is the real differentiator.

## Key insights

- Structure the pipeline so every stage tries the cheapest deterministic method first and only escalates leftovers to a model; crawl and dedupe use zero model calls.
  - _Relies on:_ libmagic for file type detection; hashlib SHA-256 exact dedupe catches 25-35% of files; MinHash on 5-word shingles + LSH catches another 25-40% near-duplicate old versions; near-duplicates go to review, not deletion _(as of 2026-12-03)_
- Classify files with rules first (extension, folder path, filename, sheet names) and send only leftovers to a cheap model reading one page; around 10 exclusive classes beats 50-100.
  - _Relies on:_ Haiku 5.5 cited as example cheap classifier; classes defined with the fund team _(as of 2026-12-03)_
- Force structured extraction by passing a Pydantic schema as a JSON-schema tool to Claude, and make provenance mandatory: each field stores source page, confidence and run, enforced with NOT NULL and a foreign key to the document.
  - _Relies on:_ Pydantic schema handed as tool to Claude; spaCy and GLiNER run before the LLM; LangChain recursive splitter ~4,000 characters with 10% overlap _(as of 2026-12-03)_
- Entity resolution uses explicit match thresholds: above 0.95 auto-merges with spot checks, 0.5-0.95 goes to a human, below 0.5 stays separate, and every merge is logged and reversible.
  - _Relies on:_ Splink (UK Ministry of Justice) Fellegi-Sunter style model with EM; co-occurrence Jaccard via NetworkX; Leiden splits oversized clusters; pg_trgm and pgvector for blocking _(as of 2026-12-03)_
- Keep the system of record relational in Postgres and use graphs only as a compute step; models write SQL more fluently than Cypher and two-hop 'who do we know' is a recursive CTE.
  - _Relies on:_ Postgres with transactions and row-level security; NetworkX / igraph for projected graph computation _(as of 2026-12-03)_
- Expose data via a few domain MCP servers split along permission boundaries, each tool being one typed SQL query (e.g. company ID + two-hop limit) returning small rows; reads go direct, writes become proposals in a review screen.
  - _Relies on:_ official MCP Python SDK; servers: deals, people, portfolio, documents; skills: deal screen, IC prep, LP update, covenant watch _(as of 2026-12-03)_
- All writes pass through a confidence router (auto-accept with sampling, human middle band, re-extract low band) because a tool that is right 70% of the time gets 0% use, so review is part of the product.
  - _Relies on:_ batch APIs trade hours of latency for up to half the price _(as of 2026-12-03)_

## Tools, models & APIs mentioned

- **PostgreSQL** (product)
- **Model Context Protocol Python SDK** (sdk)
- **Claude** (model)
- **Claude Haiku** 5.5 (model)
- **Claude Code** (product)
- **Qwen** (model)
- **PyMuPDF** (framework)
- **pdfplumber** (framework)
- **SmolVLM** (model)
- **Tesseract** (other)
- **PaddleOCR** (framework)
- **openpyxl** (framework)
- **LangChain** (framework)
- **spaCy** (framework)
- **GLiNER** (model)
- **Pydantic** (framework)
- **REBEL** (model)
- **Splink** (framework)
- **DuckDB** (product)
- **NetworkX** (framework)
- **igraph** (framework)
- **RapidFuzz** (framework)
- **pgvector** (other)
- **pg_trgm** (other)
- **datasketch** (framework)
- **libpostal** (framework)

## How this applies to AX / design systems

The 'reads direct, writes as proposals into a review screen' plus three-band confidence router is a concrete spec for agent approval UI components: a proposal card showing confidence, source page citation and accept/edit/reject, with reversible merge history. Every pipeline stage having one review screen (duplicates, classes, fields, merges) suggests a reusable review-queue pattern in an AI component library. For developer portals, the advice to design MCP tools as small typed queries split by permission boundary is a good template for documenting tool menus and their scopes.

_Relevance 3/5: Mostly a data-engineering talk, but its scoped MCP tool design, confidence-routed human review and reviewed-write patterns are directly useful background for agentic UX and approval UI._

## Best moments

- [1:38](https://www.youtube.com/watch?v=EQHbmhPT4oY&t=98s): Stack argument: harness, model, tools, skills are rented; context is the moat
- [11:14](https://www.youtube.com/watch?v=EQHbmhPT4oY&t=674s): Eight-stage pipeline overview with per-stage human review screen
- [17:13](https://www.youtube.com/watch?v=EQHbmhPT4oY&t=1033s): Pydantic schema as forced tool call with mandatory provenance
- [21:20](https://www.youtube.com/watch?v=EQHbmhPT4oY&t=1280s): Explicit match thresholds and reversible merges
- [23:26](https://www.youtube.com/watch?v=EQHbmhPT4oY&t=1406s): Scoped MCP servers, typed SQL tools, reviewed writes and confidence router
