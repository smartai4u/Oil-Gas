---
id: OGA-022
title: Data Architecture
file: 22-data-architecture.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Data Architect
approver: Design Authority
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: D Data
last_reviewed: 2026-12-01
depends_on: [09-architecture.md, 10-system-context.md]
consumed_by: [13-digital-twin.md, 17-knowledge-graph.md, 23-data-contracts.md, 24-data-lineage.md, 31-memory-architecture.md, 44-grounding-strategy.md, 52-synthetic-data-strategy.md]
---

# 22. Data Architecture

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-022 |
| Owner | Data Architect |
| Approver | Design Authority |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | [09 Architecture](./09-architecture.md), [10 System Context](./10-system-context.md) |
| Downstream | [13 Digital Twin](./13-digital-twin.md), [17 Knowledge Graph](./17-knowledge-graph.md), [23 Data Contracts](./23-data-contracts.md), [24 Data Lineage](./24-data-lineage.md), [31 Memory Architecture](./31-memory-architecture.md), [44 Grounding Strategy](./44-grounding-strategy.md), [52 Synthetic Data Strategy](./52-synthetic-data-strategy.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Defines how operational data flows from site systems to agents: ingestion, storage layers, real-time paths, and access patterns — always read-only from OT.

## 2. Data flow

```text
Site OT (historian, LIMS, alarms, shift log)
  → Azure IoT Operations / connectors (DMZ, outbound only)
  → Event Hubs (Kafka) → Fabric Eventhouse (real-time, KQL)
  → Fabric Lakehouse: Bronze (raw) → Silver (cleaned, conformed) → Gold (KPIs, features)
  → Agents via APIM MCP tools, Fabric RTI MCP (Preview), Foundry IQ
```

## 3. Data products

| Data product | Layer | Latency | Owner | Consumers |
|---|---|---|---|---|
| Process time series | Eventhouse | < 2 min | Process Data Owner | RO-SUP, RTO, ENU, CAT |
| Lab results | Silver | < 15 min after authorisation | Laboratory Manager | RO-SGM, RO-CAT |
| Alarm events | Eventhouse | < 2 min | Control Systems Lead | RO-ALM, RO-SHO |
| Shift log | Silver | < 5 min | Operations Manager | RO-SHO |
| Blend orders | Silver | < 15 min | Blending Manager | RO-SGM |
| Asset master | Gold dim | Daily | Asset Information Lead | All |
| KPIs | Gold | Hourly/daily | Business Sponsor | Dashboards |

## 4. Data classification

Process data: Confidential–Operational. Shift log: Confidential (may contain names). Trading/customer: Restricted, excluded from RO.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

LIMS authorises sample S-88412 at 10:14; the Silver table updates at 10:19; `labResultAuthorised` triggers RO-SGM, which reads via `lims.get_results` (APIM) — not directly from Lakehouse — so the gateway enforces identity and audit.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Edge | Azure IoT Operations | OPC UA, MQTT | GA |
| Streaming | Azure Event Hubs | Ingest | GA |
| Platform | Microsoft Fabric (OneLake, Lakehouse, Eventhouse, Real-Time Intelligence) | Medallion and real time | GA |
| Governance | Microsoft Purview (DSPM for AI, DLP, audit, Data Map, Unified Catalog) | Classification, lineage | GA (features vary) |

## 7. Ontology starter entities used

`Tag`, `LabResult`, `Alarm`, `ShiftLogEntry`, `BlendOrder`.

## 8. Template — copy and complete

```markdown
| Data product | Source | Ingestion | Layer | Latency SLO | Classification | Owner | Contract | Consumers |
|---|---|---|---|---|---|---|---|---|
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [09 Architecture](./09-architecture.md) | Upstream | Uses or supplies content for this document |
| [10 System Context](./10-system-context.md) | Upstream | Uses or supplies content for this document |
| [13 Digital Twin](./13-digital-twin.md) | Downstream | Uses or supplies content for this document |
| [17 Knowledge Graph](./17-knowledge-graph.md) | Downstream | Uses or supplies content for this document |
| [23 Data Contracts](./23-data-contracts.md) | Downstream | Contracts |
| [24 Data Lineage](./24-data-lineage.md) | Downstream | Lineage |
| [31 Memory Architecture](./31-memory-architecture.md) | Downstream | Memory stores |
| [44 Grounding Strategy](./44-grounding-strategy.md) | Downstream | Uses or supplies content for this document |
| [52 Synthetic Data Strategy](./52-synthetic-data-strategy.md) | Downstream | Uses or supplies content for this document |

## 10. Definition of done

- [ ] Each data product has owner, contract, SLO, classification
- [ ] No path from agents to OT write
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
