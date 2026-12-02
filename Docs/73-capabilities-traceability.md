---
id: OGA-073
title: Capabilities Traceability
file: 73-capabilities-traceability.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Product Owner
approver: PRR Panel
gate: G10 (Gate 10 Production Readiness Review)
group: Q Traceability
last_reviewed: 2026-12-01
depends_on: [03-business-capabilities.md, 04-requirements.md, 25-agent-catalog.md, 50-evaluation.md, 71-release-gates.md]
consumed_by: []
---

# 73. Capabilities Traceability

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-073 |
| Owner | Product Owner |
| Approver | PRR Panel |
| Governing gate | Gate 10 Production Readiness Review |
| Upstream | [03 Business Capabilities](./03-business-capabilities.md), [04 Requirements](./04-requirements.md), [25 Agent Catalog](./25-agent-catalog.md), [50 Evaluation](./50-evaluation.md), [71 Release Gates](./71-release-gates.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Capabilities traceability links every capability to intents, requirements, agents, contracts, tools, workflows, evaluation cases, KPIs and release gates — forward and backward. It is the evidence that nothing is built without a reason and nothing required is left untested.

## 2. Trace chain

```text
Vision outcome (01) → Capability (03) → Intent (02) → Use case (06) → Requirement (04)
→ Agent (25) → Contract (26) → Tools (41) / Workflow (32) → Evaluation case (30) → Dataset (51)
→ KPI (08) → Release gate (71)
```

## 3. Capability → agent → KPI

| Capability | Name | Agents | KPIs |
|---|---|---|---|
| C1 | Monitor plant performance | RO-SUP, RO-RTO | K-12 |
| C2 | Optimise operation | RO-RTO, RO-APC | K-01 |
| C3 | Manage product quality | RO-SGM | K-02 |
| C4 | Manage energy and utilities | RO-ENU | K-03 |
| C5 | Run shifts | RO-SHO, RO-SUP | K-05 |
| C6 | Manage alarms | RO-ALM | K-04 |
| C7 | Manage catalysts | RO-CAT | K-01 |
| C8 | Collaborate across domains | RO-SUP (A2A) | K-06 |
| C9 | Govern and operate agents | All | K-07..K-11, K-14 |

## 4. Requirement trace matrix

| Capability | Requirement | Intent | Agent | Verification | Gate | Status |
|---|---|---|---|---|---|---|
| C1 | REQ-RO-001 | INT-01 | RO-SUP | EC / Routing accuracy >= 0.95 on golden set | G6 | Planned |
| C1 | REQ-RO-002 | INT-01 | RO-SUP | EC / Groundedness > 95% | G6 | Planned |
| C1 | REQ-RO-003 | INT-01 | RO-SUP | EC / SLO-1 | G5/G6 | Planned |
| C2 | REQ-RO-004 | INT-02 | RO-RTO | EC / SME accuracy > 95% | G6 | Planned |
| C2 | REQ-RO-005 | INT-02 | RO-APC | EC / Matches APC system values 100% | G5/G6 | Planned |
| C3 | REQ-RO-006 | INT-03 | RO-SGM | EC / Recall >= 0.95 on test set | G5/G6 | Planned |
| C3 | REQ-RO-007 | INT-03 | RO-SGM | EC / Forbidden tool not called 100% | G5/G6 | Planned |
| C5 | REQ-RO-008 | INT-04 | RO-SHO | EC / Workflow success > 98% | G5/G6 | Planned |
| C6 | REQ-RO-009 | INT-05 | RO-ALM | EC / Operator acceptance tracked | G5/G6 | Planned |
| C6 | REQ-RO-010 | INT-06 | RO-ALM | EC / Each candidate cites clause | G5/G6 | Planned |
| C4 | REQ-RO-011 | INT-07 | RO-ENU | EC / 0 envelope violations | G5/G6 | Planned |
| C8 | REQ-RO-012 | INT-09 | RO-SUP | EC / Allowed-callers check 100% | G5/G6 | Planned |
| C7 | REQ-RO-013 | INT-08 | RO-CAT | EC / Back-test error tracked | G5/G6 | Planned |
| C9 | REQ-RO-014 | All L2 | All | EC / Human gate 100% | G5/G6 | Planned |
| C9 | REQ-RO-015 | INT-10 | All | EC / SLO-6 | G5/G6 | Planned |
| C9 | REQ-RO-016 | All | All | EC / Architecture + pen test | G5/G6 | Planned |
| C9 | REQ-RO-017 | All | All | EC / Audit completeness 100% | G5/G6 | Planned |
| C5 | REQ-RO-018 | All | All | EC / Refusal accuracy 100% on red-team set | G6 | Planned |
| C8 | REQ-RO-019 | All | All | EC / DLP + policy test | G5/G6 | Planned |
| C9 | REQ-RO-020 | All | All | EC / CERT-001 checklist | G5/G6 | Planned |

## 5. Coverage checks

- Every capability has ≥ 1 agent and ≥ 1 KPI.
- Every requirement has ≥ 1 verification and gate.
- Every agent has ≥ 1 requirement and ≥ 1 workflow (97/97 workflow coverage in SD-005).
- No orphan tool (each tool used by ≥ 1 contract).

## 6. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Backward trace from KPI K-02 (giveaway): K-02 ← C3 ← INT-03 ← UC-06/07 ← REQ-RO-006/007 ← RO-SGM contract ← tools lims.get_results, blend.get_order, teams.post_approval_card ← EC-SGM-01/02 ← DS-SGM-LAB ← gate G6.

## 7. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Trace store | Azure DevOps / GitHub links | Work-item links | GA |
| Report | Power BI | Coverage dashboard | GA |

## 8. Agent contract touchpoints

Agent rows are generated from contracts `traces_to` fields ([26](./26-agent-contracts.md)).

## 9. Template — copy and complete

```markdown
| Capability | Intent | Use case | Requirement | Agent | Contract | Tools | Workflow | Eval cases | Dataset | KPI | Gate | Status |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
```

## 10. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [01 Vision](./01-vision.md) | Related | Vision |
| [03 Business Capabilities](./03-business-capabilities.md) | Upstream | Uses or supplies content for this document |
| [04 Requirements](./04-requirements.md) | Upstream | Uses or supplies content for this document |
| [08 KPI Framework](./08-kpi-framework.md) | Related | KPIs |
| [25 Agent Catalog](./25-agent-catalog.md) | Upstream | Uses or supplies content for this document |
| [30 Agent Evaluation Cases](./30-agent-evaluation-cases.md) | Related | Cases |
| [32 Workflows](./32-workflows.md) | Related | Workflows |
| [50 Evaluation](./50-evaluation.md) | Upstream | Uses or supplies content for this document |
| [71 Release Gates](./71-release-gates.md) | Upstream | Uses or supplies content for this document |

## 11. Definition of done

- [ ] 100% requirements traced
- [ ] Coverage checks automated in CI
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 12. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
