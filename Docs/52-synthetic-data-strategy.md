---
id: OGA-052
title: Synthetic Data Strategy
file: 52-synthetic-data-strategy.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: AI Quality Lead
approver: Design Authority
gate: G6 (Gate 6 AI Evaluation)
group: K Evaluation
last_reviewed: 2026-12-01
depends_on: [22-data-architecture.md, 53-simulation-strategy.md]
consumed_by: [51-evaluation-datasets.md]
---

# 52. Synthetic Data Strategy

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-052 |
| Owner | AI Quality Lead |
| Approver | Design Authority |
| Governing gate | Gate 6 AI Evaluation |
| Upstream | [22 Data Architecture](./22-data-architecture.md), [53 Simulation Strategy](./53-simulation-strategy.md) |
| Downstream | [51 Evaluation Datasets](./51-evaluation-datasets.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Defines when and how synthetic data is generated to cover rare, unsafe or future scenarios, and how it is validated.

## 2. Uses

| Use | Why | Method |
|---|---|---|
| Rare events | Few historic floods/trips | Perturb historic windows; simulator runs |
| Adversarial | Prompt injection, social engineering | LLM-generated + red-team curated |
| Privacy | Shift logs with names | Pseudonymise / regenerate text |
| Load | 149+ workflow runs | Event generators |

## 3. Validation

SME plausibility review of a sample (≥ 10%), statistical similarity checks (distributions, correlations), label verification, and a ban on synthetic data in KPI baselines.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Alarm-flood scenarios: 50 synthetic floods built by replaying and amplifying three real floods with altered sequence and timing; control systems engineer reviews 10 and rejects 2 as implausible.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Generation | Microsoft Foundry + Foundry Agent Service | Simulator/synthetic data generation tools in Foundry (confirm availability) | Confirm |
| Compute | Fabric notebooks | Generators | GA |

## 6. Template — copy and complete

```markdown
| Synthetic set | Purpose | Generator | Seed data | Validation | SME | Limitations |
|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [22 Data Architecture](./22-data-architecture.md) | Upstream | Uses or supplies content for this document |
| [51 Evaluation Datasets](./51-evaluation-datasets.md) | Downstream | Datasets |
| [53 Simulation Strategy](./53-simulation-strategy.md) | Upstream | Simulation |

## 8. Definition of done

- [ ] Every synthetic set validated
- [ ] Synthetic data labelled as such
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
