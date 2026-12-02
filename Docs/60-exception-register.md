---
id: OGA-060
title: Exception Register
file: 60-exception-register.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: AI Governance Lead
approver: Design Authority
gate: G10 (Gate 10 Production Readiness Review)
group: M Governance
last_reviewed: 2026-12-01
depends_on: [57-governance.md, 58-risk-register.md, 71-release-gates.md]
consumed_by: []
---

# 60. Exception Register

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-060 |
| Owner | AI Governance Lead |
| Approver | Design Authority |
| Governing gate | Gate 10 Production Readiness Review |
| Upstream | [57 Governance](./57-governance.md), [58 Risk Register](./58-risk-register.md), [71 Release Gates](./71-release-gates.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The exception register records approved deviations (waivers) from controls, gates, policies or standards, with compensating controls and expiry.

## 2. Waiver rules

- Time-bound (max 90 days), owner, compensating controls, risk acceptance by appropriate authority.
- Safety boundaries (no OT write, L2 cap, kill switch) are **non-waivable**.
- Expired waivers block release.

## 3. Register

| Id | Item | Deviation | Compensating control | Approver | Expiry | Status |
|---|---|---|---|---|---|---|
| EXC-001 | OI-20 A2A Preview | Cross-domain hops in production at L0–L1 | Feature flag; event+Teams fallback; monitoring | AI Governance Board | Proposed | Proposed |
| EXC-002 | Fabric RTI MCP Preview | Preview MCP for RO-ENU | L0–L1; historian fallback | AI Governance Board | Proposed | Proposed |
| EXC-003 | Ontology Preview | Interim graph used | Abstraction layer; GA migration plan | Data & Knowledge Board | Q2 2027 | Proposed |

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

EXC-002 is reviewed at day 60; RTI MCP still Preview; Board extends 30 days once with added monitoring; second extension would need Steering Committee.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Register | Microsoft Lists / Azure DevOps | Waivers | GA |
| Evidence | SharePoint | Approvals | GA |

## 6. Template — copy and complete

```markdown
| Id | Control/gate | Deviation | Reason | Risk | Compensating controls | Approver | Granted | Expiry | Review | Status |
|---|---|---|---|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [57 Governance](./57-governance.md) | Upstream | Uses or supplies content for this document |
| [58 Risk Register](./58-risk-register.md) | Upstream | Risks |
| [71 Release Gates](./71-release-gates.md) | Upstream | Gates |

## 8. Definition of done

- [ ] No expired waivers at PRR
- [ ] Non-waivable list published
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
