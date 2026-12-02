---
id: OGA-028
title: Agent Interaction Matrix
file: 28-agent-interaction-matrix.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead AI Architect
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: E Agents
last_reviewed: 2026-12-01
depends_on: [25-agent-catalog.md, 38-a2a-contracts.md]
consumed_by: [36-agent-collaboration.md, 38-a2a-contracts.md]
---

# 28. Agent Interaction Matrix

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-028 |
| Owner | Lead AI Architect |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [25 Agent Catalog](./25-agent-catalog.md), [38 A2A Contracts](./38-a2a-contracts.md) |
| Downstream | [36 Agent Collaboration](./36-agent-collaboration.md), [38 A2A Contracts](./38-a2a-contracts.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Shows which agents may interact with which, in which direction, by which mechanism (in-process workflow call, A2A task or event), and at which autonomy level.

## 2. Intra-domain matrix (Refinery Operations)

| From \ To | RO-SUP | RO-RTO | RO-APC | RO-SGM | RO-ENU | RO-SHO | RO-ALM | RO-CAT |
|---|---|---|---|---|---|---|---|---|
| RO-SUP | — | calls | calls | calls | calls | calls | calls | calls |
| RO-RTO | returns | — | via SUP | via SUP | via SUP | via SUP | via SUP | via SUP |
| RO-APC | returns | via SUP | — | via SUP | via SUP | via SUP | via SUP | via SUP |
| RO-SGM | returns | via SUP | via SUP | — | via SUP | via SUP | via SUP | via SUP |
| RO-ENU | returns | via SUP | via SUP | via SUP | — | via SUP | via SUP | via SUP |
| RO-SHO | returns | via SUP | via SUP | via SUP | via SUP | — | via SUP | via SUP |
| RO-ALM | returns | via SUP | via SUP | via SUP | via SUP | via SUP | — | via SUP |
| RO-CAT | returns | via SUP | via SUP | via SUP | via SUP | via SUP | via SUP | — |

`calls` = supervisor invokes specialist in an Agent Framework workflow; `via SUP` = specialists never call each other directly.

## 3. Cross-domain interactions (supervisor to supervisor)

| From | To | Mechanism | Purpose | Max level |
|---|---|---|---|---|
| PLN supervisor | RO-SUP | A2A task | Unit constraints and plan feasibility | L0–L1 |
| MNT supervisor | RO-SUP | A2A task | Operating context for work orders | L0–L1 |
| HSE supervisor | RO-SUP | A2A task | Process conditions for permits/MOC | L0–L1 |
| RO-SUP | MNT supervisor | A2A task | Request inspection / condition check | L1 |
| PLN-PBO (via PLN supervisor) | RO-SGM | A2A task | Blend coordination (overlap OI-21) | L1 |
| RO-ENU | LCF supervisor | Event `energyBalance` (proposed) | Emissions accounting | L0 |

## 4. Interaction rules

- Allowed callers are listed in each contract and enforced at the A2A endpoint.
- Every interaction carries corr_id and caller agent identity.
- No interaction may raise the autonomy of the receiving agent.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Maintenance supervisor asks RO-SUP: *'Can P-101A be taken out of service tomorrow 08:00?'* RO-SUP replies L0 with standby pump status, current reflux rate and the changeover procedure; the decision stays with the shift superintendent and planner.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Intra-domain | Microsoft Agent Framework 1.0 (.NET, Python) | Workflow edges | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |
| Cross-domain | A2A protocol support in Agent Framework | A2A tasks | Programme treats as Preview until verified (finding OI-20); L0-L1 only |
| Events | Azure Event Hubs | Facts | GA |

## 7. Agent contract touchpoints

Inbound caller lists come from contract `a2a.inbound_callers` ([26](./26-agent-contracts.md)); mismatch with workflow `allowed_callers` is finding OI-25.

## 8. Template — copy and complete

```markdown
| From agent | To agent | Mechanism (workflow/A2A/event) | Message/contract | Purpose | Max autonomy | Barrier check | Owner |
|---|---|---|---|---|---|---|---|
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [25 Agent Catalog](./25-agent-catalog.md) | Upstream | Uses or supplies content for this document |
| [36 Agent Collaboration](./36-agent-collaboration.md) | Downstream | Collaboration |
| [38 A2A Contracts](./38-a2a-contracts.md) | Upstream | A2A contracts |

## 10. Definition of done

- [ ] Matrix matches contracts (zero diff)
- [ ] Cross-domain rows approved by both domain owners
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
