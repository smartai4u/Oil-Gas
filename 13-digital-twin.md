---
id: OGA-013
title: Digital Twin
file: 13-digital-twin.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Digital Twin Architect
approver: Design Authority
gate: G1 (Gate 1 Architecture Approval)
group: B Architecture
last_reviewed: 2026-12-01
depends_on: [12-asset-model.md, 17-knowledge-graph.md, 22-data-architecture.md]
consumed_by: [14-digital-thread.md, 15-architecture-freeze.md, 53-simulation-strategy.md]
---

# 13. Digital Twin

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-013 |
| Owner | Digital Twin Architect |
| Approver | Design Authority |
| Governing gate | Gate 1 Architecture Approval |
| Upstream | [12 Asset Model](./12-asset-model.md), [17 Knowledge Graph](./17-knowledge-graph.md), [22 Data Architecture](./22-data-architecture.md) |
| Downstream | [14 Digital Thread](./14-digital-thread.md), [15 Architecture Freeze](./15-architecture-freeze.md), [53 Simulation Strategy](./53-simulation-strategy.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Defines the operational digital twin used by agents: which assets and processes are represented, how state is kept current, and how simulation is used — and what the twin is **not** (it is not a control system).

## 2. Twin types

| Twin | Purpose | Update | Technology |
|---|---|---|---|
| Asset state twin | Current state of units/equipment | Seconds–minutes | Fabric Eventhouse + ontology bindings |
| Process model twin | First-principles models (RTO, simulator) | Per RTO cycle | Existing RTO/simulation tools (read only) |
| Performance twin | KPIs, envelopes, giveaway | Minutes–hours | Fabric Lakehouse + Power BI |
| Knowledge twin | Procedures, MOC, history | On change | Foundry IQ |

## 3. Twin rules

1. The twin reflects the plant; it never drives it.
2. State freshness SLO-4: ≥ 99% of minutes within 2 min.
3. Every twin value carries source and timestamp so agents can cite it.
4. What-if simulations run on copies, never on live controllers.

## 4. Status of Microsoft twin options

Fabric Real-Time Intelligence (GA) provides streaming state; Fabric IQ ontology (Preview) and Fabric Graph (GA) model relationships; Digital Twin Builder in Fabric RTI exists as a Preview capability — confirm status before committing. Existing Azure Digital Twins deployments can be integrated but are not the target for new build.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Catalyst agent asks the twin: *'WABT trend for HDS-2 reactor R-201 over 90 days with LHSV'*. The performance twin returns values with source ids; the agent fits a deactivation curve and states P50 end-of-run.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Streaming state | Fabric Real-Time Intelligence / Eventhouse | Asset state twin | GA |
| Relationships | Fabric IQ ontology item / Fabric Graph | Twin graph | Ontology Preview (GA planned Q2 2027 per Fabric roadmap); Fabric Graph GA June 2026 |
| Analytics | Power BI | Performance twin views | GA |

## 7. Ontology starter entities used

`ProcessUnit`, `Equipment`, `Tag`, `OperatingEnvelope`, `Catalyst`, `KPI`.

## 8. Template — copy and complete

```markdown
| Twin element | Entity type | Properties | Source | Freshness SLO | Owner | Consumers (agents) |
|---|---|---|---|---|---|---|
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [12 Asset Model](./12-asset-model.md) | Upstream | Uses or supplies content for this document |
| [14 Digital Thread](./14-digital-thread.md) | Downstream | Uses or supplies content for this document |
| [15 Architecture Freeze](./15-architecture-freeze.md) | Downstream | Uses or supplies content for this document |
| [17 Knowledge Graph](./17-knowledge-graph.md) | Upstream | Graph backing |
| [22 Data Architecture](./22-data-architecture.md) | Upstream | Uses or supplies content for this document |
| [53 Simulation Strategy](./53-simulation-strategy.md) | Downstream | Simulation uses twin |

## 10. Definition of done

- [ ] Twin elements for wave-1 units defined
- [ ] Freshness monitored
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
