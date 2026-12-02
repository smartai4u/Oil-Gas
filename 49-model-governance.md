---
id: OGA-049
title: Model Governance
file: 49-model-governance.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: AI Governance Lead
approver: Design Authority
gate: G7 (Gate 7 Responsible AI & Safety)
group: J Grounding, Prompts & Models
last_reviewed: 2026-12-01
depends_on: [48-model-catalog.md, 57-governance.md]
consumed_by: [48-model-catalog.md]
---

# 49. Model Governance

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-049 |
| Owner | AI Governance Lead |
| Approver | Design Authority |
| Governing gate | Gate 7 Responsible AI & Safety |
| Upstream | [48 Model Catalog](./48-model-catalog.md), [57 Governance](./57-governance.md) |
| Downstream | [48 Model Catalog](./48-model-catalog.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Model governance defines how models are approved, monitored, upgraded and retired (MODEL-001 framework).

## 2. Lifecycle

| Stage | Requirement |
|---|---|
| Intake | Business need, data residency, licence |
| Evaluation | Full suite on all affected agents; safety red team |
| Approval | AI Governance Lead + business owner; Process Safety for L2 agents |
| Deployment | Canary/shadow then staged |
| Monitoring | Quality drift, cost, latency |
| Upgrade | Model Upgrade Assessment before provider retirement |
| Retirement | Migrate before retirement date |

## 3. Upgrade assessment

Compare old vs new on golden sets, red-team set, latency and cost; accept only if no category falls below threshold.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Provider announces retirement of a model version in 120 days. Model Upgrade Assessment runs at day 0, shadow at day 30, staged rollout day 60, complete day 90 — with re-certification of all 8 agents.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Evaluation | Microsoft Foundry + Foundry Agent Service | Comparison runs | GA (hosted agents: confirm status per region) |
| Registry | Foundry deployments + repo registry | Versions | GA (hosted agents: confirm status per region) |
| Monitoring | Azure Monitor / Application Insights (OpenTelemetry) | Drift | GA |

## 6. Template — copy and complete

```markdown
| Change id | Model from → to | Agents | Eval comparison | Red team | Cost/latency | Decision | Approver | Date |
|---|---|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [48 Model Catalog](./48-model-catalog.md) | Upstream | Catalog |
| [50 Evaluation](./50-evaluation.md) | Related | Evaluation |
| [57 Governance](./57-governance.md) | Upstream | Governance |

## 8. Definition of done

- [ ] MODEL-001 adopted
- [ ] Upgrade calendar maintained
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
