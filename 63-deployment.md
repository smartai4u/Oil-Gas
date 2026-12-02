---
id: OGA-063
title: Deployment
file: 63-deployment.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Platform Engineering Lead
approver: Design Authority
gate: G8 (Gate 8 Operations Readiness)
group: N Operations
last_reviewed: 2026-12-01
depends_on: [09-architecture.md, 66-repository-structure.md]
consumed_by: [62-runbooks.md, 70-release-plan.md]
---

# 63. Deployment

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-063 |
| Owner | Platform Engineering Lead |
| Approver | Design Authority |
| Governing gate | Gate 8 Operations Readiness |
| Upstream | [09 Architecture](./09-architecture.md), [66 Repository Structure](./66-repository-structure.md) |
| Downstream | [62 Runbooks](./62-runbooks.md), [70 Release Plan](./70-release-plan.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Deployment architecture and process: environments, infrastructure as code, pipelines, promotion and rollback.

## 2. Environments

| Env | Purpose | Data | Agents' autonomy |
|---|---|---|---|
| dev | Build | Synthetic/fixtures | Any (no live) |
| test | Integration + evaluation | Masked replicas | L0–L1 |
| pre-prod | OAT, shadow | Production replicas (read) | As prod |
| prod | Live | Production replicas (read) | Per contract |

## 3. Pipeline

PR → lint + unit + contract tests → offline evaluation (thresholds) → security scans → deploy test → integration → evaluation → approval (Change Advisory Board) → pre-prod shadow → certification → prod staged (canary 10% users) → monitor → full.

## 4. IaC

Bicep or Terraform for Foundry, APIM, Fabric capacity/workspaces, Cosmos DB, Key Vault, networking; agent definitions and workflows as code; feature flags in Azure App Configuration.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

RO-SHO v1.1.0 deploys to prod to the night-shift crew of CDU only (canary), monitored for one week, then rolled out to all crews.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| CI/CD | GitHub (Actions, Advanced Security) + Azure DevOps | Pipelines | GA |
| Runtime | Azure Container Apps / AKS, Azure Key Vault, Azure Cosmos DB | Container Apps/AKS | GA |
| Hosting | Microsoft Foundry + Foundry Agent Service | Agent versions | GA (hosted agents: confirm status per region) |
| Flags | Azure App Configuration feature flags | Kill switch, Preview flags | GA |

## 7. Template — copy and complete

```markdown
| Component | IaC module | Env | Version | Deployed by | Date | Rollback version |
|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [09 Architecture](./09-architecture.md) | Upstream | Uses or supplies content for this document |
| [62 Runbooks](./62-runbooks.md) | Downstream | Uses or supplies content for this document |
| [66 Repository Structure](./66-repository-structure.md) | Upstream | Repository |
| [70 Release Plan](./70-release-plan.md) | Downstream | Release plan |

## 9. Definition of done

- [ ] Pipelines enforce gates
- [ ] Rollback tested
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
