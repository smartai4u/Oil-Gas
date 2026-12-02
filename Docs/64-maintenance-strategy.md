---
id: OGA-064
title: Maintenance Strategy
file: 64-maintenance-strategy.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Reliability Engineering Lead
approver: Design Authority
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: N Operations
last_reviewed: 2026-12-01
depends_on: [12-asset-model.md, 19-failure-taxonomy.md, 65-asset-criticality.md]
consumed_by: []
---

# 64. Maintenance Strategy

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-064 |
| Owner | Reliability Engineering Lead |
| Approver | Design Authority |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | [12 Asset Model](./12-asset-model.md), [19 Failure Taxonomy](./19-failure-taxonomy.md), [65 Asset Criticality](./65-asset-criticality.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Maintenance strategy for both the physical assets (how agents support reliability work) and the AI system itself (how agents, prompts, models, knowledge and data are maintained).

## 2. Asset maintenance support

| Strategy | Agent support |
|---|---|
| Run-to-failure (low criticality) | None beyond reporting |
| Preventive | Remind and summarise history |
| Condition-based | Condition alerts → draft work-order request (MNT domain) |
| Predictive | Anomaly and remaining-life estimates (MNT-CMN) |
| RCM / RBI | Use failure taxonomy and criticality |

## 3. AI system maintenance

| Item | Cadence | Activity |
|---|---|---|
| Prompts | Each release | Regression |
| Models | Per upgrade calendar | Model Upgrade Assessment |
| Knowledge | On document change | Re-index, revision check |
| Ontology | Monthly | Quality and bindings |
| Evaluation datasets | Quarterly | Refresh |
| Certifications | Annually or on MAJOR change | Renewal |

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Procedure OP-CDU-07 revised to rev 5; knowledge pipeline re-indexes within 24 h and retires rev 4 chunks so agents cannot cite a superseded revision.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| CMMS integration | SAP PM / Maximo via APIM (MNT domain) | Work orders (draft requests) | — |
| Knowledge refresh | Foundry IQ (Azure AI Search agentic retrieval) | Indexers | GA core; Fabric Ontology knowledge source Preview (API 2026-11-01-preview) |

## 6. Template — copy and complete

```markdown
| Item | Owner | Cadence | Trigger | Activity | Evidence |
|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [12 Asset Model](./12-asset-model.md) | Upstream | Uses or supplies content for this document |
| [19 Failure Taxonomy](./19-failure-taxonomy.md) | Upstream | Failure taxonomy |
| [65 Asset Criticality](./65-asset-criticality.md) | Upstream | Criticality |

## 8. Definition of done

- [ ] AI maintenance calendar adopted
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
