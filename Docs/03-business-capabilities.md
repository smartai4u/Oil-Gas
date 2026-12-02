---
id: OGA-003
title: Business Capabilities
file: 03-business-capabilities.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Enterprise Architect
approver: Design Authority
gate: G0 (Gate 0 Strategy Approval)
group: A Strategy & Business
last_reviewed: 2026-12-01
depends_on: [01-vision.md, 02-intent.md]
consumed_by: [04-requirements.md, 05-roadmap.md, 06-use-cases.md, 07-personas.md, 08-kpi-framework.md, 11-domain-model.md, 25-agent-catalog.md, 73-capabilities-traceability.md]
---

# 03. Business Capabilities

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-003 |
| Owner | Enterprise Architect |
| Approver | Design Authority |
| Governing gate | Gate 0 Strategy Approval |
| Upstream | [01 Vision](./01-vision.md), [02 Intent](./02-intent.md) |
| Downstream | [04 Requirements](./04-requirements.md), [05 Roadmap](./05-roadmap.md), [06 Use Cases](./06-use-cases.md), [07 Personas](./07-personas.md), [08 KPI Framework](./08-kpi-framework.md), [11 Domain Model](./11-domain-model.md), [25 Agent Catalog](./25-agent-catalog.md), [73 Capabilities Traceability](./73-capabilities-traceability.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The business capability map describes **what** the refinery must be able to do, independent of who or what does it. Agents, data products and workflows are mapped to capabilities so investment, ownership and traceability are clear.

## 2. Capability map (Refinery Operations, level 1–2)

| L1 | Capability | L2 capabilities | Realised by agents |
|---|---|---|---|
| C1 | Monitor plant performance | C1.1 Process deviation detection; C1.2 Unit performance monitoring; C1.3 Data quality monitoring | RO-SUP, RO-RTO |
| C2 | Optimise operation | C2.1 RTO gap analysis; C2.2 APC performance monitoring; C2.3 Constraint management advice | RO-RTO, RO-APC |
| C3 | Manage product quality | C3.1 Giveaway detection; C3.2 Blend correction drafting; C3.3 Lab result interpretation | RO-SGM |
| C4 | Manage energy and utilities | C4.1 Energy balance; C4.2 Steam/fuel-gas rebalancing advice; C4.3 Emissions intensity tracking | RO-ENU |
| C5 | Run shifts | C5.1 Shift handover; C5.2 Shift log analysis; C5.3 Operator Q&A | RO-SHO, RO-SUP |
| C6 | Manage alarms | C6.1 Alarm flood support; C6.2 Alarm KPI reporting; C6.3 Rationalisation candidates | RO-ALM |
| C7 | Manage catalysts | C7.1 Activity tracking; C7.2 End-of-run estimate; C7.3 Vendor guidance retrieval | RO-CAT |
| C8 | Collaborate across domains | C8.1 Planning feedback; C8.2 Maintenance requests; C8.3 HSE notifications | RO-SUP (A2A) |
| C9 | Govern and operate agents | C9.1 Approval management; C9.2 Kill switch; C9.3 Evaluation and certification | All |

## 3. Enterprise context (12 downstream subdomains)

| Prefix | Subdomain | Agents | Supervisor endpoint |
|---|---|---|---|
| RO | Refinery Operations & Process Optimisation | 8 | refops.refinery-ops-supervisor |
| PLN | Refinery Planning, Scheduling & Margin Optimization | 8 | plan.margin-planning-supervisor |
| MNT | Maintenance, Reliability & Turnaround | 8 | maint.reliability-supervisor |
| HSE | HSE & Process Safety | 8 | hse.hse-supervisor |
| SCL | Supply, Distribution & Logistics | 8 | supply.supply-chain-control-tower-supervisor |
| TRD | Supply & Trading and Risk | 8 | trading.trading-desk-supervisor |
| RET | Retail Fuels & Convenience | 8 | retail.retail-network-supervisor |
| B2B | Commercial B2B, Lubricants, Aviation & Marine Fuels | 8 | b2b.commercial-supervisor |
| PCH | Petrochemicals & Specialty Chemicals | 8 | petchem.petrochemicals-supervisor |
| LCF | Low-Carbon Fuels & Energy Transition | 8 | lowc.decarbonization-supervisor |
| ENG | Engineering, Projects & Knowledge Management | 8 | eng.engineering-supervisor |
| BO | Back Office: Finance, Procurement, HR & IT | 9 | bo.shared-services-supervisor |

Supervisor endpoint ids for subdomains other than RO are proposals pending each domain's design authority.

## 4. Capability heat map (current maturity vs target)

| Capability | Current maturity (1–5) | Target 2027 | Gap driver |
|---|---|---|---|
| C1 Monitor | To assess | 4 | Historian replica, deviation rules |
| C2 Optimise | To assess | 3 | RTO/APC read access |
| C3 Quality | To assess | 4 | LIMS integration |
| C4 Energy | To assess | 3 | Utilities tags, energy targets |
| C5 Shifts | To assess | 4 | Electronic shift log |
| C6 Alarms | To assess | 4 | Alarm journal, philosophy |
| C7 Catalyst | To assess | 3 | Vendor guidance in knowledge base |
| C8 Collaborate | To assess | 2 | A2A GA and peer domains |
| C9 Govern | To assess | 4 | Agent 365, Entra Agent ID |

Current maturity is assessed in workshop WS-01; it is not pre-filled.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Capability **C3.1 Giveaway detection** is owned by the Blend Engineering Manager, realised by agent RO-SGM, consumes data products *LIMS results* and *Blend orders* ([23](./23-data-contracts.md)), and is measured by KPI *Giveaway per product* ([08](./08-kpi-framework.md)).

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Capability modelling | Microsoft Purview Unified Catalog business domains | Capabilities aligned to governance domains | GA |
| Data products | Microsoft Fabric domains and workspaces | One Fabric domain per subdomain | GA |
| Agent realisation | Microsoft Foundry + Foundry Agent Service | Agents tagged with capability ids | GA (hosted agents: confirm status per region) |

## 7. Ontology starter entities used

`Capability`, `BusinessProcess`, `ProcessUnit`, `Product`, `Agent` (see [16 Ontology](./16-ontology.md)).

## 8. Template — copy and complete

```markdown
| L1 | L2 | Description | Owner | Agents | Data products | KPIs | Maturity now/target |
|---|---|---|---|---|---|---|---|
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [01 Vision](./01-vision.md) | Upstream | Uses or supplies content for this document |
| [02 Intent](./02-intent.md) | Upstream | Uses or supplies content for this document |
| [04 Requirements](./04-requirements.md) | Downstream | Uses or supplies content for this document |
| [05 Roadmap](./05-roadmap.md) | Downstream | Uses or supplies content for this document |
| [06 Use Cases](./06-use-cases.md) | Downstream | Uses or supplies content for this document |
| [07 Personas](./07-personas.md) | Downstream | Uses or supplies content for this document |
| [08 KPI Framework](./08-kpi-framework.md) | Downstream | Uses or supplies content for this document |
| [11 Domain Model](./11-domain-model.md) | Downstream | Uses or supplies content for this document |
| [25 Agent Catalog](./25-agent-catalog.md) | Downstream | Agents realise capabilities |
| [73 Capabilities Traceability](./73-capabilities-traceability.md) | Downstream | Capability is the trace anchor |

## 10. Definition of done

- [ ] All 9 L1 capabilities have an owner
- [ ] Every RO agent maps to at least one capability
- [ ] Maturity assessed in WS-01
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
