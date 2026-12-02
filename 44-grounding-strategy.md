---
id: OGA-044
title: Grounding Strategy
file: 44-grounding-strategy.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Knowledge Engineering Lead
approver: Design Authority
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: J Grounding, Prompts & Models
last_reviewed: 2026-12-01
depends_on: [16-ontology.md, 17-knowledge-graph.md, 22-data-architecture.md]
consumed_by: [45-prompts.md, 46-reasoning-patterns.md]
---

# 44. Grounding Strategy

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-044 |
| Owner | Knowledge Engineering Lead |
| Approver | Design Authority |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | [16 Ontology](./16-ontology.md), [17 Knowledge Graph](./17-knowledge-graph.md), [22 Data Architecture](./22-data-architecture.md) |
| Downstream | [45 Prompts](./45-prompts.md), [46 Reasoning Patterns](./46-reasoning-patterns.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Grounding strategy defines how agents obtain facts: which sources, in what order, how retrieved, and how evidence is cited and checked.

## 2. Source hierarchy

| Priority | Source | For | Access |
|---|---|---|---|
| 1 | Live operational data (tools) | Current values, events | MCP tools |
| 2 | Ontology / knowledge graph | Relationships, specs, envelopes | Fabric IQ (Preview) / Fabric Graph |
| 3 | Controlled documents | Procedures, philosophy, vendor guidance | Foundry IQ knowledge bases |
| 4 | Episodic memory | Past validated cases | Vector recall |
| 5 | Model knowledge | General engineering | Only with 'general knowledge' label |

## 3. Retrieval design

Hybrid (keyword + vector) with semantic ranking; chunking by procedure section; metadata filters (unit, doc type, revision = current); agentic retrieval (query planning) in Foundry IQ; top-k with citation ids.

## 4. Evidence rules

Every factual claim → evidence id; numbers from tools only; documents must be current revision; data age stated; groundedness evaluator online sampling ≥ 0.90 alert threshold, release > 0.95.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Q: *'What is the max furnace tube skin temperature on H-101?'* Agent retrieves IOW from the envelope KB (doc ENG-IOW-H101 rev 4 §2), current TI values from historian, and answers with both ids; it does not use model memory for the limit.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Knowledge | Foundry IQ (Azure AI Search agentic retrieval) | Knowledge bases, agentic retrieval | GA core; Fabric Ontology knowledge source Preview (API 2026-11-01-preview) |
| Ontology | Fabric IQ ontology item / Fabric Graph | Business semantics | Ontology Preview (GA planned Q2 2027 per Fabric roadmap); Fabric Graph GA June 2026 |
| Checks | Azure AI Content Safety (Prompt Shields, groundedness detection) | Groundedness detection | GA (groundedness detection: confirm) |

## 7. Template — copy and complete

```markdown
| Question type | Primary source | Secondary | Retrieval method | Filters | Citation format | Freshness rule |
|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [16 Ontology](./16-ontology.md) | Upstream | Ontology |
| [17 Knowledge Graph](./17-knowledge-graph.md) | Upstream | Graph |
| [22 Data Architecture](./22-data-architecture.md) | Upstream | Uses or supplies content for this document |
| [45 Prompts](./45-prompts.md) | Downstream | Uses or supplies content for this document |
| [46 Reasoning Patterns](./46-reasoning-patterns.md) | Downstream | Uses or supplies content for this document |
| [50 Evaluation](./50-evaluation.md) | Related | Groundedness |

## 9. Definition of done

- [ ] Knowledge register complete
- [ ] Document revisions controlled
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
