---
id: OGA-015
title: Architecture Freeze
file: 15-architecture-freeze.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Design Authority Chair
approver: Design Authority
gate: G1 (Gate 1 Architecture Approval)
group: B Architecture
last_reviewed: 2026-12-01
depends_on: [09-architecture.md, 10-system-context.md, 11-domain-model.md, 12-asset-model.md, 13-digital-twin.md, 14-digital-thread.md, 72-drr.md]
consumed_by: [72-drr.md]
---

# 15. Architecture Freeze

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-015 |
| Owner | Design Authority Chair |
| Approver | Design Authority |
| Governing gate | Gate 1 Architecture Approval |
| Upstream | [09 Architecture](./09-architecture.md), [10 System Context](./10-system-context.md), [11 Domain Model](./11-domain-model.md), [12 Asset Model](./12-asset-model.md), [13 Digital Twin](./13-digital-twin.md), [14 Digital Thread](./14-digital-thread.md), [72 Decision Record Register (DRR)](./72-drr.md) |
| Downstream | [72 Decision Record Register (DRR)](./72-drr.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The architecture freeze fixes the baseline architecture for a release so build and test can proceed without churn. After freeze, changes need a change request and an ADR.

## 2. Freeze scope

| Item | Baseline | Document |
|---|---|---|
| Logical architecture | v0.9.0 | [09 Architecture](./09-architecture.md) |
| System context & interfaces | IF-01..IF-10 | [10 System Context](./10-system-context.md) |
| Domain & asset model | v0.9.0 | [11 Domain Model](./11-domain-model.md), [12 Asset Model](./12-asset-model.md) |
| Agent catalog (RO) | 8 agents | [25 Agent Catalog](./25-agent-catalog.md) |
| Tool catalog | 15 tools, 9 servers | [41 Tool Catalog](./41-tool-catalog.md) |
| Autonomy levels | Cap L2 | [34 Decision Boundaries](./34-decision-boundaries.md) |

## 3. Freeze criteria

- All Proposed ADRs decided or explicitly deferred with fallback.
- NFRs ([69](./69-non-functional-requirements.md)) have measurable targets.
- Threat model complete ([55](./55-ai-security.md)).
- Open findings OI-18, OI-20, OI-22 resolved or waived ([60](./60-exception-register.md)).

## 4. Change after freeze

Change request → impact (contracts, tools, data, evaluation) → Design Authority → ADR in [72](./72-drr.md) → version bump.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Adding a new tool `lims.get_spec_history` after freeze requires: tool catalog entry, risk tier, APIM policy, permission matrix update, new evaluation cases, and an ADR note.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Baseline | GitHub release tag `arch-freeze-r1` | Immutable baseline | GA |
| Approvals | Azure DevOps / GitHub pull-request approvals | Design Authority sign-off | GA |

## 7. Template — copy and complete

```markdown
| Freeze id | Release | Date | Baseline tag | Scope | Open items accepted | Approvers |
|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [09 Architecture](./09-architecture.md) | Upstream | Uses or supplies content for this document |
| [10 System Context](./10-system-context.md) | Upstream | Uses or supplies content for this document |
| [11 Domain Model](./11-domain-model.md) | Upstream | Uses or supplies content for this document |
| [12 Asset Model](./12-asset-model.md) | Upstream | Uses or supplies content for this document |
| [13 Digital Twin](./13-digital-twin.md) | Upstream | Uses or supplies content for this document |
| [14 Digital Thread](./14-digital-thread.md) | Upstream | Uses or supplies content for this document |
| [71 Release Gates](./71-release-gates.md) | Related | Gate G1 |
| [72 Decision Record Register (DRR)](./72-drr.md) | Upstream | Change ADRs |

## 9. Definition of done

- [ ] Freeze record signed
- [ ] Baseline tagged in repository
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
