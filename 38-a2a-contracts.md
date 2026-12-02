---
id: OGA-038
title: A2A Contracts
file: 38-a2a-contracts.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Integration Lead
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: H A2A
last_reviewed: 2026-12-01
depends_on: [26-agent-contracts.md, 28-agent-interaction-matrix.md, 35-agent-handoffs.md]
consumed_by: [28-agent-interaction-matrix.md, 35-agent-handoffs.md]
---

# 38. A2A Contracts

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-038 |
| Owner | Integration Lead |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [26 Agent Contracts](./26-agent-contracts.md), [28 Agent Interaction Matrix](./28-agent-interaction-matrix.md), [35 Agent Handoffs](./35-agent-handoffs.md) |
| Downstream | [28 Agent Interaction Matrix](./28-agent-interaction-matrix.md), [35 Agent Handoffs](./35-agent-handoffs.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Specifies agent-to-agent (A2A) contracts between subdomain supervisors: agent cards, skills, task lifecycle, security and fallback while A2A support is Preview.

## 2. A2A endpoint per subdomain

| Subdomain | Supervisor endpoint (proposed id) | Skills exposed to peers |
|---|---|---|
| RO | refops.refinery-ops-supervisor | unit_status, constraint_summary, deviation_briefing |
| PLN | plan.margin-planning-supervisor | plan_feasibility, blend_plan |
| MNT | maint.reliability-supervisor | asset_health, work_order_status |
| HSE | hse.hse-supervisor | permit_context, moc_status |
| Others | <ns>.<supervisor> | Per domain design authority |

## 3. Agent card (RO supervisor, excerpt)

```json
{
  "name": "Refinery Ops Supervisor",
  "description": "Refinery operations situation and constraint information (read-only)",
  "url": "https://<apim-host>/a2a/refops",
  "version": "1.0.0",
  "capabilities": {"streaming": true, "pushNotifications": false},
  "securitySchemes": {"entra": {"type": "oauth2"}},
  "skills": [
    {"id": "unit_status", "name": "Unit status", "description": "Current throughput, constraints, deviations for a unit"},
    {"id": "constraint_summary", "name": "Constraint summary", "description": "Active operating constraints"}
  ]
}
```

## 4. Task lifecycle

submitted → working → (input-required) → completed / failed / canceled. Human gate in a cross-domain task uses `input-required`; 60-min default timeout.

## 5. Security

Entra-issued tokens (agent identity), allowed-callers list per supervisor, information-barrier tag on every task, APIM in front of A2A endpoint, payload logged.

## 6. Preview containment and GA fallback (OI-20)

While A2A is Preview: L0–L1 only, feature flag per peer. Fallback when disabled: publish an event and notify the receiving domain owner in Teams; no automated cross-domain call.

## 7. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

PLN supervisor sends task `plan_feasibility` *'Can CDU-1 run 118 kbpd on Basrah Medium next week?'* RO-SUP replies with current constraints (overhead condenser limit), catalyst status of downstream HDS-2 and evidence ids; status `completed` at L0.

## 8. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| A2A | A2A protocol support in Agent Framework | Server and client | Programme treats as Preview until verified (finding OI-20); L0-L1 only |
| Gateway | Azure API Management (MCP gateway) | A2A endpoint protection | GA |
| Identity | Microsoft Entra ID + Entra Agent ID | Caller authentication | GA |
| Registry | Microsoft Agent 365 | Agent discovery | GA since 1 May 2026; several risk features Preview |

## 9. Agent contract touchpoints

Allowed inbound callers for RO-SUP: plan.margin-planning-supervisor, maint.reliability-supervisor, hse.hse-supervisor (contract). RO-SGM also accepts plan.product-blend-optimization — to be routed via PLN supervisor per P1 (finding OI-25).

## 10. Template — copy and complete

```markdown
| Contract id | Provider supervisor | Skill | Input schema | Output schema | Allowed callers | Max autonomy | Barrier tag | SLA | Fallback |
|---|---|---|---|---|---|---|---|---|---|
```

## 11. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [26 Agent Contracts](./26-agent-contracts.md) | Upstream | Uses or supplies content for this document |
| [28 Agent Interaction Matrix](./28-agent-interaction-matrix.md) | Upstream | Matrix |
| [35 Agent Handoffs](./35-agent-handoffs.md) | Upstream | Handoffs |
| [55 AI Security](./55-ai-security.md) | Related | Threats |

## 12. Definition of done

- [ ] Agent cards published for wave-1 supervisors
- [ ] Allowed-caller lists consistent (OI-25 closed)
- [ ] Fallback tested
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 13. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
