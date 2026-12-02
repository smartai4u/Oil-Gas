---
id: OGA-018
title: Glossary
file: 18-glossary.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Ontology Lead
approver: Design Authority
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: C Semantics & Knowledge
last_reviewed: 2026-12-01
depends_on: []
consumed_by: [16-ontology.md]
---

# 18. Glossary

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-018 |
| Owner | Ontology Lead |
| Approver | Design Authority |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | None (root document) |
| Downstream | [16 Ontology](./16-ontology.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The glossary gives one definition per term, shared by humans and agents. Agents load it as a knowledge source so they use site terminology correctly.

## 2. Terms

| Term | Definition |
|---|---|
| APC | Advanced Process Control: multivariable controller (e.g. MPC) above basic PID |
| RTO | Real-Time Optimisation: steady-state model-based optimiser setting APC targets |
| DCS | Distributed Control System |
| SIS | Safety Instrumented System (IEC 61511) |
| ESD | Emergency Shutdown |
| IOW | Integrity Operating Window (API RP 584) |
| SOL | Safe Operating Limit |
| CDU / VDU | Crude / Vacuum Distillation Unit |
| FCC | Fluid Catalytic Cracking unit |
| HDS / HDT | Hydrodesulphurisation / Hydrotreating |
| WABT | Weighted Average Bed Temperature (catalyst activity indicator) |
| LHSV | Liquid Hourly Space Velocity |
| EOR / SOR | End / Start of Run (catalyst cycle) |
| RON / MON | Research / Motor Octane Number |
| RVP | Reid Vapour Pressure |
| Giveaway | Product quality better than specification, i.e. value given away |
| LIMS | Laboratory Information Management System |
| MOC | Management of Change (OSHA PSM 1910.119(l)) |
| PSM | Process Safety Management |
| PTW | Permit to Work |
| Alarm flood | More than 10 alarms in 10 minutes per operator (ISA-18.2) |
| Chattering alarm | Alarm that repeatedly transitions in short time |
| Standing alarm | Alarm active for more than 24 hours |
| EII | Energy Intensity Index |
| Purdue model | Reference model of OT/IT levels 0–5 |
| Agent | AI system that plans and acts through tools on behalf of a person or process |
| Supervisor agent | Agent that routes and merges work of specialist agents |
| Autonomy level (L0–L4) | Inform, Recommend, Act-with-approval, Act-and-inform, Autonomous; refops cap L2 |
| MCP | Model Context Protocol: standard for exposing tools and data to agents |
| A2A | Agent2Agent protocol for agent-to-agent tasks |
| HITL | Human in the loop |
| Groundedness | Degree to which claims are supported by retrieved evidence |
| Hallucination | Unsupported or fabricated claim |
| Golden dataset | Curated, SME-approved evaluation set |
| Entra Agent ID | Microsoft Entra identity for an AI agent |
| Agent 365 | Microsoft control plane to observe, govern and secure agents |
| Foundry IQ | Knowledge layer (Azure AI Search agentic retrieval) for agents |
| Fabric IQ | Fabric workload for ontology, graph and business semantics |
| OneLake | Single data lake of Microsoft Fabric |
| Kill switch | Control that disables an agent within 5 minutes |
| Evidence id | Identifier of a tag, sample, document chunk or record cited by an agent |
| Waiver | Approved, time-bound exception to a control or gate |

## 3. Term governance

Each term has a steward; changes go through the Data & Knowledge Board; terms are published to Purview Unified Catalog and linked to ontology entities.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

An operator asks *'is HDS-2 near EOR?'*; the agent resolves EOR from the glossary and answers with RO-CAT's P50 end-of-run date.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Business glossary | Microsoft Purview Unified Catalog glossary terms | Published terms | GA |
| Agent use | Foundry IQ (Azure AI Search agentic retrieval) | Glossary as knowledge source | GA core; Fabric Ontology knowledge source Preview (API 2026-11-01-preview) |

## 6. Template — copy and complete

```markdown
| Term | Abbrev | Definition | Synonyms (site usage) | Ontology entity | Steward | Source standard |
|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [16 Ontology](./16-ontology.md) | Downstream | Ontology |
| [45 Prompts](./45-prompts.md) | Related | Prompts use terms |

## 8. Definition of done

- [ ] Site-specific synonyms captured
- [ ] Terms linked to ontology
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
