---
id: OGA-001
title: Vision
file: 01-vision.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Business Sponsor (VP Refining)
approver: Executive Steering Committee
gate: G0 (Gate 0 Strategy Approval)
group: A Strategy & Business
last_reviewed: 2026-12-01
depends_on: []
consumed_by: [02-intent.md, 03-business-capabilities.md, 05-roadmap.md, 08-kpi-framework.md, 57-governance.md]
---

# 01. Vision

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-001 |
| Owner | Business Sponsor (VP Refining) |
| Approver | Executive Steering Committee |
| Governing gate | Gate 0 Strategy Approval |
| Upstream | None (root document) |
| Downstream | [02 Intent](./02-intent.md), [03 Business Capabilities](./03-business-capabilities.md), [05 Roadmap](./05-roadmap.md), [08 KPI Framework](./08-kpi-framework.md), [57 Governance](./57-governance.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

This document states why the programme exists and what the refinery will look like when agentic AI is working well. It is the root of the repository: every requirement, agent, workflow and release gate must trace back to an outcome stated here (see [73 Capabilities Traceability](./73-capabilities-traceability.md)).

## 2. Scope

In scope: downstream oil & gas, beginning with **Refinery Operations & Process Optimisation (RO)** — crude and conversion units, blending, utilities, alarms, shift work and catalyst management — then expanding to the 11 other downstream subdomains (planning, maintenance, HSE, supply, trading, retail, B2B, petrochemicals, low-carbon fuels, engineering, back office).
Out of scope: closed-loop control of the plant by AI, upstream exploration and production, and any autonomous commercial commitment.

## 3. Vision statement

> *Every refinery decision is made faster, safer and with better evidence, because a governed team of AI agents watches the plant, explains what is happening, drafts the next best action, and hands it to the accountable person — who always decides.*

The vision is **"human-commanded, agent-assisted operations"**: agents inform (L0), recommend (L1) and prepare approved IT-side actions (L2). They never write to the control system, safety instrumented system or any system of record without a named human approval, and L3+ autonomy is not permitted in refinery operations.

## 4. North-star outcomes (2027–2030)

| # | Outcome | Measure (see 08 KPI Framework) | Target | Baseline |
|---|---|---|---|---|
| O1 | Capture margin lost between plan, RTO and actual operation | Margin gap explained and closed, USD/day | Proposed: close an agreed share of explained gap | To be measured in discovery (12 months historian + LIMS) |
| O2 | Reduce product quality giveaway | Giveaway per product (octane, RVP, sulphur, cetane, flash) | Proposed: measurable reduction vs baseline | To be measured |
| O3 | Lower energy intensity and Scope 1 emissions | Energy Intensity Index, t CO2e/t throughput | Proposed: contribute to site decarbonisation plan | Site energy report |
| O4 | Safer, calmer control rooms | Alarm rate per operator per 10 min (ISA-18.2 / EEMUA 191) | Move toward ISA-18.2 manageable rates | Alarm journal |
| O5 | Better shift continuity | Handover completeness and preparation time | Proposed: reduce preparation time, improve completeness | Shift log sample |
| O6 | Trusted AI | Groundedness > 95%, accuracy > 95%, hallucination < 3%, tool success > 99%, workflow success > 98% | Release gate thresholds | Evaluation baseline per agent |

No baseline or financial figure is stated until it is measured; this protects the business case from optimism bias.

## 5. Strategic pillars

| Pillar | What it means | Primary documents |
|---|---|---|
| Safety first | OT boundary, autonomy cap L2, kill switch within 5 minutes | [34 Decision Boundaries](./34-decision-boundaries.md), [47 Trust Model](./47-trust-model.md), [55 AI Security](./55-ai-security.md) |
| Evidence over opinion | Every recommendation cites tags, samples, procedures or knowledge-base ids | [44 Grounding Strategy](./44-grounding-strategy.md), [50 Evaluation](./50-evaluation.md) |
| Semantic backbone | One ontology for assets, streams, products and events shared by people, data and agents | [16 Ontology](./16-ontology.md), [17 Knowledge Graph](./17-knowledge-graph.md) |
| Federated agents | One supervisor per subdomain; specialists behind it; A2A between supervisors | [25 Agent Catalog](./25-agent-catalog.md), [38 A2A Contracts](./38-a2a-contracts.md) |
| Governed by design | Gates G0–G11, controls, certification, evidence and waivers | [57 Governance](./57-governance.md), [71 Release Gates](./71-release-gates.md) |
| Run like a product | SLOs, runbooks, hypercare, continuous evaluation | [61 Observability](./61-observability.md), [62 Runbooks](./62-runbooks.md) |

## 6. Target state in one picture

```mermaid
flowchart LR
  OP[Console operator / engineer<br/>Teams, M365 Copilot] --> SUP[RO Supervisor agent]
  SUP --> RTO[RTO] & APC[APC/RTO Orchestrator] & SGM[Giveaway] & ENU[Energy] & SHO[Shift Handover] & ALM[Alarms] & CAT[Catalyst]
  RTO & APC & SGM & ENU & SHO & ALM & CAT --> MCP[MCP tools via Azure API Management<br/>read-only OT replicas]
  MCP --> DATA[Fabric OneLake / Eventhouse<br/>Historian, LIMS, alarms, shift log]
  SUP --> KG[Ontology + Foundry IQ knowledge]
  SUP -->|A2A, L0-L1| OTHER[Planning, Maintenance, HSE supervisors]
  SUP --> HITL[Human approval in Teams]
  DATA -.->|no writes| OT[(DCS / APC / SIS)]
```

## 7. Industry trends this vision responds to (late 2026)

1. **From copilots to multi-agent systems.** Microsoft Agent Framework reached 1.0 GA in April 2026, unifying Semantic Kernel and AutoGen, with graph workflows, checkpointing and human-in-the-loop.
2. **Agents as governed identities.** Microsoft Entra Agent ID and Microsoft Agent 365 (GA May 2026) make every agent a registered, sponsored, auditable principal.
3. **Semantic layers for agents.** Fabric IQ ontology (Preview) and Foundry IQ knowledge bases ground agents in business meaning, not raw tables.
4. **Open protocols.** MCP for tools and A2A for agent-to-agent collaboration reduce point-to-point integration.
5. **Industrial DataOps at the edge.** Azure IoT Operations and Fabric Real-Time Intelligence bring OT data into the cloud read-only.
6. **Decarbonisation pressure.** Energy and flare optimisation move from monthly reporting to near-real-time decisions.

## 8. Non-goals

- No closed-loop optimisation by an LLM; RTO and APC remain the control-layer optimisers.
- No replacement of console operators, engineers or planners.
- No automated trading, pricing to market, permits or product release.
- No use of customer or trading data inside refinery agents (information barrier).

## 9. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

**Night shift, crude unit CDU-1.** At 02:10 an overhead pressure deviation fires a `processDeviation` event. The RO Supervisor asks the RTO and APC specialists what changed, pulls the last two hours of historian tags and the operating envelope from the knowledge base, and posts a briefing to the shift superintendent in Teams: *"Overhead pressure 0.3 bar above envelope since 01:52; APC controller C-101 PC saturated at high limit; probable cause: reflux drum level controller in manual (shift log 01:47). Recommend: operator review PC-101 mode. Evidence: tags PI-1012, LIC-1105; procedure OP-CDU-07 §4.2."* The superintendent decides; the agent never touches the controller.

## 10. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Agent runtime | Microsoft Foundry + Foundry Agent Service | Hosts the 8 RO agents with managed identity and tracing | GA (hosted agents: confirm status per region) |
| Orchestration | Microsoft Agent Framework 1.0 (.NET, Python) | Supervisor workflows, checkpoints, approvals | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |
| Channel | Microsoft Copilot Studio / Microsoft 365 Copilot / Teams | Operator questions and approval cards | GA |
| Data | Microsoft Fabric (OneLake, Lakehouse, Eventhouse, Real-Time Intelligence) | OneLake replica of historian, LIMS, alarms | GA |
| Governance | Microsoft Agent 365 | Agent registry and observability | GA since 1 May 2026; several risk features Preview |

## 11. Template — copy and complete

```markdown
## Vision statement
<one sentence: who benefits, what changes, what stays human>
## Outcomes
| # | Outcome | Measure | Target | Baseline source |
## Pillars
| Pillar | Meaning | Documents |
## Non-goals
- ...
## Sponsor sign-off
| Name | Role | Date | Decision |
```

## 12. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [02 Intent](./02-intent.md) | Downstream | Uses or supplies content for this document |
| [03 Business Capabilities](./03-business-capabilities.md) | Downstream | Uses or supplies content for this document |
| [05 Roadmap](./05-roadmap.md) | Downstream | Uses or supplies content for this document |
| [08 KPI Framework](./08-kpi-framework.md) | Downstream | Outcomes become KPIs |
| [57 Governance](./57-governance.md) | Downstream | Governance enforces the pillars |
| [73 Capabilities Traceability](./73-capabilities-traceability.md) | Related | Traceability root |

## 13. Definition of done

- [ ] Sponsor has approved the vision statement and outcomes O1–O6
- [ ] Every outcome maps to at least one KPI in 08 and one capability in 03
- [ ] Non-goals reviewed by Process Safety Lead
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 14. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
