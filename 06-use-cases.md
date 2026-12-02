---
id: OGA-006
title: Use Cases
file: 06-use-cases.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Product Owner
approver: Design Authority
gate: G0 (Gate 0 Strategy Approval)
group: A Strategy & Business
last_reviewed: 2026-12-01
depends_on: [03-business-capabilities.md, 07-personas.md]
consumed_by: [04-requirements.md, 08-kpi-framework.md, 25-agent-catalog.md, 51-evaluation-datasets.md]
---

# 06. Use Cases

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-006 |
| Owner | Product Owner |
| Approver | Design Authority |
| Governing gate | Gate 0 Strategy Approval |
| Upstream | [03 Business Capabilities](./03-business-capabilities.md), [07 Personas](./07-personas.md) |
| Downstream | [04 Requirements](./04-requirements.md), [08 KPI Framework](./08-kpi-framework.md), [25 Agent Catalog](./25-agent-catalog.md), [51 Evaluation Datasets](./51-evaluation-datasets.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Use cases describe concrete interactions between people, events and agents. Each maps to a workflow in [32](./32-workflows.md) and to evaluation datasets in [51](./51-evaluation-datasets.md).

## 2. Refinery Operations use cases

| Id | Use case | Primary actor | Trigger | Agents | Workflow |
|---|---|---|---|---|---|
| UC-01 | Explain a process deviation | Shift Superintendent | processDeviation event | RO-SUP, RO-RTO, RO-APC | WF-04 |
| UC-02 | Ask an operating question | Console Operator | Teams question | RO-SUP + specialist | WF-01 |
| UC-03 | Investigate margin gap | Process Engineer | Daily schedule | RO-RTO | WF-02 |
| UC-04 | Multi-issue investigation | Operations Manager | Several concurrent deviations | RO-SUP (Magentic) | WF-03 |
| UC-05 | Alarm flood support | Console Operator | alarmFlood event | RO-ALM | WF-05 |
| UC-06 | Detect giveaway on lab result | Blend Engineer | labResultAuthorised | RO-SGM | WF-06 |
| UC-07 | Draft blend correction | Blend Engineer | Giveaway found | RO-SGM | WF-07 |
| UC-08 | Draft shift handover | Console Operator | shiftChange | RO-SHO | WF-08 |
| UC-09 | Energy rebalancing | Energy Engineer | Utilities imbalance | RO-ENU | WF-09 |
| UC-10 | Alarm rationalisation review | Control Systems Engineer | Weekly | RO-ALM | WF-10 |
| UC-11 | Catalyst end-of-run | Process Engineer | Monthly / on request | RO-CAT | WF-11 |
| UC-12 | Answer peer-domain request | Planning supervisor agent | A2A task | RO-SUP | WF-12 |
| UC-13 | Handle approval decision | Approver | approvalDecision | RO-SUP | WF-13 |
| UC-14 | Disable an agent | Agent Operations | Kill switch | Platform | WF-14 |

## 3. Use-case specification UC-06 (fully worked)

| Field | Content |
|---|---|
| Goal | Detect quality giveaway as soon as a lab result is authorised |
| Preconditions | LIMS result authorised; blend order exists; product spec in knowledge base |
| Main flow | 1. `labResultAuthorised` arrives. 2. Supervisor routes to RO-SGM. 3. RO-SGM reads result (`lims.get_results`) and blend order (`blend.get_order`). 4. Compares to spec (`knowledge.product_specs`). 5. Quantifies giveaway (property × volume). 6. If above threshold, triggers UC-07. 7. Posts summary to blend engineer. |
| Alternate | Result not authorised → ignore; spec missing → raise data-quality exception EX-xx |
| Post-conditions | Giveaway record with evidence ids; optional approval request |
| Boundary | No product release, no blend execution |
| KPIs | Giveaway per product; detection latency |

## 4. Downstream use-case backlog (other subdomains, examples)

- Planning: crude valuation, LP case runs, plan-vs-actual back-casting.
- Maintenance: condition alerts to draft work orders, RCA assistant.
- HSE: permit-to-work pre-check, MOC review, flare event disclosure draft.
- Supply: terminal disruption recovery options.
- Retail: wetstock reconciliation. (Full list: 97 agents in [25](./25-agent-catalog.md).)

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

UC-08 at shift change 18:00: the agent reads 12 hours of shift-log entries, open alarms and pending lab samples, and drafts a handover in the site's template; the outgoing operator edits two lines and signs.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Use-case repository | Azure DevOps / GitHub Issues | UC items linked to REQ and WF | GA |
| Channel | Microsoft Copilot Studio / Microsoft 365 Copilot / Teams | Where actors interact | GA |

## 7. Ontology starter entities used

`Event`, `ProcessUnit`, `Tag`, `LabSample`, `BlendOrder`, `ShiftLogEntry`, `Alarm`, `Person/Role`.

## 8. Template — copy and complete

```markdown
### UC-xx <name>
| Field | Content |
|---|---|
| Goal | |
| Primary actor | |
| Trigger | |
| Preconditions | |
| Main flow | |
| Alternate flows | |
| Post-conditions | |
| Boundary (never) | |
| Agents / workflow | |
| KPIs | |
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [03 Business Capabilities](./03-business-capabilities.md) | Upstream | Uses or supplies content for this document |
| [04 Requirements](./04-requirements.md) | Downstream | Uses or supplies content for this document |
| [07 Personas](./07-personas.md) | Upstream | Uses or supplies content for this document |
| [08 KPI Framework](./08-kpi-framework.md) | Downstream | Uses or supplies content for this document |
| [25 Agent Catalog](./25-agent-catalog.md) | Downstream | Uses or supplies content for this document |
| [32 Workflows](./32-workflows.md) | Related | Workflows implement use cases |
| [51 Evaluation Datasets](./51-evaluation-datasets.md) | Downstream | Datasets per use case |

## 10. Definition of done

- [ ] Every use case has trigger, actor, agents, workflow and boundary
- [ ] Each use case has at least 20 evaluation items
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
