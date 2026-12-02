---
id: OGA-065
title: Asset Criticality
file: 65-asset-criticality.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Reliability Engineering Lead
approver: Design Authority
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: N Operations
last_reviewed: 2026-12-01
depends_on: [12-asset-model.md, 19-failure-taxonomy.md]
consumed_by: [64-maintenance-strategy.md]
---

# 65. Asset Criticality

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-065 |
| Owner | Reliability Engineering Lead |
| Approver | Design Authority |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | [12 Asset Model](./12-asset-model.md), [19 Failure Taxonomy](./19-failure-taxonomy.md) |
| Downstream | [64 Maintenance Strategy](./64-maintenance-strategy.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Defines how asset criticality is assessed and how it influences agent behaviour (priority, escalation, evidence requirements).

## 2. Criticality matrix

| Rank | Consequence of failure | Examples | Agent behaviour |
|---|---|---|---|
| A | Safety/environment or major production loss | Furnace, main air blower, recycle compressor, reflux pump | Immediate escalation; highest evidence standard |
| B | Significant production/quality | Product pumps, exchangers | Prioritised in briefings |
| C | Minor | Utility pumps with spare | Report |
| D | Negligible | Non-process | Ignore unless asked |

## 3. Method

Consequence (safety, environment, production, cost) × likelihood, per site standard; reviewed with reliability engineering; stored in asset master.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Vibration rising on criticality-A recycle compressor K-301 → RO-SUP escalates to superintendent immediately and requests MNT condition check via A2A; the same signal on a C-rank pump appears only in the shift handover.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Asset master | Microsoft Fabric (OneLake, Lakehouse, Eventhouse, Real-Time Intelligence) | Criticality attribute | GA |
| Ontology | Fabric IQ ontology item / Fabric Graph | Equipment.criticality | Ontology Preview (GA planned Q2 2027 per Fabric roadmap); Fabric Graph GA June 2026 |

## 6. Template — copy and complete

```markdown
| Asset | Safety | Environment | Production | Cost | Likelihood | Rank | Reviewed by | Date |
|---|---|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [12 Asset Model](./12-asset-model.md) | Upstream | Asset model |
| [19 Failure Taxonomy](./19-failure-taxonomy.md) | Upstream | Uses or supplies content for this document |
| [64 Maintenance Strategy](./64-maintenance-strategy.md) | Downstream | Maintenance |

## 8. Definition of done

- [ ] Wave-1 assets ranked
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
