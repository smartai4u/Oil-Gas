---
id: OGA-011
title: Domain Model
file: 11-domain-model.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Domain Architect
approver: Design Authority
gate: G1 (Gate 1 Architecture Approval)
group: B Architecture
last_reviewed: 2026-12-01
depends_on: [03-business-capabilities.md, 16-ontology.md]
consumed_by: [12-asset-model.md, 15-architecture-freeze.md, 16-ontology.md]
---

# 11. Domain Model

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-011 |
| Owner | Domain Architect |
| Approver | Design Authority |
| Governing gate | Gate 1 Architecture Approval |
| Upstream | [03 Business Capabilities](./03-business-capabilities.md), [16 Ontology](./16-ontology.md) |
| Downstream | [12 Asset Model](./12-asset-model.md), [15 Architecture Freeze](./15-architecture-freeze.md), [16 Ontology](./16-ontology.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The domain model defines the bounded contexts, aggregates and domain events of Refinery Operations, using domain-driven design. It sits between business capabilities and the ontology.

## 2. Bounded contexts

| Context | Responsibility | Owning agent | Key aggregates |
|---|---|---|---|
| Process Monitoring | Deviations, unit performance | RO-SUP | ProcessUnit, Event |
| Optimisation | RTO and APC performance | RO-RTO, RO-APC | APCController, RTOSolution |
| Quality & Blending | Giveaway, blend drafts | RO-SGM | BlendOrder, Batch, LabResult |
| Energy | Utilities balance | RO-ENU | EnergyMeter, EnergyBalance |
| Shift Operations | Handover, logs | RO-SHO | Shift, ShiftLogEntry, Handover |
| Alarm Management | Floods, rationalisation | RO-ALM | Alarm, AlarmDefinition |
| Catalyst | Activity, end-of-run | RO-CAT | Catalyst, Reactor |
| Agent Governance | Approvals, audit | Platform | Recommendation, Approval |

## 3. Context map

- Quality & Blending ⇄ Planning (PLN-PBO): *partnership* via supervisors (overlap OI-21).
- Energy ⇄ Low-Carbon Fuels (LCF-EUO): *customer–supplier*; RO publishes energy facts as events.
- Process Monitoring → Maintenance: *published language* `assetHealthAlert`.
- All contexts → Agent Governance: *conformist* to the approval and audit model.

## 4. Domain events

| Event | Raised by | Payload essentials | Status |
|---|---|---|---|
| processDeviation | Fabric RTI rule | unitId, tag, value, envelope, time | Existing (RO AsyncAPI 1.0.0) |
| alarmFlood | Alarm journal | unitId, count, window | Existing |
| labResultAuthorised | LIMS | sampleId, property, value | Existing |
| shiftChange | Shift log | shiftId, crew | Existing |
| approvalDecision | Teams | approvalId, decision, approver | Existing |
| agentRecommendation | RO-SUP | recId, agents, evidence | Existing |

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Aggregate **BlendOrder** enforces invariant *'a correction draft must keep every property within spec limits after rounding'*; RO-SGM can only create a `BlendCorrectionDraft` child, never modify the order itself.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Model implementation | Fabric Lakehouse tables + Fabric IQ ontology (Preview) | Aggregates as tables, entities in ontology | Preview for ontology |
| Events | Azure Event Hubs + AsyncAPI | Domain events | GA |

## 7. Ontology starter entities used

| Entity | Category | Definition |
|---|---|---|
| Site | Organisation | A refinery or terminal location |
| Area | Organisation | Plant area within a site |
| ProcessUnit | Asset | Operating unit (CDU, VDU, FCC, HDS, Reformer, Alkylation, Utilities) |
| Equipment | Asset | Physical equipment (pump, compressor, heat exchanger, column, furnace, reactor) |
| Instrument | Asset | Measurement or final element |
| Tag | Data | Historian time-series point |
| ControlLoop | Control | Basic control loop (PID) |
| APCController | Control | Multivariable controller |
| OperatingEnvelope | Constraint | Safe/optimal limit for a variable |
| Stream | Material | Material flow between units |
| Crude | Material | Crude oil grade |
| Product | Material | Finished product grade (gasoline, diesel, jet, LPG) |
| ProductSpecification | Constraint | Specification limits for a product |
| Component | Material | Blend component (reformate, alkylate, FCC gasoline, butane) |
| BlendOrder | Transaction | Recipe and batch for blending |
| Batch | Transaction | Product batch in a tank |
| Tank | Asset | Storage tank |
| LabSample | Quality | LIMS sample |
| LabResult | Quality | Analytical result |
| Alarm | Event | DCS alarm occurrence |

## 8. Template — copy and complete

```markdown
| Bounded context | Responsibility | Aggregates | Invariants | Events in | Events out | Owning agent | Upstream/downstream relations |
|---|---|---|---|---|---|---|---|
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [03 Business Capabilities](./03-business-capabilities.md) | Upstream | Uses or supplies content for this document |
| [12 Asset Model](./12-asset-model.md) | Downstream | Uses or supplies content for this document |
| [15 Architecture Freeze](./15-architecture-freeze.md) | Downstream | Uses or supplies content for this document |
| [16 Ontology](./16-ontology.md) | Upstream | Entities formalised in ontology |
| [38 A2A Contracts](./38-a2a-contracts.md) | Related | Context boundaries become A2A boundaries |

## 10. Definition of done

- [ ] Every agent belongs to one bounded context
- [ ] Every event has an AsyncAPI definition or open item
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
