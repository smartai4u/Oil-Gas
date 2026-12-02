---
id: OGA-061
title: Observability
file: 61-observability.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Observability Lead
approver: Design Authority
gate: G8 (Gate 8 Operations Readiness)
group: N Operations
last_reviewed: 2026-12-01
depends_on: [09-architecture.md, 08-kpi-framework.md]
consumed_by: [62-runbooks.md, 69-non-functional-requirements.md]
---

# 61. Observability

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-061 |
| Owner | Observability Lead |
| Approver | Design Authority |
| Governing gate | Gate 8 Operations Readiness |
| Upstream | [09 Architecture](./09-architecture.md), [08 KPI Framework](./08-kpi-framework.md) |
| Downstream | [62 Runbooks](./62-runbooks.md), [69 Non-Functional Requirements](./69-non-functional-requirements.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Observability specification: traces, metrics, logs, SLOs, alerts and dashboards for agents, tools, workflows and data.

## 2. Telemetry

| Signal | Content | Store |
|---|---|---|
| Traces | OpenTelemetry GenAI spans: agent run, model call, tool call, A2A hop; corr_id | Application Insights |
| Metrics | Latency, tokens, cost, tool success, workflow success | Azure Monitor |
| Logs | Prompts/outputs (redacted as policy), decisions | Log Analytics + audit store |
| Quality | Online groundedness, acceptance, overrides | Foundry + App Insights |
| Agent inventory | Agents, owners, activity | Agent 365 |

## 3. SLOs

| Id | SLO | Target |
|---|---|---|
| SLO-1 | Supervisor briefing latency | p95 ≤ 60 s |
| SLO-2 | Specialist answer latency | p95 ≤ 30 s |
| SLO-3 | Agent availability (business hours, prod) | ≥ 99.0% monthly |
| SLO-4 | Plant data freshness in replica | ≥ 99% of minutes within 2 min |
| SLO-5 | Approval card delivery | p95 ≤ 30 s after request |
| SLO-6 | Kill switch effective | ≤ 5 min |

## 4. Alerts

Groundedness < 0.90 for 3 days; tool success < 99% over 1 h; workflow stalls; denied-tool spikes; cost budget 80%.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

One trace for UC-01 shows: event receipt 0.4 s, routing 1.2 s, RTO 18 s (historian 3 s), APC 12 s concurrent, merge 6 s, safety check 0.8 s, card 2 s — total 28 s, well within SLO-1. *(Illustrative.)*

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Tracing | Azure Monitor / Application Insights (OpenTelemetry) | OTel | GA |
| Agent tracing | Microsoft Foundry + Foundry Agent Service | Agent traces and dashboards | GA (hosted agents: confirm status per region) |
| Control plane | Microsoft Agent 365 | Agent observability | GA since 1 May 2026; several risk features Preview |

## 7. Template — copy and complete

```markdown
| Signal | Metric/span | Dimension | SLO/threshold | Alert | Dashboard | Owner |
|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [08 KPI Framework](./08-kpi-framework.md) | Upstream | KPIs |
| [09 Architecture](./09-architecture.md) | Upstream | Uses or supplies content for this document |
| [62 Runbooks](./62-runbooks.md) | Downstream | Runbooks |
| [69 Non-Functional Requirements](./69-non-functional-requirements.md) | Downstream | Uses or supplies content for this document |

## 9. Definition of done

- [ ] Dashboards live
- [ ] Alerts tested
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
