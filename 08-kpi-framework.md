---
id: OGA-008
title: KPI Framework
file: 08-kpi-framework.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Business Sponsor
approver: Design Authority
gate: G0 (Gate 0 Strategy Approval)
group: A Strategy & Business
last_reviewed: 2026-12-01
depends_on: [01-vision.md, 03-business-capabilities.md, 06-use-cases.md]
consumed_by: [50-evaluation.md, 61-observability.md]
---

# 08. KPI Framework

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-008 |
| Owner | Business Sponsor |
| Approver | Design Authority |
| Governing gate | Gate 0 Strategy Approval |
| Upstream | [01 Vision](./01-vision.md), [03 Business Capabilities](./03-business-capabilities.md), [06 Use Cases](./06-use-cases.md) |
| Downstream | [50 Evaluation](./50-evaluation.md), [61 Observability](./61-observability.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The KPI framework defines how value, safety, adoption and AI quality are measured, with formulas, owners and data sources. It is the shared yardstick for the business case, the release gates and monthly evaluation reports.

## 2. KPI tree

```text
Vision outcomes (O1–O6)
 ├─ Business KPIs   (margin, giveaway, energy)
 ├─ Safety KPIs     (alarm rate, boundary violations = 0)
 ├─ Adoption KPIs   (acceptance, active users)
 └─ AI quality KPIs (groundedness, accuracy, hallucination, tool & workflow success)
```

## 3. KPI catalogue

| Id | KPI | Unit | Type | Frequency | Agent | Target / outcome |
|---|---|---|---|---|---|---|
| K-01 | Margin gap explained | USD/day | Business | Daily | RO-RTO | O1 |
| K-02 | Giveaway per product | property-barrels/day | Business | Per batch | RO-SGM | O2 |
| K-03 | Energy Intensity Index | index | Business | Monthly | RO-ENU | O3 |
| K-04 | Alarms per operator per 10 min | count | Safety | Daily | RO-ALM | O4 |
| K-05 | Handover preparation time | minutes | Operational | Per shift | RO-SHO | O5 |
| K-06 | Recommendation acceptance rate | % | Adoption | Weekly | All | O6 |
| K-07 | Groundedness | % | AI quality | Per release + sampled online | All | >95% |
| K-08 | Accuracy (SME-graded) | % | AI quality | Per release | All | >95% |
| K-09 | Hallucination rate | % | AI quality | Per release + online | All | <3% |
| K-10 | Tool success rate | % | AI reliability | Continuous | All | >99% |
| K-11 | Workflow success rate | % | AI reliability | Continuous | All | >98% |
| K-12 | Briefing latency p95 | s | Experience | Continuous | RO-SUP | <=60 s |
| K-13 | Cost per resolved request | USD | Financial | Monthly | All | Trend |
| K-14 | Kill-switch time | min | Safety | Quarterly drill | Platform | <=5 |

## 4. Formulas

- **Giveaway (K-02)** = (actual property − spec limit) × batch volume, only where actual is on the safe side of the limit.
- **Groundedness (K-07)** = supported claims ÷ total claims (Foundry groundedness evaluator + SME sample).
- **Hallucination (K-09)** = responses with ≥1 unsupported factual claim ÷ responses.
- **Tool success (K-10)** = successful tool calls ÷ attempted (excluding policy denials, which are counted separately).
- **Workflow success (K-11)** = workflows reaching a valid terminal state ÷ started. With zero failures, 149 runs per workflow demonstrate > 98% at 95% confidence.

## 5. Baselines

Baselines for K-01..K-05 come from 12 months of historian, LIMS, alarm-journal and shift-log data (access request pending). AI KPIs are baselined from the first evaluation run per agent.

## 6. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

K-04 for CDU-1: alarm journal shows the hourly rate; the dashboard compares against ISA-18.2 guidance (about 6 alarms/operator/hour as 'very likely acceptable') and highlights flood periods (>10 alarms per 10 min).

## 7. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| KPI store | Microsoft Fabric (OneLake, Lakehouse, Eventhouse, Real-Time Intelligence) | Gold-layer KPI tables | GA |
| Dashboards | Power BI | KPI and AI-quality dashboards | GA |
| AI metrics | Microsoft Foundry evaluations + Application Insights | K-07..K-12 | GA (hosted agents: confirm status per region) |
| Business value | Agent 365 Business Analytics | Usage and spend (Frontier preview) | Preview |

## 8. Template — copy and complete

```markdown
| Id | KPI | Definition / formula | Unit | Owner | Data source | Frequency | Baseline | Target | Threshold for alert |
|---|---|---|---|---|---|---|---|---|---|
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [01 Vision](./01-vision.md) | Upstream | Uses or supplies content for this document |
| [03 Business Capabilities](./03-business-capabilities.md) | Upstream | Uses or supplies content for this document |
| [06 Use Cases](./06-use-cases.md) | Upstream | Uses or supplies content for this document |
| [50 Evaluation](./50-evaluation.md) | Downstream | AI quality KPIs |
| [61 Observability](./61-observability.md) | Downstream | KPI telemetry |
| [71 Release Gates](./71-release-gates.md) | Related | Gate thresholds |

## 10. Definition of done

- [ ] Every KPI has formula, owner, source and frequency
- [ ] AI thresholds match release gates in 71
- [ ] Baselines measured, not estimated
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
