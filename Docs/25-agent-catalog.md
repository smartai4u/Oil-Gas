---
id: OGA-025
title: Agent Catalog
file: 25-agent-catalog.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead AI Architect
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: E Agents
last_reviewed: 2026-12-01
depends_on: [03-business-capabilities.md, 06-use-cases.md]
consumed_by: [05-roadmap.md, 26-agent-contracts.md, 28-agent-interaction-matrix.md, 32-workflows.md, 73-capabilities-traceability.md]
---

# 25. Agent Catalog

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-025 |
| Owner | Lead AI Architect |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [03 Business Capabilities](./03-business-capabilities.md), [06 Use Cases](./06-use-cases.md) |
| Downstream | [05 Roadmap](./05-roadmap.md), [26 Agent Contracts](./26-agent-contracts.md), [28 Agent Interaction Matrix](./28-agent-interaction-matrix.md), [32 Workflows](./32-workflows.md), [73 Capabilities Traceability](./73-capabilities-traceability.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The agent catalog is the authoritative list of agents: identity, purpose, owner, autonomy, build wave and capability. It is the source for Entra Agent ID registration and the Agent 365 registry.

## 2. Refinery Operations agents (first wave)

| Code | Agent id | Name | Purpose | Autonomy initial / max | Wave | Capabilities |
|---|---|---|---|---|---|---|
| RO-SUP | refops.refinery-ops-supervisor | Refinery Ops Supervisor | Single entry point for refinery-operations questions and events; plans, routes, merges specialist answers into one evidence-backed briefing; manages approvals | L1 / L2 | 0 | C1, C5.3, C8, C9.1 |
| RO-RTO | refops.real-time-optimization | Real-Time Optimization | Explains RTO solutions, finds margin gaps between RTO targets and actual operation, and recommends targets for engineer review | L1 / L2 | 3 | C2.1 |
| RO-APC | refops.apc-rto-orchestrator | APC/RTO Orchestrator | Monitors APC service factor and constraint status; explains controller behaviour; recommends limit reviews (never changes them) | L1 / L1 | 3 | C2.2, C2.3 |
| RO-SGM | refops.spec-giveaway-minimizer | Spec Giveaway Minimizer | Detects quality giveaway against specification (octane, RVP, sulphur, flash, cloud point) and drafts blend adjustments for approval | L1 / L2 | 1 | C3 |
| RO-ENU | refops.energy-and-utilities | Energy & Utilities | Tracks energy intensity, steam/fuel-gas/power balance and recommends rebalancing within operating envelopes | L1 / L2 | 2 | C4 |
| RO-SHO | refops.shift-handover | Shift Handover | Drafts structured shift handover from logs, alarms, lab samples and process data for the outgoing operator to edit and sign | L1 / L2 | 1 | C5.1, C5.2 |
| RO-ALM | refops.alarm-rationalization | Alarm Rationalization | Analyses alarm floods, chattering and standing alarms against the alarm philosophy (ISA-18.2 / IEC 62682) and proposes rationalisation candidates | L1 / L1 | 1 | C6 |
| RO-CAT | refops.catalyst-performance | Catalyst Performance | Tracks catalyst activity/deactivation (WABT, delta-P, conversion) and estimates end-of-run for planning | L1 / L1 | 2 | C7 |

## 3. Catalogue rules

- One agent = one Entra Agent ID, one contract, one evaluation suite, one owner pair (business + technical).
- Specialists are reachable only through their supervisor (principle P1).
- An agent may not be added without capability mapping and a design-authority decision.
- Retired agents keep their id; ids are never reused.

## 4. Enterprise catalogue (97 agents, 12 subdomains)

| Code | Agent | Subdomain | Role | Status |
|---|---|---|---|---|
| RO-SUP | Refinery Ops Supervisor | Refinery Operations & Process Optimisation | Supervisor (A2A endpoint) | Wave plan in 05 |
| RO-RTO | Real-Time Optimization | Refinery Operations & Process Optimisation | Specialist | Wave plan in 05 |
| RO-APC | APC/RTO Orchestrator | Refinery Operations & Process Optimisation | Specialist | Wave plan in 05 |
| RO-SGM | Spec Giveaway Minimizer | Refinery Operations & Process Optimisation | Specialist | Wave plan in 05 |
| RO-ENU | Energy & Utilities | Refinery Operations & Process Optimisation | Specialist | Wave plan in 05 |
| RO-SHO | Shift Handover | Refinery Operations & Process Optimisation | Specialist | Wave plan in 05 |
| RO-ALM | Alarm Rationalization | Refinery Operations & Process Optimisation | Specialist | Wave plan in 05 |
| RO-CAT | Catalyst Performance | Refinery Operations & Process Optimisation | Specialist | Wave plan in 05 |
| PLN-SUP | Margin Planning Supervisor | Refinery Planning, Scheduling & Margin Optimization | Supervisor (A2A endpoint) | Backlog |
| PLN-CSV | Crude Selection & Valuation | Refinery Planning, Scheduling & Margin Optimization | Specialist | Backlog |
| PLN-LPC | LP Case Runner | Refinery Planning, Scheduling & Margin Optimization | Specialist | Backlog |
| PLN-SCH | Production Scheduling | Refinery Planning, Scheduling & Margin Optimization | Specialist | Backlog |
| PLN-PBO | Product Blend Optimization | Refinery Planning, Scheduling & Margin Optimization | Specialist | Backlog |
| PLN-PVA | Plan-vs-Actual / Back-casting | Refinery Planning, Scheduling & Margin Optimization | Specialist | Backlog |
| PLN-MFS | Market & Freight Signal | Refinery Planning, Scheduling & Margin Optimization | Specialist | Backlog |
| PLN-TNK | Tankage & Inventory | Refinery Planning, Scheduling & Margin Optimization | Specialist | Backlog |
| MNT-SUP | Reliability Supervisor | Maintenance, Reliability & Turnaround | Supervisor (A2A endpoint) | Backlog |
| MNT-CMN | Condition Monitoring | Maintenance, Reliability & Turnaround | Specialist | Backlog |
| MNT-RCA | Failure Diagnosis & RCA | Maintenance, Reliability & Turnaround | Specialist | Backlog |
| MNT-WOA | Work Order | Maintenance, Reliability & Turnaround | Specialist | Backlog |
| MNT-SPR | Spares & MRO Inventory | Maintenance, Reliability & Turnaround | Specialist | Backlog |
| MNT-INS | Inspection & Integrity | Maintenance, Reliability & Turnaround | Specialist | Backlog |
| MNT-TAR | Turnaround Planning | Maintenance, Reliability & Turnaround | Specialist | Backlog |
| MNT-TEC | Technician Assistant | Maintenance, Reliability & Turnaround | Specialist | Backlog |
| HSE-SUP | HSE Supervisor | HSE & Process Safety | Supervisor (A2A endpoint) | Backlog |
| HSE-PTW | Permit-to-Work | HSE & Process Safety | Specialist | Backlog |
| HSE-MOC | MOC Review | HSE & Process Safety | Specialist | Backlog |
| HSE-INC | Incident & Near-miss Investigation | HSE & Process Safety | Specialist | Backlog |
| HSE-EFL | Emissions, Flare & LDAR Monitoring | HSE & Process Safety | Specialist | Backlog |
| HSE-VIS | Vision Safety | HSE & Process Safety | Specialist | Backlog |
| HSE-REG | Regulatory Compliance | HSE & Process Safety | Specialist | Backlog |
| HSE-CSC | Contractor Safety & Competency | HSE & Process Safety | Specialist | Backlog |
| SCL-SUP | Supply Chain Control Tower Supervisor | Supply, Distribution & Logistics | Supervisor (A2A endpoint) | Backlog |
| SCL-DFC | Demand Forecast | Supply, Distribution & Logistics | Specialist | Backlog |
| SCL-TRI | Terminal & Rack Inventory | Supply, Distribution & Logistics | Specialist | Backlog |
| SCL-LPD | Load Planning & Dispatch | Supply, Distribution & Logistics | Specialist | Backlog |
| SCL-PMN | Pipeline & Marine Nomination | Supply, Distribution & Logistics | Specialist | Backlog |
| SCL-DEX | Disruption & Exception | Supply, Distribution & Logistics | Specialist | Backlog |
| SCL-CCC | Carrier & Customer Communication | Supply, Distribution & Logistics | Specialist | Backlog |
| SCL-PEB | Product Exchange & Balancing | Supply, Distribution & Logistics | Specialist | Backlog |
| TRD-SUP | Trading Desk Supervisor | Supply & Trading and Risk | Supervisor (A2A endpoint) | Backlog |
| TRD-MKT | Market Intelligence | Supply & Trading and Risk | Specialist | Backlog |
| TRD-POS | Position & Exposure | Supply & Trading and Risk | Specialist | Backlog |
| TRD-ARB | Arbitrage & Scenario | Supply & Trading and Risk | Specialist | Backlog |
| TRD-DCC | Deal Capture & Confirmation | Supply & Trading and Risk | Specialist | Backlog |
| TRD-CRR | Credit Risk | Supply & Trading and Risk | Specialist | Backlog |
| TRD-SRV | Compliance & Trade Surveillance | Supply & Trading and Risk | Specialist | Backlog |
| TRD-STL | Settlement & Invoicing | Supply & Trading and Risk | Specialist | Backlog |
| RET-SUP | Retail Network Supervisor | Retail Fuels & Convenience | Supervisor (A2A endpoint) | Backlog |
| RET-PRC | Fuel Pricing | Retail Fuels & Convenience | Specialist | Backlog |
| RET-WET | Wetstock & Inventory Reconciliation | Retail Fuels & Convenience | Specialist | Backlog |
| RET-SEF | Site Equipment & Field Service | Retail Fuels & Convenience | Specialist | Backlog |
| RET-LOY | Customer & Loyalty | Retail Fuels & Convenience | Specialist | Backlog |
| RET-MER | Convenience Merchandising & Replenishment | Retail Fuels & Convenience | Specialist | Backlog |
| RET-EVC | EV Charging Operations | Retail Fuels & Convenience | Specialist | Backlog |
| RET-STO | Store Operations Assistant | Retail Fuels & Convenience | Specialist | Backlog |
| B2B-SUP | Commercial Supervisor | Commercial B2B, Lubricants, Aviation & Marine Fuels | Supervisor (A2A endpoint) | Backlog |
| B2B-QTE | Quote & Pricing | Commercial B2B, Lubricants, Aviation & Marine Fuels | Specialist | Backlog |
| B2B-OTC | Order-to-Cash | Commercial B2B, Lubricants, Aviation & Marine Fuels | Specialist | Backlog |
| B2B-CSA | Customer Service | Commercial B2B, Lubricants, Aviation & Marine Fuels | Specialist | Backlog |
| B2B-LUB | Lubricant Technical Advisor | Commercial B2B, Lubricants, Aviation & Marine Fuels | Specialist | Backlog |
| B2B-AVN | Aviation Fuel Operations | Commercial B2B, Lubricants, Aviation & Marine Fuels | Specialist | Backlog |
| B2B-MAR | Marine Bunker | Commercial B2B, Lubricants, Aviation & Marine Fuels | Specialist | Backlog |
| B2B-CRC | Credit & Contract | Commercial B2B, Lubricants, Aviation & Marine Fuels | Specialist | Backlog |
| PCH-SUP | Petrochemicals Supervisor | Petrochemicals & Specialty Chemicals | Supervisor (A2A endpoint) | Backlog |
| PCH-FCY | Feedstock & Cracker Yield Optimization | Petrochemicals & Specialty Chemicals | Specialist | Backlog |
| PCH-GTR | Grade Transition | Petrochemicals & Specialty Chemicals | Specialist | Backlog |
| PCH-QRL | Quality & Release | Petrochemicals & Specialty Chemicals | Specialist | Backlog |
| PCH-FRD | Formulation & R&D | Petrochemicals & Specialty Chemicals | Specialist | Backlog |
| PCH-CTS | Customer Technical Service | Petrochemicals & Specialty Chemicals | Specialist | Backlog |
| PCH-PSR | Product Stewardship & Regulatory | Petrochemicals & Specialty Chemicals | Specialist | Backlog |
| PCH-SOP | S&OP Demand | Petrochemicals & Specialty Chemicals | Specialist | Backlog |
| LCF-SUP | Decarbonization Supervisor | Low-Carbon Fuels & Energy Transition | Supervisor (A2A endpoint) | Backlog |
| LCF-EMA | Emissions Accounting | Low-Carbon Fuels & Energy Transition | Specialist | Backlog |
| LCF-CCR | Compliance Credits | Low-Carbon Fuels & Energy Transition | Specialist | Backlog |
| LCF-BFT | Biofeedstock Traceability & Certification | Low-Carbon Fuels & Energy Transition | Specialist | Backlog |
| LCF-EUO | Energy & Utilities Optimization | Low-Carbon Fuels & Energy Transition | Specialist | Backlog |
| LCF-HCS | Hydrogen & CCS Monitoring | Low-Carbon Fuels & Energy Transition | Specialist | Backlog |
| LCF-DSC | Decarbonization Scenario | Low-Carbon Fuels & Energy Transition | Specialist | Backlog |
| LCF-ESG | ESG Disclosure | Low-Carbon Fuels & Energy Transition | Specialist | Backlog |
| ENG-SUP | Engineering Supervisor | Engineering, Projects & Knowledge Management | Supervisor (A2A endpoint) | Backlog |
| ENG-DOC | Engineering Document & P&ID | Engineering, Projects & Knowledge Management | Specialist | Backlog |
| ENG-EXP | Expert Knowledge | Engineering, Projects & Knowledge Management | Specialist | Backlog |
| ENG-MOR | MOC Engineering Review | Engineering, Projects & Knowledge Management | Specialist | Backlog |
| ENG-STD | Standards & Design Compliance | Engineering, Projects & Knowledge Management | Specialist | Backlog |
| ENG-PCT | Project Controls | Engineering, Projects & Knowledge Management | Specialist | Backlog |
| ENG-LLA | Lessons Learned | Engineering, Projects & Knowledge Management | Specialist | Backlog |
| ENG-SIM | Simulation & Studies | Engineering, Projects & Knowledge Management | Specialist | Backlog |
| BO-SUP | Shared Services Supervisor | Back Office: Finance, Procurement, HR & IT | Supervisor (A2A endpoint) | Backlog |
| BO-P2P | Procure-to-Pay | Back Office: Finance, Procurement, HR & IT | Specialist | Backlog |
| BO-IAP | Invoice & Accounts Payable | Back Office: Finance, Procurement, HR & IT | Specialist | Backlog |
| BO-REC | Account Reconciliation | Back Office: Finance, Procurement, HR & IT | Specialist | Backlog |
| BO-HEA | Hydrocarbon & Product Exchange Accounting | Back Office: Finance, Procurement, HR & IT | Specialist | Backlog |
| BO-EXC | Excise & Fuel Tax | Back Office: Finance, Procurement, HR & IT | Specialist | Backlog |
| BO-CIN | Contract Intelligence | Back Office: Finance, Procurement, HR & IT | Specialist | Backlog |
| BO-HRW | HR & Workforce | Back Office: Finance, Procurement, HR & IT | Specialist | Backlog |
| BO-ITS | IT Service Desk | Back Office: Finance, Procurement, HR & IT | Specialist | Backlog |

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

RO-SHO entry drives: Entra Agent ID `agent-refops-shift-handover` (blueprint *refops-specialist*), sponsor = Operations Manager, owner = RO Agent Platform Team, Agent 365 registry record, Foundry agent `refops.shift-handover@1.0.0`.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Agent identity | Microsoft Entra ID + Entra Agent ID | One identity per agent; blueprint per agent class; sponsor + owner | GA |
| Registry | Microsoft Agent 365 | Inventory, observability, risk signals | GA since 1 May 2026; several risk features Preview |
| Hosting | Microsoft Foundry + Foundry Agent Service | Agent definitions and versions | GA (hosted agents: confirm status per region) |

## 7. Agent contract touchpoints

Contracts for all 8 RO agents are in [26](./26-agent-contracts.md); interaction rules in [28](./28-agent-interaction-matrix.md).

## 8. Template — copy and complete

```markdown
| Code | Agent id | Name | Subdomain | Role | Purpose | Business owner | Technical owner | Sponsor | Autonomy init/max | Wave | Capabilities | Entra Agent ID | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [03 Business Capabilities](./03-business-capabilities.md) | Upstream | Capabilities |
| [05 Roadmap](./05-roadmap.md) | Downstream | Uses or supplies content for this document |
| [06 Use Cases](./06-use-cases.md) | Upstream | Uses or supplies content for this document |
| [26 Agent Contracts](./26-agent-contracts.md) | Downstream | Contracts |
| [28 Agent Interaction Matrix](./28-agent-interaction-matrix.md) | Downstream | Uses or supplies content for this document |
| [32 Workflows](./32-workflows.md) | Downstream | Uses or supplies content for this document |
| [73 Capabilities Traceability](./73-capabilities-traceability.md) | Downstream | Trace |

## 10. Definition of done

- [ ] All RO agents have owners and Entra Agent ID plan
- [ ] Catalogue count reconciles to 97
- [ ] No orphan agent without capability
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
