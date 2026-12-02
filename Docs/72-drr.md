---
id: OGA-072
title: Decision Record Register (DRR)
file: 72-drr.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Design Authority Chair
approver: Design Authority
gate: G1 (Gate 1 Architecture Approval)
group: P Release
last_reviewed: 2026-12-01
depends_on: [09-architecture.md, 15-architecture-freeze.md]
consumed_by: [15-architecture-freeze.md]
---

# 72. Decision Record Register (DRR)

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-072 |
| Owner | Design Authority Chair |
| Approver | Design Authority |
| Governing gate | Gate 1 Architecture Approval |
| Upstream | [09 Architecture](./09-architecture.md), [15 Architecture Freeze](./15-architecture-freeze.md) |
| Downstream | [15 Architecture Freeze](./15-architecture-freeze.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The Decision Record Register (DRR) lists all architecture decision records (ADRs) with status and links. Each ADR follows the MADR format.

## 2. Register

| ADR | Decision | Status | Driver |
|---|---|---|---|
| ADR-001 | Use Microsoft Agent Framework graph workflows for supervisor orchestration | Accepted | Agent Framework 1.0 GA; checkpoints; HITL |
| ADR-002 | Azure API Management as the single MCP gateway | Accepted | Central JWT, read-only policy, audit |
| ADR-003 | Agents read OT data only from replicas/REST via DMZ | Accepted | Purdue segregation |
| ADR-004 | A2A GA fallback = event + Teams notice; L0–L1 while Preview | Proposed | OI-20 |
| ADR-005 | Checkpoint store and timers in Azure Cosmos DB | Proposed | OI-22 |
| ADR-006 | Ontology on Fabric IQ at GA; interim Fabric Graph | Proposed | OI-18; ontology GA planned Q2 2027 |
| ADR-007 | Foundry IQ for knowledge retrieval | Accepted | Agentic retrieval, citations |
| ADR-008 | Entra Agent ID per agent; Agent 365 registry | Accepted | Identity GA |
| ADR-009 | Correlation standard corr_id + W3C trace context | Proposed | OI-23 |
| ADR-010 | No R3 tools in Refinery Operations | Accepted | Autonomy cap |
| ADR-011 | Prompts as Prompty files with evaluation gates | Accepted | Prompt governance |
| ADR-012 | Specialists reachable only via supervisor | Accepted | P1 |

## 3. ADR template (MADR)

```markdown
# ADR-nnn <title>
- Status: Proposed | Accepted | Superseded by ADR-xxx
- Date:
- Deciders:
## Context and problem
## Decision drivers
## Options considered
## Decision outcome
### Consequences (positive / negative)
## Compliance with principles (AP-n)
## Links (requirements, risks, findings)
```

## 4. ADR-004 (summary)

Context: A2A support treated as Preview. Options: (a) wait for GA, (b) Preview in prod at L0–L1 with waiver, (c) event + Teams fallback. Proposed: (b)+(c) — Preview behind flag at L0–L1, fallback always available. Consequence: cross-domain automation limited until GA.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

ADR-006 consequences: interim Fabric Graph schema mirrors the 40 starter entities so migration to Fabric IQ ontology at GA is a mapping exercise, not a redesign.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| ADR storage | GitHub `/docs/adr` | MADR files | GA |

## 7. Template — copy and complete

```markdown
| ADR | Title | Status | Date | Deciders | Supersedes | Links |
|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [09 Architecture](./09-architecture.md) | Upstream | Architecture |
| [15 Architecture Freeze](./15-architecture-freeze.md) | Upstream | Freeze |

## 9. Definition of done

- [ ] All Proposed ADRs decided before freeze
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
