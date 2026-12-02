---
id: OGA-024
title: Data Lineage
file: 24-data-lineage.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Data Governance Lead
approver: Design Authority
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: D Data
last_reviewed: 2026-12-01
depends_on: [22-data-architecture.md, 23-data-contracts.md]
consumed_by: [14-digital-thread.md]
---

# 24. Data Lineage

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-024 |
| Owner | Data Governance Lead |
| Approver | Design Authority |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | [22 Data Architecture](./22-data-architecture.md), [23 Data Contracts](./23-data-contracts.md) |
| Downstream | [14 Digital Thread](./14-digital-thread.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Data lineage records where every value an agent uses came from and what was derived from it, to support audit, impact analysis and trust.

## 2. Lineage levels

| Level | Scope | Tool |
|---|---|---|
| System | Source → Fabric → agent | Purview Data Map |
| Dataset/column | Bronze → Silver → Gold | Purview + Fabric lineage |
| Runtime evidence | Tag/sample/doc id cited in each answer | Application Insights trace + audit table |

## 3. Impact analysis

Before changing a Silver table, list dependent Gold tables, tools, agents and evaluation datasets from lineage; attach to change request.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

An auditor selects recommendation R-5531 and sees: LabResult S-88412 (LIMS → Bronze → Silver) → tool call `lims.get_results` (trace span) → agent RO-SGM v1.2.0 → approval A-2209.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Lineage | Microsoft Purview (DSPM for AI, DLP, audit, Data Map, Unified Catalog) | System and column lineage | GA (features vary) |
| Runtime lineage | Azure Monitor / Application Insights (OpenTelemetry) | Evidence spans | GA |

## 6. Template — copy and complete

```markdown
| Target | Source(s) | Transformation | Tool/agent consumers | Owner | Last verified |
|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [14 Digital Thread](./14-digital-thread.md) | Downstream | Digital thread |
| [22 Data Architecture](./22-data-architecture.md) | Upstream | Uses or supplies content for this document |
| [23 Data Contracts](./23-data-contracts.md) | Upstream | Uses or supplies content for this document |
| [61 Observability](./61-observability.md) | Related | Traces |

## 8. Definition of done

- [ ] Lineage visible for wave-1 data products
- [ ] Evidence ids resolvable to source
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
