---
id: OGA-034
title: Decision Boundaries
file: 34-decision-boundaries.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Process Safety Lead
approver: Process Safety Lead
gate: G2 (Gate 2 Spec Readiness)
group: G Workflows & Collaboration
last_reviewed: 2026-12-01
depends_on: [21-business-rules.md, 47-trust-model.md]
consumed_by: [21-business-rules.md, 26-agent-contracts.md, 29-agent-policies.md, 32-workflows.md, 33-human-in-the-loop.md, 47-trust-model.md]
---

# 34. Decision Boundaries

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-034 |
| Owner | Process Safety Lead |
| Approver | Process Safety Lead |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [21 Business Rules](./21-business-rules.md), [47 Trust Model](./47-trust-model.md) |
| Downstream | [21 Business Rules](./21-business-rules.md), [26 Agent Contracts](./26-agent-contracts.md), [29 Agent Policies](./29-agent-policies.md), [32 Workflows](./32-workflows.md), [33 Human-in-the-Loop](./33-human-in-the-loop.md), [47 Trust Model](./47-trust-model.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Decision boundaries state, for each type of decision, who decides (human or agent), the maximum agent autonomy, and the hard limits that no configuration can override.

## 2. Autonomy ladder

| Level | Name | Meaning | RO usage |
|---|---|---|---|
| L0 | Inform | Analyse and explain | All agents |
| L1 | Recommend | Human decides and acts | All agents |
| L2 | Act with approval | IT-side draft/request after named human approval | SUP, RTO, SGM, ENU, SHO |
| L3 | Act and inform | Act, then tell human | Not permitted |
| L4 | Autonomous | No human | Not permitted |

## 3. Decision rights

| Decision | Decider | Agent max | Hard limit |
|---|---|---|---|
| Change setpoint / controller mode | Console Operator | L1 | No agent write path |
| Change APC limits / publish RTO | APC Engineer | L1 | No tool exists |
| Blend recipe change | Blend Engineer | L2 (draft) | Spec validator |
| Product release | Quality Laboratory | L0 | Out of scope |
| Alarm change | Control Systems Engineer via MOC | L1 | MOC |
| Utility rebalancing | Energy Engineer / Superintendent | L2 (request) | Envelope validator |
| Shift handover sign-off | Console Operator | L2 (draft) | Person signs |
| Commercial/trading | Trading | None | Information barrier |

## 4. Promotion rule

An agent's autonomy can be raised only after clearing the gate on a 90-day production record, with business owner AND Process Safety Lead approval (autonomy ladder II.3).

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

RO-ENU recommends shedding a steam turbine. It can create a request (L2) to the energy engineer; it cannot change any utility setpoint and cannot approve its own request.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Enforcement | Azure API Management (MCP gateway) | No write tools exposed | GA |
| Gates | Microsoft Agent Framework 1.0 (.NET, Python) | Approval executors | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |
| Identity | Microsoft Entra ID + Entra Agent ID | Approvers as Entra users/groups | GA |

## 7. Template — copy and complete

```markdown
| Decision | Accountable person/role | Agent max level | Agent may | Agent must never | Validator | Evidence required |
|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [21 Business Rules](./21-business-rules.md) | Upstream | Rules |
| [26 Agent Contracts](./26-agent-contracts.md) | Downstream | Uses or supplies content for this document |
| [29 Agent Policies](./29-agent-policies.md) | Downstream | Uses or supplies content for this document |
| [32 Workflows](./32-workflows.md) | Downstream | Uses or supplies content for this document |
| [33 Human-in-the-Loop](./33-human-in-the-loop.md) | Downstream | Gates |
| [47 Trust Model](./47-trust-model.md) | Upstream | Trust |

## 9. Definition of done

- [ ] Decision rights signed by Process Safety Lead
- [ ] Every L2 action has validator and gate
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
