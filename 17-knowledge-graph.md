---
id: OGA-017
title: Knowledge Graph
file: 17-knowledge-graph.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Knowledge Engineering Lead
approver: Design Authority
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: C Semantics & Knowledge
last_reviewed: 2026-12-01
depends_on: [16-ontology.md, 22-data-architecture.md]
consumed_by: [13-digital-twin.md, 44-grounding-strategy.md]
---

# 17. Knowledge Graph

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-017 |
| Owner | Knowledge Engineering Lead |
| Approver | Design Authority |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | [16 Ontology](./16-ontology.md), [22 Data Architecture](./22-data-architecture.md) |
| Downstream | [13 Digital Twin](./13-digital-twin.md), [44 Grounding Strategy](./44-grounding-strategy.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Specifies the knowledge graph: the instance data of the ontology plus document knowledge, how it is populated, queried and governed, and how agents use it.

## 2. Graph layers

| Layer | Content | Source | Store |
|---|---|---|---|
| Asset graph | Sites, units, equipment, tags | CMMS, historian | Fabric Graph / ontology |
| Process graph | Streams, envelopes, specs | Engineering, LIMS | Fabric Graph / ontology |
| Event graph | Alarms, deviations, lab results | Eventhouse | Fabric RTI |
| Document graph | Procedures, MOC, vendor docs (chunks linked to entities) | Document management | Foundry IQ index with entity tags |
| AI graph | Agents, tools, recommendations, approvals | Platform audit | Lakehouse audit tables |

## 3. Population pipeline

1. Master data from CMMS → Lakehouse (daily). 2. Tag metadata from historian (daily). 3. Documents chunked and entity-tagged (on change). 4. Relationships validated by SHACL-style rules. 5. Quality score per entity (completeness, freshness).

## 4. Query patterns for agents

| Pattern | Example query (GQL style) | Agent |
|---|---|---|
| Neighbourhood | MATCH (e:Equipment {tag:'P-101A'})-[:partOf]->(u) RETURN u | RO-SUP |
| Envelope lookup | MATCH (t:Tag {name:'PI-1012'})-[:hasEnvelope]->(w) RETURN w | RO-RTO |
| Spec lookup | MATCH (p:Product {grade:'EU95'})-[:hasSpec]->(s) RETURN s | RO-SGM |
| Impact | MATCH (eq)-[:partOf]->(:ProcessUnit {id:'CDU-1'}) WHERE eq.criticality='A' RETURN eq | RO-SUP |

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

When a vibration alert arrives for P-101A, RO-SUP walks the graph: P-101A → partOf CDU-1 → spare P-101B (standby) → last work order WO-77812 → procedure OP-CDU-12 'Pump changeover'. The briefing cites each node id.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Graph store | Fabric Graph | Instance graph and GQL queries | GA (June 2026) |
| Semantic layer | Fabric IQ ontology item / Fabric Graph | Types and bindings | Ontology Preview (GA planned Q2 2027 per Fabric roadmap); Fabric Graph GA June 2026 |
| Documents | Foundry IQ (Azure AI Search agentic retrieval) | Chunk index with entity tags | GA core; Fabric Ontology knowledge source Preview (API 2026-11-01-preview) |

## 7. Ontology starter entities used

All entities in [16](./16-ontology.md); this graph instantiates them.

## 8. Template — copy and complete

```markdown
| Node/edge type | Source | Load frequency | Key | Quality rule | Steward | Agents using |
|---|---|---|---|---|---|---|
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [13 Digital Twin](./13-digital-twin.md) | Downstream | Uses or supplies content for this document |
| [16 Ontology](./16-ontology.md) | Upstream | Uses or supplies content for this document |
| [22 Data Architecture](./22-data-architecture.md) | Upstream | Data sources |
| [44 Grounding Strategy](./44-grounding-strategy.md) | Downstream | Grounding uses graph |

## 10. Definition of done

- [ ] Wave-1 graph loaded and quality ≥ 95% completeness
- [ ] Query patterns tested
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
