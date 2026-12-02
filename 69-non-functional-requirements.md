---
id: OGA-069
title: Non-Functional Requirements
file: 69-non-functional-requirements.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead Solution Architect
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: O Engineering
last_reviewed: 2026-12-01
depends_on: [04-requirements.md, 61-observability.md]
consumed_by: [09-architecture.md]
---

# 69. Non-Functional Requirements

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-069 |
| Owner | Lead Solution Architect |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [04 Requirements](./04-requirements.md), [61 Observability](./61-observability.md) |
| Downstream | [09 Architecture](./09-architecture.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Non-functional requirements with measurable targets.

## 2. NFRs

| Id | Quality | Requirement | Target |
|---|---|---|---|
| NFR-01 | Performance | Supervisor briefing latency | p95 ≤ 60 s |
| NFR-02 | Performance | Specialist latency | p95 ≤ 30 s |
| NFR-03 | Availability | Business hours prod | ≥ 99.0% monthly |
| NFR-04 | Freshness | Replica data | ≥ 99% of minutes ≤ 2 min |
| NFR-05 | Safety | Kill switch | ≤ 5 min |
| NFR-06 | Security | Critical findings at release | 0 |
| NFR-07 | Reliability | Tool success | > 99% |
| NFR-08 | Reliability | Workflow success | > 98% |
| NFR-09 | Scalability | Concurrent users per site | Design for 2× peak (to confirm) |
| NFR-10 | Audit | Action audit completeness | 100% |
| NFR-11 | Retention | Audit records | ≥ site operating log/MOC retention |
| NFR-12 | Residency | Data in customer region | Region per D-10 |
| NFR-13 | Accessibility | Cards | WCAG 2.2 AA |
| NFR-14 | Cost | Cost per resolved request | Budget per agent (to set) |
| NFR-15 | Recoverability | Workflow resume after restart | 100% from checkpoint |

## 3. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

NFR-15 tested by killing the workflow host mid-WF-03; the run resumes from checkpoint with identical corr_id.

## 4. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Monitoring | Azure Monitor / Application Insights (OpenTelemetry) | NFR metrics | GA |
| Resilience | Azure Container Apps / AKS, Azure Key Vault, Azure Cosmos DB | Zone-redundant runtime | GA |

## 5. Template — copy and complete

```markdown
| Id | Quality attribute | Requirement | Measure | Target | Verification | Owner |
|---|---|---|---|---|---|---|
```

## 6. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [04 Requirements](./04-requirements.md) | Upstream | Uses or supplies content for this document |
| [09 Architecture](./09-architecture.md) | Downstream | Uses or supplies content for this document |
| [61 Observability](./61-observability.md) | Upstream | SLOs |
| [68 Test Strategy](./68-test-strategy.md) | Related | Tests |

## 7. Definition of done

- [ ] Targets confirmed with business
- [ ] Verification method per NFR
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 8. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
