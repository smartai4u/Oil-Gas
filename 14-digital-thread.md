---
id: OGA-014
title: Digital Thread
file: 14-digital-thread.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Enterprise Architect
approver: Design Authority
gate: G1 (Gate 1 Architecture Approval)
group: B Architecture
last_reviewed: 2026-12-01
depends_on: [12-asset-model.md, 13-digital-twin.md, 24-data-lineage.md]
consumed_by: [15-architecture-freeze.md]
---

# 14. Digital Thread

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-014 |
| Owner | Enterprise Architect |
| Approver | Design Authority |
| Governing gate | Gate 1 Architecture Approval |
| Upstream | [12 Asset Model](./12-asset-model.md), [13 Digital Twin](./13-digital-twin.md), [24 Data Lineage](./24-data-lineage.md) |
| Downstream | [15 Architecture Freeze](./15-architecture-freeze.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The digital thread links each lifecycle record — design, MOC, operation, maintenance, quality, agent recommendation and approval — so any decision can be traced back to its evidence and forward to its effect.

## 2. Thread links

| From | Link | To | Evidence key |
|---|---|---|---|
| Engineering design | defines | OperatingEnvelope | doc id + revision |
| MOC | changes | Envelope / Equipment | mocId |
| Tag reading | evidences | Recommendation | tag + timestamp |
| LabResult | evidences | Giveaway record | sampleId |
| Recommendation | decidedBy | Approval | recId → approvalId |
| Approval | results in | Operator action / WorkOrder | approvalId → woId |
| Agent version | produced | Recommendation | agentId@version, promptId@version, model |

## 3. Correlation standard

One business correlation id (`corr_id`) plus W3C trace context propagates through events, A2A tasks and MCP calls (finding OI-23).

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Six months after a blend correction, auditors ask why gasoline batch B-2026-1187 was re-blended. The thread shows: LabResult S-88412 → RO-SGM recommendation R-5531 (agent v1.2.0, prompt p-sgm@1.4) → approval A-2209 by the blend engineer → BlendOrder revision.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Lineage | Microsoft Purview Data Map | Data lineage | GA (features vary) |
| Trace | Azure Monitor / Application Insights | Runtime trace | GA |
| Records | Fabric Lakehouse audit tables (append-only) | Recommendation and approval records | GA |

## 6. Ontology starter entities used

`Recommendation`, `Approval`, `MOC`, `WorkOrder`, `LabResult`, `Agent`.

## 7. Template — copy and complete

```markdown
| Record type | System | Key | Links to | Retention | Owner |
|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [12 Asset Model](./12-asset-model.md) | Upstream | Uses or supplies content for this document |
| [13 Digital Twin](./13-digital-twin.md) | Upstream | Uses or supplies content for this document |
| [15 Architecture Freeze](./15-architecture-freeze.md) | Downstream | Uses or supplies content for this document |
| [24 Data Lineage](./24-data-lineage.md) | Upstream | Data lineage |
| [61 Observability](./61-observability.md) | Related | Traces |

## 9. Definition of done

- [ ] Every agent output links to evidence and approval
- [ ] Retention ≥ site operating log and MOC retention
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
