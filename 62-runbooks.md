---
id: OGA-062
title: Runbooks
file: 62-runbooks.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Site Reliability Lead
approver: Design Authority
gate: G8 (Gate 8 Operations Readiness)
group: N Operations
last_reviewed: 2026-12-01
depends_on: [61-observability.md, 63-deployment.md]
consumed_by: []
---

# 62. Runbooks

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-062 |
| Owner | Site Reliability Lead |
| Approver | Design Authority |
| Governing gate | Gate 8 Operations Readiness |
| Upstream | [61 Observability](./61-observability.md), [63 Deployment](./63-deployment.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Runbooks give step-by-step operational procedures for agent incidents and routine operations.

## 2. Runbook index

| Id | Scenario | Trigger | First action |
|---|---|---|---|
| RB-01 | Kill switch / disable agent | Safety concern, incident | Toggle feature flag; disable Entra Agent ID; confirm in Agent 365 ≤ 5 min |
| RB-02 | Groundedness drop | Alert | Check data freshness, knowledge index, model deployment |
| RB-03 | Tool failures | Tool success < 99% | Check APIM, backend health; enable fallback |
| RB-04 | Data freshness breach | SLO-4 | Check IoT Operations, Event Hubs lag |
| RB-05 | Prompt-injection detection | Prompt Shields alert | Quarantine source doc; security incident |
| RB-06 | Workflow stalled | Checkpoint timer | Inspect checkpoint; resume or expire |
| RB-07 | Model deployment issue | Errors/latency | Fail over to secondary deployment |
| RB-08 | Cost spike | Budget alert | Throttle; check loops |
| RB-09 | Wrong recommendation reported | User report | Capture trace; SME review; incident record |
| RB-10 | Release rollback | Failed deployment | Redeploy previous version |

## 3. RB-01 Kill switch (full)

1. Incident commander confirms request (any of: Process Safety Lead, Shift Superintendent, SRE on-call).
2. Set feature flag `agent.<id>.enabled=false` (immediate stop of new runs).
3. Disable the agent's Entra Agent ID (blocks tokens).
4. Cancel running workflows; expire pending approvals with notice.
5. Verify in Agent 365 and App Insights that no new spans appear (target ≤ 5 min).
6. Notify users in Teams; open incident; record evidence.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Quarterly drill: kill switch on RO-SGM measured 2 min 40 s from request to last span. *(Illustrative.)*

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Ops | Azure Monitor / Application Insights (OpenTelemetry) | Alerts → runbooks | GA |
| Identity | Microsoft Entra ID + Entra Agent ID | Disable agent identity | GA |
| Inventory | Microsoft Agent 365 | Verify | GA since 1 May 2026; several risk features Preview |

## 6. Template — copy and complete

```markdown
### RB-xx <scenario>
- Trigger:
- Severity:
- Roles:
- Steps:
  1.
- Verification:
- Communication:
- Evidence to record:
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [59 Operating Model](./59-operating-model.md) | Related | Support |
| [61 Observability](./61-observability.md) | Upstream | Alerts |
| [63 Deployment](./63-deployment.md) | Upstream | Uses or supplies content for this document |

## 8. Definition of done

- [ ] Runbooks tested in OAT
- [ ] Kill-switch drill passed
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
