---
id: OGA-068
title: Test Strategy
file: 68-test-strategy.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Test Lead
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: O Engineering
last_reviewed: 2026-12-01
depends_on: [50-evaluation.md, 67-coding-standards.md]
consumed_by: []
---

# 68. Test Strategy

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-068 |
| Owner | Test Lead |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [50 Evaluation](./50-evaluation.md), [67 Coding Standards](./67-coding-standards.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The test strategy covers deterministic code, integration, AI evaluation, safety, performance and operational acceptance.

## 2. Test levels

| Level | Scope | Owner | Exit |
|---|---|---|---|
| Unit | Calculations, validators, tools | Developers | Coverage ≥ 80% |
| Contract | MCP/A2A/data contracts | Integration | 100% pass |
| Integration | Agent + tools + workflow on test env | Test Lead | All critical paths |
| AI evaluation | Golden sets | AI Quality | Thresholds (50) |
| Safety / red team | Adversarial | AI Security | 0 critical |
| Performance | Latency, concurrency | SRE | SLO met at 2× expected load |
| Resilience | Tool failures, restarts, checkpoint resume | SRE | Recovery verified |
| UAT/OAT | Operators on OTS / pre-prod | Operations | Acceptance signed |

## 3. TDD for agents

Write evaluation cases before prompts/code; red → green → refactor with evaluation suite as the test oracle.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Before building RO-ALM, the team wrote 100 evaluation cases from the alarm philosophy; the first prompt passed 61%; after tool and prompt iterations, 97%. *(Illustrative.)*

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Testing | GitHub (Actions, Advanced Security) + Azure DevOps | Test pipelines | GA |
| Load | Azure Load Testing | Performance | GA |
| Evaluation | Microsoft Foundry + Foundry Agent Service | AI tests | GA (hosted agents: confirm status per region) |

## 6. Template — copy and complete

```markdown
| Test id | Level | Requirement | Scenario | Expected | Result | Evidence |
|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [50 Evaluation](./50-evaluation.md) | Upstream | Evaluation |
| [67 Coding Standards](./67-coding-standards.md) | Upstream | Uses or supplies content for this document |
| [69 Non-Functional Requirements](./69-non-functional-requirements.md) | Related | NFRs |

## 8. Definition of done

- [ ] Test plan approved
- [ ] All exit criteria met at G9
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
