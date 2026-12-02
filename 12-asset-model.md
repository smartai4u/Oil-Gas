---
id: OGA-012
title: Asset Model
file: 12-asset-model.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Asset Information Lead
approver: Design Authority
gate: G1 (Gate 1 Architecture Approval)
group: B Architecture
last_reviewed: 2026-12-01
depends_on: [11-domain-model.md, 16-ontology.md]
consumed_by: [13-digital-twin.md, 14-digital-thread.md, 15-architecture-freeze.md, 16-ontology.md, 19-failure-taxonomy.md, 64-maintenance-strategy.md, 65-asset-criticality.md]
---

# 12. Asset Model

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-012 |
| Owner | Asset Information Lead |
| Approver | Design Authority |
| Governing gate | Gate 1 Architecture Approval |
| Upstream | [11 Domain Model](./11-domain-model.md), [16 Ontology](./16-ontology.md) |
| Downstream | [13 Digital Twin](./13-digital-twin.md), [14 Digital Thread](./14-digital-thread.md), [15 Architecture Freeze](./15-architecture-freeze.md), [16 Ontology](./16-ontology.md), [19 Failure Taxonomy](./19-failure-taxonomy.md), [64 Maintenance Strategy](./64-maintenance-strategy.md), [65 Asset Criticality](./65-asset-criticality.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The asset model defines how physical assets are identified and structured (hierarchy, classes, tags, criticality) so that agents, maintenance and the digital twin refer to the same thing.

## 2. Asset hierarchy (ISA-95 / ISO 14224 aligned)

```text
Enterprise
 └─ Site (Refinery A)
     └─ Area (Crude & Vacuum)
         └─ ProcessUnit (CDU-1)
             └─ System (Overhead system)
                 └─ Equipment (P-101A pump, E-102 exchanger, V-105 drum)
                     └─ Component / Instrument (PT-1012, LIC-1105)
```

## 3. Identification rules

- Equipment tag = site standard (e.g. `P-101A`); globally unique key = `siteId:tag`.
- Instrument tags follow ISA-5.1.
- Equipment classes and failure modes follow ISO 14224 taxonomy levels 6–9.
- Engineering data exchanged in CFIHOS format where available.
- Every asset has a criticality rank from [65](./65-asset-criticality.md).

## 4. Asset master sources

| Attribute set | System of record | Replica |
|---|---|---|
| Functional location, equipment | CMMS (e.g. SAP PM / IBM Maximo) | Fabric Lakehouse |
| Tags | Historian | Fabric Eventhouse |
| Engineering data | Engineering document management | Foundry IQ index |
| Criticality | Reliability system | Fabric Lakehouse |

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Pump **P-101A** (CDU-1 overhead reflux) → class *Centrifugal pump* (ISO 14224) → criticality A → tags `PI-1012`, `FI-1013`, vibration `VI-101A` → failure modes *seal leak*, *bearing failure*. RO-SUP uses this to say *'reflux pump P-101A (criticality A) vibration rising'* rather than a raw tag name.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Asset master | Microsoft Fabric (OneLake, Lakehouse, Eventhouse, Real-Time Intelligence) | Lakehouse dimension tables | GA |
| Semantic model | Fabric IQ ontology item / Fabric Graph | Equipment entity types and relationships | Ontology Preview (GA planned Q2 2027 per Fabric roadmap); Fabric Graph GA June 2026 |
| Edge mapping | Azure IoT Operations | Asset definitions for OPC UA sources | GA |

## 7. Ontology starter entities used

`Site`, `Area`, `ProcessUnit`, `Equipment`, `Instrument`, `Tag`, `Tank`, `EnergyMeter`, `EmissionSource` (definitions in [16](./16-ontology.md)).

## 8. Template — copy and complete

```markdown
| Asset id | Tag | Name | Class (ISO 14224) | Parent | Unit | Criticality | Source system | Linked tags | Failure modes |
|---|---|---|---|---|---|---|---|---|---|
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [11 Domain Model](./11-domain-model.md) | Upstream | Uses or supplies content for this document |
| [13 Digital Twin](./13-digital-twin.md) | Downstream | Twin built on asset model |
| [14 Digital Thread](./14-digital-thread.md) | Downstream | Uses or supplies content for this document |
| [15 Architecture Freeze](./15-architecture-freeze.md) | Downstream | Uses or supplies content for this document |
| [16 Ontology](./16-ontology.md) | Upstream | Uses or supplies content for this document |
| [19 Failure Taxonomy](./19-failure-taxonomy.md) | Downstream | Failure modes |
| [64 Maintenance Strategy](./64-maintenance-strategy.md) | Downstream | Uses or supplies content for this document |
| [65 Asset Criticality](./65-asset-criticality.md) | Downstream | Criticality |

## 10. Definition of done

- [ ] Hierarchy loaded for wave-1 units
- [ ] Tag-to-asset mapping coverage >= 95% for wave-1 tags
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
