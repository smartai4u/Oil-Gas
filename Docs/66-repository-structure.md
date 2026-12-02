---
id: OGA-066
title: Repository Structure
file: 66-repository-structure.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Platform Engineering Lead
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: O Engineering
last_reviewed: 2026-12-01
depends_on: []
consumed_by: [63-deployment.md, 67-coding-standards.md]
---

# 66. Repository Structure

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-066 |
| Owner | Platform Engineering Lead |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | None (root document) |
| Downstream | [63 Deployment](./63-deployment.md), [67 Coding Standards](./67-coding-standards.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Defines the GitHub repository layout for specifications, agents, contracts, infrastructure and documentation.

## 2. Repository layout

```text
/
├── MarkDownFiles/            # these 73 programme documents
├── .specify/                 # constitution, spec templates (spec-driven development)
├── specs/<nnn-agent>/        # spec.md, plan.md, tasks.md, contracts/
├── agents/<agent-id>/        # code, prompty, agent-card.json, eval.yaml
├── workflows/                # Agent Framework workflow definitions
├── shared/
│   ├── mcp/                  # server registry, tool JSON
│   ├── openapi/              # backing APIs
│   ├── events/               # AsyncAPI
│   ├── data-contracts/       # ODCS
│   ├── ontology/             # entity definitions
│   ├── policy/               # autonomy ladder, safety case
│   └── observability/
├── evaluation/datasets/      # versioned golden sets (no OT secrets)
├── infra/                    # Bicep/Terraform
├── .github/workflows/        # CI/CD with evaluation gates
└── CODEOWNERS
```

## 3. Branching

Trunk-based with short-lived branches; protected main; required reviews from CODEOWNERS (Process Safety for policy/, AI Governance for prompts and contracts).

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

A PR touching `agents/refops.spec-giveaway-minimizer/prompt.prompty` automatically requests review from the Prompt Engineering Lead and runs the agent's full evaluation suite.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Repository | GitHub (Actions, Advanced Security) + Azure DevOps | Code, PRs, Actions, Advanced Security | GA |

## 6. Template — copy and complete

```markdown
| Path | Purpose | Owner (CODEOWNERS) | Required checks |
|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [63 Deployment](./63-deployment.md) | Downstream | Deployment |
| [67 Coding Standards](./67-coding-standards.md) | Downstream | Standards |

## 8. Definition of done

- [ ] Repository created with protections
- [ ] CODEOWNERS set
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
