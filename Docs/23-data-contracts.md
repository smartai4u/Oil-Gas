---
id: OGA-023
title: Data Contracts
file: 23-data-contracts.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Data Product Owner
approver: Design Authority
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: D Data
last_reviewed: 2026-12-01
depends_on: [22-data-architecture.md]
consumed_by: [24-data-lineage.md, 41-tool-catalog.md]
---

# 23. Data Contracts

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-023 |
| Owner | Data Product Owner |
| Approver | Design Authority |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | [22 Data Architecture](./22-data-architecture.md) |
| Downstream | [24 Data Lineage](./24-data-lineage.md), [41 Tool Catalog](./41-tool-catalog.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Data contracts formalise schema, semantics, quality and SLAs between data producers and agent consumers, using the Open Data Contract Standard (ODCS) YAML format.

## 2. Contract register

| Contract | Producer | Version | Key quality rules | SLA |
|---|---|---|---|---|
| historian-process-data.odcs.yaml | Process Data Owner | 1.0.0 | Tag exists in asset master; quality flag Good ≥ 98% | Freshness < 2 min (99%) |
| lims-results.odcs.yaml | Laboratory | 1.0.0 | Only authorised results; method present | < 15 min |
| alarm-events (proposed) | Control Systems | 0.1 | Priority not null | < 2 min |
| shift-log (proposed) | Operations | 0.1 | Author and time present | < 5 min |
| blend-orders (proposed) | Blending | 0.1 | Recipe sums to 100% | < 15 min |

## 3. ODCS example (excerpt)

```yaml
apiVersion: v3.0.0
kind: DataContract
id: lims-results
version: 1.0.0
status: active
schema:
  - name: lab_result
    properties:
      - {name: sample_id, logicalType: string, required: true}
      - {name: property, logicalType: string, required: true}   # e.g. RON, RVP, S_ppm
      - {name: value, logicalType: number, required: true}
      - {name: method, logicalType: string}                    # e.g. ASTM D2699
      - {name: authorised, logicalType: boolean, required: true}
quality:
  - {rule: authorised = true for consumer views}
slaProperties:
  - {property: latency, value: 15, unit: min}
```

## 4. Breaking-change policy

Breaking change → new major version, 30-day overlap, consumer agents re-evaluated before switch.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

If LIMS starts sending RVP in psi instead of kPa, the contract's unit check fails, the data product is quarantined, and RO-SGM tells the blend engineer *'RVP data failed quality check since 09:00; giveaway check paused'* instead of producing a wrong answer.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Contract validation | Fabric notebooks / Data Activator rules | Quality checks | GA |
| Catalogue | Microsoft Purview (DSPM for AI, DLP, audit, Data Map, Unified Catalog) | Contracts registered with data products | GA (features vary) |

## 7. Template — copy and complete

```yaml
apiVersion: v3.0.0
kind: DataContract
id: <name>
version: <semver>
owner: <team>
schema: [...]
quality: [...]
slaProperties: [...]
consumers: [<agent ids>]
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [22 Data Architecture](./22-data-architecture.md) | Upstream | Uses or supplies content for this document |
| [24 Data Lineage](./24-data-lineage.md) | Downstream | Lineage |
| [41 Tool Catalog](./41-tool-catalog.md) | Downstream | Tools read contracted data |

## 9. Definition of done

- [ ] Wave-1 contracts v1.0 approved
- [ ] Quality checks automated
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
