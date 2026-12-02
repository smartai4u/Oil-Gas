---
id: OGA-059
title: Operating Model
file: 59-operating-model.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Programme Director
approver: Design Authority
gate: G8 (Gate 8 Operations Readiness)
group: M Governance
last_reviewed: 2026-12-01
depends_on: [07-personas.md, 57-governance.md]
consumed_by: [57-governance.md]
---

# 59. Operating Model

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-059 |
| Owner | Programme Director |
| Approver | Design Authority |
| Governing gate | Gate 8 Operations Readiness |
| Upstream | [07 Personas](./07-personas.md), [57 Governance](./57-governance.md) |
| Downstream | [57 Governance](./57-governance.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Describes the operating model: teams, roles, RACI, support tiers and how agents are run as products after go-live.

## 2. Teams

| Team | Responsibilities |
|---|---|
| Agent Product Team (per subdomain) | Backlog, prompts, contracts, evaluation |
| AI Platform Team | Foundry, Agent Framework runtime, APIM, observability |
| Data Platform Team | Fabric, data products, contracts |
| AI Governance Office | Certification, policies, evidence, waivers |
| Site Operations | Business owners, approvers, feedback |
| Service Desk / SRE | Tier 1–2 support, incidents |

## 3. RACI (excerpt)

| Activity | Product Team | Platform | Governance | Site Ops | SRE |
|---|---|---|---|---|---|
| Prompt change | R | C | A | C | I |
| Model upgrade | C | R | A | I | I |
| Incident (agent wrong answer) | R | C | I | C | A |
| Kill switch | I | R | I | C | A |
| Autonomy promotion | R | I | C | A | I |

## 4. Support model

Tier 1 Service Desk (Teams channel) → Tier 2 SRE (platform) → Tier 3 Product Team (agent behaviour) → vendor. 30-day hypercare with daily review after go-live.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Operator reports an incorrect giveaway figure; Tier 1 logs the trace id; Tier 3 finds a unit-conversion issue in the data contract; fix and re-evaluation within the incident SLA.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Service management | ServiceNow or Azure DevOps (customer choice) | Incidents/problems | — |
| Collaboration | Teams | Support channel | GA |
| Agent operations | Microsoft Agent 365 | Agent inventory and health | GA since 1 May 2026; several risk features Preview |

## 7. Template — copy and complete

```markdown
| Activity | Responsible | Accountable | Consulted | Informed | SLA |
|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [07 Personas](./07-personas.md) | Upstream | Uses or supplies content for this document |
| [57 Governance](./57-governance.md) | Upstream | Governance |
| [62 Runbooks](./62-runbooks.md) | Related | Runbooks |

## 9. Definition of done

- [ ] RACI signed
- [ ] Support teams trained
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
