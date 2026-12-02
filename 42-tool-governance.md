---
id: OGA-042
title: Tool Governance
file: 42-tool-governance.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: AI Governance Lead
approver: Design Authority
gate: G3 (Gate 3 Security Approval)
group: I MCP & Tools
last_reviewed: 2026-12-01
depends_on: [41-tool-catalog.md, 57-governance.md]
consumed_by: [29-agent-policies.md]
---

# 42. Tool Governance

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-042 |
| Owner | AI Governance Lead |
| Approver | Design Authority |
| Governing gate | Gate 3 Security Approval |
| Upstream | [41 Tool Catalog](./41-tool-catalog.md), [57 Governance](./57-governance.md) |
| Downstream | [29 Agent Policies](./29-agent-policies.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Tool governance defines how tools are approved, risk-tiered, changed, monitored and retired.

## 2. Lifecycle

| Stage | Gate | Evidence |
|---|---|---|
| Propose | Design Authority | Need, backing system, owner |
| Risk-tier | AI Governance + Security | Tier R0–R3 rationale |
| Build | Contract tests | Schema, error model |
| Approve | Tool review board | Security review, eval impact |
| Operate | Monitoring | Success rate > 99%, latency, denials |
| Change | Change request | Version, consumer re-evaluation |
| Retire | Notice 30 days | Consumers migrated |

## 3. Approval authority by tier

| Tier | Approver |
|---|---|
| R0 | Integration Lead |
| R1 | Integration Lead + data owner |
| R2 | + Process Safety Lead + AI Governance Lead |
| R3 | Not permitted in refops; enterprise Risk Committee elsewhere |

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Request for `alarms.shelve` (would be R3) is rejected by policy; the alternative accepted is `alarms.create_shelving_request` (R2) — still deferred until alarm philosophy permits.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Catalogue | Azure API Center / APIM | Tool inventory | GA |
| Agent inventory | Microsoft Agent 365 | Tools per agent | GA since 1 May 2026; several risk features Preview |

## 6. Template — copy and complete

```markdown
| Tool | Tier | Proposed by | Approvals | Date | Monitoring metrics | Next review |
|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [29 Agent Policies](./29-agent-policies.md) | Downstream | Uses or supplies content for this document |
| [41 Tool Catalog](./41-tool-catalog.md) | Upstream | Uses or supplies content for this document |
| [43 Tool Security](./43-tool-security.md) | Related | Security |
| [57 Governance](./57-governance.md) | Upstream | Governance |

## 8. Definition of done

- [ ] Tier approvals recorded for all tools
- [ ] Tool success monitored
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
