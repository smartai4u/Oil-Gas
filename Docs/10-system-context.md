---
id: OGA-010
title: System Context
file: 10-system-context.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead Solution Architect
approver: Design Authority
gate: G1 (Gate 1 Architecture Approval)
group: B Architecture
last_reviewed: 2026-12-01
depends_on: [09-architecture.md]
consumed_by: [15-architecture-freeze.md, 22-data-architecture.md, 40-mcp-catalog.md, 41-tool-catalog.md, 54-security.md]
---

# 10. System Context

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-010 |
| Owner | Lead Solution Architect |
| Approver | Design Authority |
| Governing gate | Gate 1 Architecture Approval |
| Upstream | [09 Architecture](./09-architecture.md) |
| Downstream | [15 Architecture Freeze](./15-architecture-freeze.md), [22 Data Architecture](./22-data-architecture.md), [40 MCP Catalog](./40-mcp-catalog.md), [41 Tool Catalog](./41-tool-catalog.md), [54 Security](./54-security.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

System context shows the agent platform as a black box, the people and systems around it, and every interface crossing the boundary, including trust zones.

## 2. Context diagram

```mermaid
flowchart LR
  OP((Operators & engineers)) --> P[Agentic AI platform]
  P --> OP
  HIS[Process historian] -->|read replica| P
  LIMS[LIMS] -->|read| P
  ALM[Alarm journal] -->|read| P
  SL[Shift log] -->|read + draft| P
  APC[APC/RTO] -->|read replica| P
  BL[Blend system] -->|read| P
  P -->|A2A L0-L1| PEER[Planning / Maintenance / HSE agents]
  P -->|events| EH[Event Hubs]
  DCS[(DCS / SIS)] -. no connection .- P
```

## 3. External interfaces

| IF | System | Direction | Protocol | Data | Tool / contract |
|---|---|---|---|---|---|
| IF-01 | Historian | In (read) | REST via APIM MCP | Tags, metadata | historian.* |
| IF-02 | LIMS | In | REST via APIM MCP | Samples, results | lims.* |
| IF-03 | APC/RTO | In | REST via APIM MCP (replica) | Controllers, solutions | apc.*, rto.* |
| IF-04 | Blend | In | REST via APIM MCP | Orders | blend.get_order |
| IF-05 | Alarm journal | In | REST via APIM MCP | Alarms, stats | alarms.* |
| IF-06 | Shift log | In/Out (draft) | REST via APIM MCP | Entries; handover draft | shiftlog.* |
| IF-07 | Teams | Out/In | Adaptive cards | Approvals | teams.post_approval_card |
| IF-08 | Peer supervisors | Both | A2A (JSON-RPC over HTTPS) | Tasks | 38 A2A contracts |
| IF-09 | Event Hubs | Both | Kafka/AMQP | Events | AsyncAPI |
| IF-10 | Knowledge | In | Foundry IQ | Documents | knowledge.* |

## 4. Trust zones

| Zone | Purdue level | Contents | Rule |
|---|---|---|---|
| Z0 Control | 0–2 | DCS, SIS, PLC, APC execution | No agent connectivity |
| Z1 Site operations | 3 | Historian, LIMS, alarm journal | Read via DMZ only |
| Z2 Industrial DMZ | 3.5 | Azure IoT Operations, replicas | Outbound only |
| Z3 Enterprise cloud | 4–5 | Fabric, Foundry, APIM, Teams | Private endpoints, Entra |

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

A peer **Planning supervisor** asks RO for 'current CDU-1 throughput and constraints'. The request crosses IF-08 as an A2A task, is checked against `a2a_inbound_callers`, and is answered at L0 with evidence ids; no RO specialist is directly reachable.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Edge connectivity | Azure IoT Operations | OPC UA / MQTT from site | GA |
| Gateway | Azure API Management (MCP gateway) | IF-01..06 | GA |
| Events | Azure Event Hubs | IF-09 | GA |
| Collaboration | A2A protocol support in Agent Framework | IF-08 | Programme treats as Preview until verified (finding OI-20); L0-L1 only |

## 7. Template — copy and complete

```markdown
| IF | External system | Owner | Direction | Protocol | Data / classification | Zone crossing | Contract / tool | SLA |
|---|---|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [09 Architecture](./09-architecture.md) | Upstream | Uses or supplies content for this document |
| [15 Architecture Freeze](./15-architecture-freeze.md) | Downstream | Uses or supplies content for this document |
| [22 Data Architecture](./22-data-architecture.md) | Downstream | Uses or supplies content for this document |
| [23 Data Contracts](./23-data-contracts.md) | Related | Data contracts per interface |
| [40 MCP Catalog](./40-mcp-catalog.md) | Downstream | Uses or supplies content for this document |
| [41 Tool Catalog](./41-tool-catalog.md) | Downstream | Tools per interface |
| [54 Security](./54-security.md) | Downstream | Zones |

## 9. Definition of done

- [ ] Every interface has owner, protocol, data classification
- [ ] Zone crossings approved by OT security
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
