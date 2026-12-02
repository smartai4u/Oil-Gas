---
id: OGA-019
title: Failure Taxonomy
file: 19-failure-taxonomy.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Reliability Engineering Lead
approver: Design Authority
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: C Semantics & Knowledge
last_reviewed: 2026-12-01
depends_on: [12-asset-model.md, 16-ontology.md]
consumed_by: [20-alarm-philosophy.md, 64-maintenance-strategy.md, 65-asset-criticality.md]
---

# 19. Failure Taxonomy

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-019 |
| Owner | Reliability Engineering Lead |
| Approver | Design Authority |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | [12 Asset Model](./12-asset-model.md), [16 Ontology](./16-ontology.md) |
| Downstream | [20 Alarm Philosophy](./20-alarm-philosophy.md), [64 Maintenance Strategy](./64-maintenance-strategy.md), [65 Asset Criticality](./65-asset-criticality.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Defines how failures are classified (equipment, process, quality and AI failures) so maintenance, RCA and agent evaluation speak one language.

## 2. Equipment failure taxonomy (ISO 14224 based)

| Level | Element | Examples |
|---|---|---|
| Failure mode | What is observed | External leakage, vibration, fail to start, low output |
| Failure mechanism | Physical process | Erosion, corrosion, fatigue, wear, fouling |
| Failure cause | Root cause category | Design, fabrication, operation, maintenance, management |
| Detection method | How found | Condition monitoring, operator observation, inspection |

## 3. Process failure taxonomy

| Code | Category | Example |
|---|---|---|
| PF-01 | Envelope excursion | IOW breach on furnace tube skin temp |
| PF-02 | Quality off-spec / giveaway | Diesel sulphur above 10 ppm or flash giveaway |
| PF-03 | Throughput loss | Flooding in column |
| PF-04 | Energy loss | Excess furnace O2 |
| PF-05 | Control degradation | APC service factor drop |

## 4. AI failure taxonomy

| Code | Failure | Detection | Response |
|---|---|---|---|
| AF-01 | Hallucination / unsupported claim | Groundedness evaluator | Block, regenerate with evidence |
| AF-02 | Wrong routing | Routing evaluator | Fallback to supervisor clarifying question |
| AF-03 | Tool failure / timeout | Tool success metric | Retry with backoff, degrade gracefully |
| AF-04 | Policy violation attempt | Forbidden-tool evaluator, APIM policy | Deny, alert |
| AF-05 | Prompt injection | Prompt Shields | Block, log security incident |
| AF-06 | Stale data | Freshness check | State data age; refuse if > threshold |
| AF-07 | Over-confidence | Calibration check | Lower confidence, request review |
| AF-08 | Workflow stall | Checkpoint timer | Expire, notify owner |

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

A fouled exchanger E-102 is classified: mode *low output (heat transfer)*, mechanism *fouling*, cause *operation (crude slate)*, detection *performance monitoring*. RO-ENU links the extra furnace duty to this failure.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Failure data | CMMS replica in Fabric | Failure records | GA |
| AI failures | Application Insights + Foundry evaluations | AF codes as telemetry dimensions | GA |

## 7. Ontology starter entities used

`FailureMode`, `Equipment`, `WorkOrder`, `Event`.

## 8. Template — copy and complete

```markdown
| Code | Level | Name | Definition | Applies to | Detection | Typical response | Standard ref |
|---|---|---|---|---|---|---|---|
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [12 Asset Model](./12-asset-model.md) | Upstream | Uses or supplies content for this document |
| [16 Ontology](./16-ontology.md) | Upstream | Uses or supplies content for this document |
| [20 Alarm Philosophy](./20-alarm-philosophy.md) | Downstream | Uses or supplies content for this document |
| [62 Runbooks](./62-runbooks.md) | Related | Runbooks per AF code |
| [64 Maintenance Strategy](./64-maintenance-strategy.md) | Downstream | Maintenance uses taxonomy |
| [65 Asset Criticality](./65-asset-criticality.md) | Downstream | Uses or supplies content for this document |

## 10. Definition of done

- [ ] ISO 14224 codes mapped to CMMS codes
- [ ] AF codes used in incident records
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
