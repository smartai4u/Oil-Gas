---
id: OGA-009
title: Architecture
file: 09-architecture.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead Solution Architect
approver: Architecture Review Board
gate: G1 (Gate 1 Architecture Approval)
group: B Architecture
last_reviewed: 2026-12-01
depends_on: [02-intent.md, 04-requirements.md, 69-non-functional-requirements.md]
consumed_by: [10-system-context.md, 15-architecture-freeze.md, 22-data-architecture.md, 31-memory-architecture.md, 48-model-catalog.md, 54-security.md, 61-observability.md, 63-deployment.md, 72-drr.md]
---

# 09. Architecture

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-009 |
| Owner | Lead Solution Architect |
| Approver | Architecture Review Board |
| Governing gate | Gate 1 Architecture Approval |
| Upstream | [02 Intent](./02-intent.md), [04 Requirements](./04-requirements.md), [69 Non-Functional Requirements](./69-non-functional-requirements.md) |
| Downstream | [10 System Context](./10-system-context.md), [15 Architecture Freeze](./15-architecture-freeze.md), [22 Data Architecture](./22-data-architecture.md), [31 Memory Architecture](./31-memory-architecture.md), [48 Model Catalog](./48-model-catalog.md), [54 Security](./54-security.md), [61 Observability](./61-observability.md), [63 Deployment](./63-deployment.md), [72 Decision Record Register (DRR)](./72-drr.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

This is the solution architecture for the agentic AI platform: layers, components, patterns, deployment topology and the key decisions behind them. It is the anchor for detailed views in [10](./10-system-context.md) to [14](./14-digital-thread.md) and is frozen through [15](./15-architecture-freeze.md).

## 2. Architecture principles

| Id | Principle | Implication |
|---|---|---|
| AP-1 | Read-only to OT | Agents read replicas in Fabric or historian REST; no write path to Level 0–2 (Purdue) |
| AP-2 | Autonomy cap L2 | Write tools are R2 draft/request only; no R3 execute tools |
| AP-3 | One supervisor per subdomain | A2A endpoint = supervisor; specialists private |
| AP-4 | Tools via gateway | All MCP servers behind Azure API Management with JWT validation and audit |
| AP-5 | Evidence-first | Every claim carries an evidence id |
| AP-6 | Identity per agent | Each agent has its own Entra Agent ID and least-privilege scopes |
| AP-7 | Durable workflows | Checkpointed workflows with timeouts |
| AP-8 | Preview containment | Preview features at L0–L1 behind flags with GA fallback |
| AP-9 | Observable by default | OpenTelemetry traces for every hop |
| AP-10 | Lowest sufficient complexity | Choose the simplest orchestration pattern that meets the need |

## 3. Logical layers

| Layer | Components | Microsoft technology |
|---|---|---|
| Experience | Teams app, M365 Copilot agent, adaptive cards, Power BI | Copilot Studio, Teams, Power BI |
| Orchestration | Supervisor workflows, HITL, checkpoints | Microsoft Agent Framework 1.0 on Foundry Agent Service / Container Apps |
| Agents | 8 RO agents (97 enterprise) | Foundry Agent Service, Agent Framework |
| Collaboration | A2A between supervisors; events | Agent Framework A2A (Preview), Event Hubs |
| Tools | MCP servers | Azure API Management MCP, Fabric RTI MCP (Preview), Foundry IQ |
| Knowledge | Procedures, specs, philosophy, vendor docs; ontology | Foundry IQ (Azure AI Search), Fabric IQ ontology (Preview), Fabric Graph |
| Data | Historian, LIMS, alarms, shift log replicas | Azure IoT Operations, Event Hubs, Fabric OneLake/Eventhouse |
| Models | LLMs and SLMs | Microsoft Foundry model catalog |
| Trust & security | Identity, content safety, DLP, threat protection | Entra Agent ID, Content Safety, Purview, Defender, Sentinel |
| Operations | Telemetry, registry, evaluation | Azure Monitor/App Insights, Agent 365, Foundry evaluations |

## 4. Component view

```mermaid
flowchart TB
  subgraph EXP[Experience]
    TEAMS[Teams / M365 Copilot]
  end
  subgraph ORCH[Foundry Agent Service + Agent Framework]
    SUP[RO Supervisor workflow]
    SPEC[7 specialist agents]
  end
  subgraph TOOLS[Azure API Management MCP gateway]
    H[historian] & L[lims] & A[apc-rto] & B[blend] & AL[alarms] & S[shiftlog]
  end
  RTI[Fabric RTI MCP - Preview]
  KN[Foundry IQ knowledge bases]
  subgraph DATA[Fabric OneLake / Eventhouse]
    REP[OT replicas]
  end
  AIO[Azure IoT Operations at site edge] --> EH[Event Hubs] --> REP
  TEAMS --> SUP --> SPEC --> TOOLS --> REP
  SPEC --> RTI --> REP
  SPEC --> KN
  SUP -->|approval cards| TEAMS
  ORCH --> OBS[App Insights + Agent 365]
```

## 5. Deployment topology

- **Site edge:** Azure IoT Operations (Arc-enabled Kubernetes) in the plant DMZ (Purdue Level 3.5) reading OPC UA / historian; outbound only.
- **Cloud region:** customer-selected Azure region (decision D-10); hub-and-spoke network, private endpoints for Foundry, AI Search, Fabric, Key Vault, Cosmos DB.
- **Environments:** dev, test, pre-prod, prod in separate subscriptions; prod data never in dev (see [63](./63-deployment.md)).

## 6. Key architecture decisions

| ADR | Decision | Status |
|---|---|---|
| ADR-001 | Agent Framework workflows for supervisor orchestration | Accepted |
| ADR-002 | APIM as the single MCP gateway | Accepted |
| ADR-003 | Read-only OT data via Fabric replicas | Accepted |
| ADR-004 | A2A GA fallback = event + Teams notice (OI-20) | Proposed |
| ADR-005 | Checkpoint store and timers in Cosmos DB (OI-22) | Proposed |
| ADR-006 | Ontology on Fabric IQ when GA; interim Fabric Graph (OI-18) | Proposed |

Full register: [72 DRR](./72-drr.md).

## 7. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

**End-to-end trace for UC-01:** Event Hubs `processDeviation` → Fabric Activator rule → Supervisor workflow starts (checkpoint 1) → concurrent calls to RO-RTO and RO-APC → each calls APIM MCP tools (JWT with its Entra Agent ID) → Foundry IQ retrieves procedure OP-CDU-07 → Supervisor merges → Content Safety + groundedness check → adaptive card to superintendent → trace id visible in Application Insights and Agent 365.

## 8. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Agent hosting | Microsoft Foundry + Foundry Agent Service | Agent hosting, model deployment, evaluations, tracing | GA (hosted agents: confirm status per region) |
| Agent and workflow SDK | Microsoft Agent Framework 1.0 (.NET, Python) | Agent and workflow SDK: orchestrations, checkpoints, HITL, middleware, MCP client | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |
| Cross-domain agent-to-agent tasks | A2A protocol support in Agent Framework | Cross-domain agent-to-agent tasks | Programme treats as Preview until verified (finding OI-20); L0-L1 only |
| Operator and engineer channels | Microsoft Copilot Studio / Microsoft 365 Copilot / Teams | Operator and engineer channels, adaptive-card approvals | GA |
| Knowledge bases | Foundry IQ (Azure AI Search agentic retrieval) | Knowledge bases, hybrid + semantic retrieval with citations | GA core; Fabric Ontology knowledge source Preview (API 2026-11-01-preview) |
| Analytical and real-time data platform | Microsoft Fabric (OneLake, Lakehouse, Eventhouse, Real-Time Intelligence) | Analytical and real-time data platform | GA |
| Business ontology | Fabric IQ ontology item / Fabric Graph | Business ontology, graph, data bindings | Ontology Preview (GA planned Q2 2027 per Fabric roadmap); Fabric Graph GA June 2026 |
| Edge MQTT broker and OT data connectivity (OPC UA) | Azure IoT Operations | Edge MQTT broker and OT data connectivity (OPC UA) | GA |
| Event backbone (Kafka endpoint) | Azure Event Hubs | Event backbone (Kafka endpoint) | GA |
| Expose REST APIs as MCP servers; JWT | Azure API Management (MCP gateway) | Expose REST APIs as MCP servers; JWT, rate limit, audit policies | GA |
| Agent identities | Microsoft Entra ID + Entra Agent ID | Agent identities, blueprints, sponsors, Conditional Access | GA |
| Agent registry | Microsoft Agent 365 | Agent registry, observability, governance control plane | GA since 1 May 2026; several risk features Preview |
| Data governance | Microsoft Purview (DSPM for AI, DLP, audit, Data Map, Unified Catalog) | Data governance, lineage, AI interaction audit | GA (features vary) |
| Threat detection and SOC | Microsoft Defender for Cloud (AI threat protection) + Microsoft Sentinel | Threat detection and SOC | GA |
| Prompt-injection and content filters | Azure AI Content Safety (Prompt Shields, groundedness detection) | Prompt-injection and content filters | GA (groundedness detection: confirm) |
| Traces | Azure Monitor / Application Insights (OpenTelemetry) | Traces, metrics, logs, SLOs | GA |
| Runtime | Azure Container Apps / AKS, Azure Key Vault, Azure Cosmos DB | Runtime, secrets, state and checkpoint store | GA |
| Repository | GitHub (Actions, Advanced Security) + Azure DevOps | Repository, CI/CD, code and secret scanning | GA |

## 9. Agent contract touchpoints

Each agent is deployed as a Foundry agent (or Agent Framework hosted container) with its contract ([26](./26-agent-contracts.md)), Entra Agent ID, tool allow-list from [41](./41-tool-catalog.md) and prompts from [45](./45-prompts.md).

## 10. Template — copy and complete

```markdown
## Context and drivers
## Principles (AP-n)
## Logical layers table
## Component diagram (mermaid)
## Deployment topology
## Quality attribute scenarios (link 69)
## ADR summary (link 72)
## Risks and open items
```

## 11. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [02 Intent](./02-intent.md) | Upstream | Uses or supplies content for this document |
| [04 Requirements](./04-requirements.md) | Upstream | Uses or supplies content for this document |
| [10 System Context](./10-system-context.md) | Downstream | Uses or supplies content for this document |
| [15 Architecture Freeze](./15-architecture-freeze.md) | Downstream | Uses or supplies content for this document |
| [22 Data Architecture](./22-data-architecture.md) | Downstream | Data architecture |
| [31 Memory Architecture](./31-memory-architecture.md) | Downstream | Uses or supplies content for this document |
| [48 Model Catalog](./48-model-catalog.md) | Downstream | Uses or supplies content for this document |
| [54 Security](./54-security.md) | Downstream | Security architecture |
| [61 Observability](./61-observability.md) | Downstream | Uses or supplies content for this document |
| [63 Deployment](./63-deployment.md) | Downstream | Uses or supplies content for this document |
| [69 Non-Functional Requirements](./69-non-functional-requirements.md) | Upstream | Uses or supplies content for this document |
| [72 Decision Record Register (DRR)](./72-drr.md) | Downstream | ADRs |

## 12. Definition of done

- [ ] Every layer mapped to Microsoft service with status
- [ ] Preview items have a fallback ADR
- [ ] Architecture reviewed against NFRs in 69
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 13. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
