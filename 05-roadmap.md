---
id: OGA-005
title: Roadmap
file: 05-roadmap.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Programme Director
approver: Design Authority
gate: G0 (Gate 0 Strategy Approval)
group: A Strategy & Business
last_reviewed: 2026-12-01
depends_on: [01-vision.md, 03-business-capabilities.md, 25-agent-catalog.md]
consumed_by: [70-release-plan.md]
---

# 05. Roadmap

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-005 |
| Owner | Programme Director |
| Approver | Design Authority |
| Governing gate | Gate 0 Strategy Approval |
| Upstream | [01 Vision](./01-vision.md), [03 Business Capabilities](./03-business-capabilities.md), [25 Agent Catalog](./25-agent-catalog.md) |
| Downstream | [70 Release Plan](./70-release-plan.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The roadmap sequences delivery from first wave (Refinery Operations) to the full 97-agent downstream estate, aligned to release gates and Microsoft platform maturity.

## 2. Horizons

| Horizon | Window (proposed) | Scope | Exit gate |
|---|---|---|---|
| H0 Mobilise | Dec 2026 – Jan 2027 | Sponsor, owners, Azure region, data access (D-10), discovery | G0 |
| H1 Wave 0–1 | Q1 2027 | RO Supervisor, Shift Handover, Alarm Rationalization, Giveaway at L1 | G5–G11 for wave 1 |
| H2 Wave 2–3 | Q2–Q3 2027 | Energy & Utilities, Catalyst, APC/RTO Orchestrator, RTO; L2 approvals | G11 per wave |
| H3 Cross-domain | Q3 2027 – Q1 2028 | Planning, Maintenance, HSE supervisors; A2A at GA | G11 per domain |
| H4 Enterprise | 2028+ | Remaining subdomains; ontology GA adoption | Portfolio review |

Dates are proposals; they depend on data access and named owners (open decision D-10, due 11 Dec 2026).

## 3. Build waves for Refinery Operations

| Wave | Agents | Initial / max autonomy | Dependency |
|---|---|---|---|
| 0 | RO-SUP | RO-SUP L1/L2 | Identity, gateway, historian replica |
| 1 | RO-SGM, RO-SHO, RO-ALM | RO-SGM L1/L2; RO-SHO L1/L2; RO-ALM L1/L1 | LIMS, alarm journal, shift log |
| 2 | RO-ENU, RO-CAT | RO-ENU L1/L2; RO-CAT L1/L1 | Utilities tags; Fabric RTI MCP (Preview) |
| 3 | RO-RTO, RO-APC | RO-RTO L1/L2; RO-APC L1/L1 | APC/RTO read replica |

## 4. Platform dependencies to watch

| Dependency | Current status | Roadmap impact |
|---|---|---|
| A2A in Agent Framework | Treated as Preview (OI-20) | Cross-domain hops held at L0–L1 |
| Fabric IQ ontology | Preview; GA planned Q2 2027 | Ontology adoption in production after GA; interim graph in Fabric Graph / Cosmos DB |
| Fabric RTI MCP server | Preview | Energy agent RTI queries behind feature flag |
| Foundry IQ Fabric Ontology knowledge source | Preview | Grounding on ontology deferred to H3 |

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Wave 1 starts with Shift Handover because it has low safety risk (draft-only, L1→L2), high daily usage, and needs only the shift log, alarm journal and LIMS — a fast route to proving value and building operator trust.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Planning | Azure DevOps Delivery Plans / GitHub Projects roadmap | Wave and release tracking | GA |
| Platform watch | Azure Updates, Fabric roadmap, Microsoft 365 roadmap | Monthly dependency review | Public |

## 7. Template — copy and complete

```markdown
| Release | Wave | Agents | Capabilities | Gate target date | Dependencies | Risks | Status |
|---|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [01 Vision](./01-vision.md) | Upstream | Uses or supplies content for this document |
| [03 Business Capabilities](./03-business-capabilities.md) | Upstream | Uses or supplies content for this document |
| [25 Agent Catalog](./25-agent-catalog.md) | Upstream | Uses or supplies content for this document |
| [58 Risk Register](./58-risk-register.md) | Related | Roadmap risks |
| [70 Release Plan](./70-release-plan.md) | Downstream | Release plan details each release |

## 9. Definition of done

- [ ] Waves agreed with business owners
- [ ] Each wave has gate dates and dependencies
- [ ] Preview dependencies have fallback
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
