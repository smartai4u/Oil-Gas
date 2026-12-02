---
id: OGA-057
title: Governance
file: 57-governance.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: AI Governance Lead
approver: Executive Steering Committee
gate: G0 (Gate 0 Strategy Approval)
group: M Governance
last_reviewed: 2026-12-01
depends_on: [01-vision.md, 59-operating-model.md]
consumed_by: [42-tool-governance.md, 49-model-governance.md, 56-compliance.md, 58-risk-register.md, 59-operating-model.md, 60-exception-register.md, 71-release-gates.md]
---

# 57. Governance

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-057 |
| Owner | AI Governance Lead |
| Approver | Executive Steering Committee |
| Governing gate | Gate 0 Strategy Approval |
| Upstream | [01 Vision](./01-vision.md), [59 Operating Model](./59-operating-model.md) |
| Downstream | [42 Tool Governance](./42-tool-governance.md), [49 Model Governance](./49-model-governance.md), [56 Compliance](./56-compliance.md), [58 Risk Register](./58-risk-register.md), [59 Operating Model](./59-operating-model.md), [60 Exception Register](./60-exception-register.md), [71 Release Gates](./71-release-gates.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The governance framework: bodies, decision rights, gates G0–G11, controls, evidence and waivers for the agentic AI programme.

## 2. Governance bodies

| Body | Chair | Decides | Cadence |
|---|---|---|---|
| Executive Steering Committee | Business Sponsor | Funding, go-live (G11) | Monthly |
| Design Authority | Chief Architect | Architecture, ADRs, freeze (G1) | Bi-weekly |
| AI Governance Board | AI Governance Lead | Certification, model/prompt changes, waivers | Bi-weekly |
| Process Safety Review | Process Safety Lead | Boundaries, autonomy promotion | Per change |
| Data & Knowledge Board | Data Governance Lead | Ontology, data contracts (G4) | Monthly |
| Change Advisory Board | Release Manager | Releases | Weekly |

## 3. Gate model

| Gate | Name | Key evidence |
|---|---|---|
| G0 | Strategy Approval | 01–08 |
| G1 | Architecture Approval | 09–15, 72 |
| G2 | Spec Readiness | 04, 25–49, 66–69 |
| G3 | Security Approval | 43, 54, 55 |
| G4 | Data & Knowledge Readiness | 16–24, 44 |
| G5 | Agent Certification | 30, CERT-001 |
| G6 | AI Evaluation | 50–53 |
| G7 | Responsible AI & Safety | 47, 49, 56 |
| G8 | Operations Readiness | 59, 61–63 |
| G9 | OAT | OAT-001 |
| G10 | Production Readiness Review | 58, 60, 71, 73 |
| G11 | Executive Go-Live Approval | Sign-offs |

Then production and 30-day hypercare.

## 4. Approval evidence and waivers

Every gate decision stores evidence (links, run ids, signatures) in the evidence register; any unmet criterion needs a time-bound waiver with compensating controls in [60](./60-exception-register.md).

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Wave 1 G6: RO-ALM meets all thresholds except SME accuracy 0.94 on rationalisation; Board grants a 30-day waiver (L1 only, 100% SME review of outputs) instead of blocking.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Agent governance | Microsoft Agent 365 | Registry, policies | GA since 1 May 2026; several risk features Preview |
| Evidence | SharePoint + Purview retention | Gate evidence | GA |
| Workflow | Azure DevOps / GitHub environments with approvals | Gate checks in pipelines | GA |

## 7. Template — copy and complete

```markdown
| Gate | Date | Criteria met | Evidence links | Waivers | Decision | Approvers |
|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [01 Vision](./01-vision.md) | Upstream | Uses or supplies content for this document |
| [42 Tool Governance](./42-tool-governance.md) | Downstream | Uses or supplies content for this document |
| [49 Model Governance](./49-model-governance.md) | Downstream | Uses or supplies content for this document |
| [56 Compliance](./56-compliance.md) | Downstream | Uses or supplies content for this document |
| [58 Risk Register](./58-risk-register.md) | Downstream | Risks |
| [59 Operating Model](./59-operating-model.md) | Upstream | Uses or supplies content for this document |
| [60 Exception Register](./60-exception-register.md) | Downstream | Exceptions |
| [71 Release Gates](./71-release-gates.md) | Downstream | Release gates |

## 9. Definition of done

- [ ] Bodies staffed with named people
- [ ] Gate checklist adopted
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
