---
id: OGA-058
title: Risk Register
file: 58-risk-register.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Risk Manager
approver: Design Authority
gate: G10 (Gate 10 Production Readiness Review)
group: M Governance
last_reviewed: 2026-12-01
depends_on: [57-governance.md]
consumed_by: [60-exception-register.md]
---

# 58. Risk Register

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-058 |
| Owner | Risk Manager |
| Approver | Design Authority |
| Governing gate | Gate 10 Production Readiness Review |
| Upstream | [57 Governance](./57-governance.md) |
| Downstream | [60 Exception Register](./60-exception-register.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The risk register records programme, safety, security, AI and delivery risks with owners and mitigations.

## 2. Risks

| Id | Risk | Impact | Likelihood | Severity | Mitigation | Owner |
|---|---|---|---|---|---|---|
| R-01 | A2A remains Preview at wave-3 timing | Cross-domain value delayed | Medium | Medium | GA fallback ADR; L0–L1 | Lead AI Architect |
| R-02 | Historian/LIMS data access delayed | Schedule slip | High | High | Escalate D-10; start with shift log | Business Sponsor |
| R-03 | Operator over-reliance on recommendations | Safety | Medium | High | Training; evidence; decision rights | Process Safety Lead |
| R-04 | Ontology Preview changes before GA (Q2 2027 planned) | Rework | Medium | Medium | Interim Fabric Graph; abstraction layer | Ontology Lead |
| R-05 | Prompt injection via documents/logs | Security | Medium | High | Prompt Shields; red team | AI Security Lead |
| R-06 | Model version retirement | Quality regression | High | Medium | MODEL-001 upgrade process | AI Platform Lead |
| R-07 | Approval fatigue | Gate ineffective | Medium | Medium | Monitor instant approvals | Operations Manager |
| R-08 | Cost overrun of model usage | Budget | Medium | Medium | Budgets, small models for routing | Programme Director |
| R-09 | Owners and approvers unnamed (OI-24) | Gates blocked | High | High | Sponsor action by 22 Jan 2027 | Business Sponsor |
| R-10 | Data quality issues in tags/LIMS | Wrong answers | Medium | High | Data contracts; freshness checks | Data Product Owner |

## 3. Method

5×5 likelihood × impact; review bi-weekly; risks above appetite escalate to Steering Committee.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

R-02 is High/High: mitigation started — shift-log and alarm-journal access (lower sensitivity) first so Shift Handover can progress while historian access is approved.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Register | Microsoft Lists / Azure DevOps | Risk tracking | GA |
| Reporting | Power BI | Risk heat map | GA |

## 6. Template — copy and complete

```markdown
| Id | Risk | Cause | Impact | L (1-5) | I (1-5) | Score | Mitigation | Owner | Due | Status |
|---|---|---|---|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [57 Governance](./57-governance.md) | Upstream | Governance |
| [60 Exception Register](./60-exception-register.md) | Downstream | Exceptions |

## 8. Definition of done

- [ ] Every risk has owner and due date
- [ ] Top risks reviewed at PRR
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
