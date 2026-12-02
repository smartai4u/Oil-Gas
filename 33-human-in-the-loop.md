---
id: OGA-033
title: Human-in-the-Loop
file: 33-human-in-the-loop.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Process Safety Lead
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: G Workflows & Collaboration
last_reviewed: 2026-12-01
depends_on: [34-decision-boundaries.md, 47-trust-model.md]
consumed_by: [32-workflows.md, 37-conversation-protocols.md]
---

# 33. Human-in-the-Loop

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-033 |
| Owner | Process Safety Lead |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [34 Decision Boundaries](./34-decision-boundaries.md), [47 Trust Model](./47-trust-model.md) |
| Downstream | [32 Workflows](./32-workflows.md), [37 Conversation Protocols](./37-conversation-protocols.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Defines where, how and by whom humans review, approve, edit or reject agent outputs, and what happens when they do not respond.

## 2. HITL modes

| Mode | Description | Example |
|---|---|---|
| Review (L1) | Human reads recommendation and acts in own system | Operator adjusts controller after briefing |
| Approve (L2) | Human approves an IT-side draft/request created by agent | Blend correction draft sent to blend system as draft |
| Edit-and-sign | Human edits agent draft and signs as author | Shift handover |
| Request info | Agent pauses workflow to ask for missing input | Which tank for re-blend? |
| Override / reject | Human rejects with reason; reason stored as feedback | Energy recommendation rejected: turbine maintenance |

## 3. Approval matrix

| Action | Approver role | Channel | Timeout | On timeout |
|---|---|---|---|---|
| Blend correction draft | Blend Engineer | Teams card | 60 min | Expire, notify |
| Energy rebalancing request | Energy Engineer / Shift Superintendent | Teams card | 60 min | Expire |
| Handover draft | Outgoing Console Operator | Shift log | End of shift | Draft remains unsigned |
| Cross-domain request at L1 | Receiving domain owner | Teams | 4 h | Expire |
| Rationalisation candidate | Control Systems Engineer | Teams / MOC | 7 days | Archive |

## 4. Design rules

- The approver sees: recommendation, evidence, confidence, data age, what will happen on approve, and how to undo.
- One-click approve/reject with mandatory reject reason.
- Approval decisions are events (`approvalDecision`) and audit records.
- Approval fatigue monitored: > 95% instant approvals triggers review of the gate.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Blend engineer receives a card: *'Reduce reformate 1.2 vol% in BO-7781; expected RON 95.2 (min 95.0), RVP 59.8 kPa (max 60.0). Evidence: S-88412, recipe rev 3. Approve creates a draft revision in the blend system; it is not executed.'* She approves at 10:31; event recorded.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Workflow HITL | Microsoft Agent Framework 1.0 (.NET, Python) | Request-info and tool approval | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |
| Channel | Microsoft Copilot Studio / Microsoft 365 Copilot / Teams | Adaptive cards | GA |
| Audit | Lakehouse audit table + Purview audit | Decision records | GA |

## 7. Template — copy and complete

```markdown
| Gate id | Workflow step | Action | Approver role (named delegate) | Channel | Information shown | Timeout | Expiry action | Audit record |
|---|---|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [32 Workflows](./32-workflows.md) | Downstream | Uses or supplies content for this document |
| [34 Decision Boundaries](./34-decision-boundaries.md) | Upstream | Boundaries |
| [37 Conversation Protocols](./37-conversation-protocols.md) | Downstream | Card design |
| [47 Trust Model](./47-trust-model.md) | Upstream | Uses or supplies content for this document |

## 9. Definition of done

- [ ] Every L2 action has a gate
- [ ] Approver roles mapped to named people
- [ ] Approval fatigue metric live
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
