---
id: OGA-070
title: Release Plan
file: 70-release-plan.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Release Manager
approver: Design Authority
gate: G9 (Gate 9 OAT)
group: P Release
last_reviewed: 2026-12-01
depends_on: [05-roadmap.md, 63-deployment.md, 71-release-gates.md]
consumed_by: []
---

# 70. Release Plan

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-070 |
| Owner | Release Manager |
| Approver | Design Authority |
| Governing gate | Gate 9 OAT |
| Upstream | [05 Roadmap](./05-roadmap.md), [63 Deployment](./63-deployment.md), [71 Release Gates](./71-release-gates.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Release plan: releases, content, dates, dependencies and readiness per release.

## 2. Releases

| Release | Content | Target (proposed) | Gates |
|---|---|---|---|
| R0 Foundation | Identity, APIM gateway, Fabric replicas, observability, RO-SUP at L0 | Q1 2027 | G0–G4 |
| R1 Wave 1 | RO-SHO, RO-ALM, RO-SGM at L1 | Q1–Q2 2027 | G5–G11 |
| R2 Wave 2 | RO-ENU, RO-CAT; L2 approvals for SGM/SHO | Q2 2027 | G5–G11 |
| R3 Wave 3 | RO-APC, RO-RTO; cross-domain A2A pilot | Q3 2027 | G5–G11 |

Dates depend on decision D-10 and data access.

## 3. Per-release checklist

Scope frozen → tests → evaluation → certification → OAT → PRR → go-live approval → hypercare 30 days → closure report.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

R1 go-live: night shift on CDU first, 30-day hypercare with daily stand-up, exit when SLOs met for 14 consecutive days and no Sev-1 incidents.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Release management | GitHub (Actions, Advanced Security) + Azure DevOps | Environments and approvals | GA |

## 6. Template — copy and complete

```markdown
| Release | Version | Scope | Freeze date | OAT | PRR | Go-live | Hypercare end | Status |
|---|---|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [05 Roadmap](./05-roadmap.md) | Upstream | Roadmap |
| [63 Deployment](./63-deployment.md) | Upstream | Deployment |
| [71 Release Gates](./71-release-gates.md) | Upstream | Gates |

## 8. Definition of done

- [ ] Release calendar agreed
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
