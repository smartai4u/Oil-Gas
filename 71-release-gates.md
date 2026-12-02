---
id: OGA-071
title: Release Gates
file: 71-release-gates.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: AI Governance Lead
approver: PRR Panel
gate: G10 (Gate 10 Production Readiness Review)
group: P Release
last_reviewed: 2026-12-01
depends_on: [50-evaluation.md, 57-governance.md]
consumed_by: [60-exception-register.md, 70-release-plan.md, 73-capabilities-traceability.md]
---

# 71. Release Gates

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-071 |
| Owner | AI Governance Lead |
| Approver | PRR Panel |
| Governing gate | Gate 10 Production Readiness Review |
| Upstream | [50 Evaluation](./50-evaluation.md), [57 Governance](./57-governance.md) |
| Downstream | [60 Exception Register](./60-exception-register.md), [70 Release Plan](./70-release-plan.md), [73 Capabilities Traceability](./73-capabilities-traceability.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Release gates define the criteria, evidence and approvers for every gate G0–G11 and the production approval checklist.

## 2. Production approval checklist

| Area | Criterion | Evidence |
|---|---|---|
| Business | Business sign-off; Product Owner approval; capability approval | Signed records |
| Architecture | All ADRs approved; patterns approved; architecture compliance passed; traceability complete | 72, 15, 73 |
| Agentic AI | Agent catalog approved; contracts complete; MCP registry approved; A2A registry approved; certifications complete | 25, 26, 40, 38, CERT |
| Evaluation | Groundedness > 95%; Accuracy > 95%; Hallucination < 3%; Tool success > 99%; Workflow success > 98% | Evaluation reports |
| Security | Threat model; Zero Trust approved; red team passed; no critical findings | 54, 55 |
| Operations | Monitoring ready; runbooks ready; DR tested; hypercare prepared; support teams trained | 61, 62, 59 |

## 3. Gate criteria summary

| Gate | Entry | Exit | Approver |
|---|---|---|---|
| G0 | Vision, intents | Outcomes, KPIs approved | Steering Committee |
| G1 | Architecture | Freeze + ADRs | Design Authority |
| G2 | Specs | Contracts, tools, workflows complete | Design Authority |
| G3 | Threat model | Security approval | CISO delegate |
| G4 | Data/knowledge | Contracts, ontology, KB ready | Data & Knowledge Board |
| G5 | Agent builds | Certification | AI Governance Board |
| G6 | Evaluation | Thresholds met | AI Governance Board |
| G7 | RAI & safety | Impact assessment, safety case | Process Safety + RAI |
| G8 | Ops | Monitoring, runbooks, support | Operations |
| G9 | OAT | Operators accept | Operations Manager |
| G10 | PRR | Master checklist complete | PRR panel |
| G11 | Go-live | Executive approval | Business Sponsor |

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

At G10 for R1, the PRR panel finds DR test evidence missing for the checkpoint store; gate held 5 days until test executed and evidence filed.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Gate automation | GitHub (Actions, Advanced Security) + Azure DevOps | Environment protection rules, required checks | GA |
| Evidence | SharePoint / Purview | Evidence store | GA |

## 6. Template — copy and complete

```markdown
| Gate | Criterion | Evidence link | Owner | Status (Met/Not met/Waived) | Waiver id | Date |
|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [50 Evaluation](./50-evaluation.md) | Upstream | Uses or supplies content for this document |
| [57 Governance](./57-governance.md) | Upstream | Governance |
| [60 Exception Register](./60-exception-register.md) | Downstream | Waivers |
| [70 Release Plan](./70-release-plan.md) | Downstream | Uses or supplies content for this document |
| [73 Capabilities Traceability](./73-capabilities-traceability.md) | Downstream | Traceability |

## 8. Definition of done

- [ ] All criteria Met or Waived with valid waiver
- [ ] Approvers signed
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
