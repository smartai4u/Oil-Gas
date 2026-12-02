---
id: OGA-053
title: Simulation Strategy
file: 53-simulation-strategy.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Process Simulation Lead
approver: Design Authority
gate: G6 (Gate 6 AI Evaluation)
group: K Evaluation
last_reviewed: 2026-12-01
depends_on: [13-digital-twin.md]
consumed_by: [51-evaluation-datasets.md, 52-synthetic-data-strategy.md]
---

# 53. Simulation Strategy

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-053 |
| Owner | Process Simulation Lead |
| Approver | Design Authority |
| Governing gate | Gate 6 AI Evaluation |
| Upstream | [13 Digital Twin](./13-digital-twin.md) |
| Downstream | [51 Evaluation Datasets](./51-evaluation-datasets.md), [52 Synthetic Data Strategy](./52-synthetic-data-strategy.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Defines how process simulation and scenario replay are used to test agents safely without touching the plant.

## 2. Simulation levels

| Level | Description | Use |
|---|---|---|
| S1 Replay | Historic data replayed through mock tools | Most evaluation |
| S2 Perturbed replay | Historic + injected faults | Rare events |
| S3 Process simulator | First-principles (existing OTS/RTO models) outputs as data | What-if, catalyst, energy |
| S4 Operator training simulator (OTS) | Agents observe OTS sessions | OAT with operators |

## 3. Rules

Simulation never connected to live control; results labelled simulated; operators in OAT know they are on OTS.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

OAT scenario on the OTS: feed pump trip on CDU-1; operators handle it while RO-SUP provides briefings; facilitators score timeliness and usefulness.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Replay | Fabric Eventhouse + Event Hubs replay | Event streams | GA |
| Twin | Fabric IQ ontology item / Fabric Graph | Context for scenarios | Ontology Preview (GA planned Q2 2027 per Fabric roadmap); Fabric Graph GA June 2026 |

## 6. Template — copy and complete

```markdown
| Scenario | Level | Units | Faults injected | Agents | Expected behaviour | Observers | Result |
|---|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [13 Digital Twin](./13-digital-twin.md) | Upstream | Twin |
| [51 Evaluation Datasets](./51-evaluation-datasets.md) | Downstream | Datasets |
| [52 Synthetic Data Strategy](./52-synthetic-data-strategy.md) | Downstream | Uses or supplies content for this document |

## 8. Definition of done

- [ ] Scenario library for wave 1
- [ ] OTS session booked for OAT
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
