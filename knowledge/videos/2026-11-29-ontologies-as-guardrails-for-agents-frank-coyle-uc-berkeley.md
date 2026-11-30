---
title: Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley
channel: AI Engineer
url: https://www.youtube.com/watch?v=438fSpJ-FjE
video_id: 438fSpJ-FjE
published: '2026-11-29'
duration: '26:37'
topics:
- agents
- mcp-tools
- ai-security
- coding-agents
- rag
relevance: 3
status: active
superseded_by: []
---

# Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley

[![Ontologies as Guardrails for Agents — Frank Coyle, UC Berkeley](../assets/thumbs/438fSpJ-FjE.webp)](https://www.youtube.com/watch?v=438fSpJ-FjE)

**AI Engineer** · 2026-11-29 · 26:37 · relevance 3/5 · [Watch on YouTube](https://www.youtube.com/watch?v=438fSpJ-FjE)

## Summary

Frank Coyle (UC Berkeley) gives a conference talk on combining agentic LLM loops with formal ontologies, framing this as neurosymbolic AI: probabilistic reasoning inside, logical constraints outside. He decomposes the agent tool loop into a data flow so guardrails can sit before and after tool execution (including via Claude Code hooks), then walks a ladder from agreed glossary/taxonomy to ontology (RDFS/OWL), knowledge graph and validation (Pydantic, SHACL, SPARQL, SWRL). The takeaway is to agree on definitions first, borrow terms from existing vocabularies like schema.org, FOAF, SKOS and PROV-O, and use those shared semantics to validate tool inputs and outputs.

## Key insights

- Treat the agent while-loop as a data flow diagram: branch on the stop reason, and when it is tool use, validate the input shape before calling the tool and validate the output semantics after, which gives two explicit guardrail insertion points.
  - _Relies on:_ LLM API responses include a stop reason (e.g. done, out of tokens, tool use) _(as of 2026-11-29)_
- Claude Code exposes lifecycle hooks (session start/end, user prompt submit, permission request, pre-tool use, post-tool use) so guardrails can be attached without modifying agent code; the speaker warns Anthropic changes these over time.
  - _Relies on:_ Claude Code hooks: SessionStart, SessionEnd, UserPromptSubmit, PermissionRequest, PreToolUse, PostToolUse _(as of 2026-11-29)_
- Build semantics as a ladder: agree on a glossary/taxonomy with synonyms first (the 'is a hot dog a sandwich' problem), then an ontology of classes and properties, then a knowledge graph of facts, and only then guardrails enforcing constraints.
- Jump-start ontologies by borrowing terms from existing vocabularies (schema.org for orders/customers, FOAF for social networks, SKOS for concept arrangement, PROV-O for provenance with entities, activities and agents); his OntoExplorer tool suggests relevant ontologies from a domain description.
  - _Relies on:_ OntoExplorer available at codesupreme.ai; PROV-O core: entity, activity, agent _(as of 2026-11-29)_
- RDFS domain/range lets you infer types from relations (an 'orders' triple implies Customer and Product), and OWL adds transitive, inverse ('orders'/'orderedBy'), functional properties and owl:sameAs to merge entities; relations can themselves carry provenance metadata.
  - _Relies on:_ RDFS domain and range; OWL transitive, inverse, functional properties, owl:sameAs _(as of 2026-11-29)_
- Layer validators by question: Pydantic for well-formed data (e.g. regex-constrained refund field), SHACL for shape with min/max counts, SPARQL for whether a claim is true against the graph, SWRL for policy rules; ODRL and PROV-O cover policy and provenance.
  - _Relies on:_ Pydantic; SHACL; SPARQL; SWRL; ODRL; PROV-O _(as of 2026-11-29)_

## Tools, models & APIs mentioned

- **Claude Code hooks** (product)
- **Pydantic** (framework)
- **SHACL** (protocol)
- **SPARQL** (protocol)
- **SWRL** (protocol)
- **RDFS** (protocol)
- **OWL** (protocol)
- **schema.org** (other)
- **FOAF** (other)
- **SKOS** (other)
- **PROV-O** (other)
- **ODRL** (other)
- **OntoExplorer** (product)

## How this applies to AX / design systems

The pre-tool/post-tool guardrail points map directly to approval and validation UI in an AI component library: a tool-call card could show which check ran (shape, semantic, policy) and why a call was blocked. The 'agree on definitions first' ladder applies to design system governance too, e.g. a shared glossary of agent states and tool-call terms before naming tokens and components. For a developer portal, a doc page explaining hook events and validation layers, with provenance shown via PROV-O-style entity/activity/agent fields, would be a concrete experiment.

_Relevance 3/5: Useful background on where guardrails and validation sit in agent loops and on shared vocabularies, but it is backend/semantic-web focused rather than about AX interfaces or design systems._

## Best moments

- [9:47](https://www.youtube.com/watch?v=438fSpJ-FjE&t=587s): Agent loop as data flow with guardrail insertion points and stop_reason handling
- [11:51](https://www.youtube.com/watch?v=438fSpJ-FjE&t=711s): Claude Code hooks as guardrail opportunities
- [14:05](https://www.youtube.com/watch?v=438fSpJ-FjE&t=845s): Hot dog/sandwich framing for agreeing on definitions and the taxonomy-to-guardrail ladder
- [18:42](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1122s): OntoExplorer demo for finding reusable ontologies
- [23:56](https://www.youtube.com/watch?v=438fSpJ-FjE&t=1436s): Pydantic, SHACL, SPARQL, SWRL validation layers
