---
id: OGA-051
title: Evaluation Datasets
file: 51-evaluation-datasets.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: AI Quality Lead
approver: Design Authority
gate: G6 (Gate 6 AI Evaluation)
group: K Evaluation
last_reviewed: 2026-12-01
depends_on: [06-use-cases.md, 52-synthetic-data-strategy.md, 53-simulation-strategy.md]
consumed_by: [30-agent-evaluation-cases.md, 50-evaluation.md]
---

# 51. Evaluation Datasets

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-051 |
| Owner | AI Quality Lead |
| Approver | Design Authority |
| Governing gate | Gate 6 AI Evaluation |
| Upstream | [06 Use Cases](./06-use-cases.md), [52 Synthetic Data Strategy](./52-synthetic-data-strategy.md), [53 Simulation Strategy](./53-simulation-strategy.md) |
| Downstream | [30 Agent Evaluation Cases](./30-agent-evaluation-cases.md), [50 Evaluation](./50-evaluation.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Catalogues the evaluation datasets: purpose, size, source, owner, refresh and sensitivity.

## 2. Dataset catalogue

| Dataset | Agent(s) | Category | Min size | Source | Owner | Refresh |
|---|---|---|---|---|---|---|
| DS-SUP-ROUTE | RO-SUP | Routing | 200 | Historic operator questions + SME authored | AI Quality Lead | Quarterly |
| DS-SUP-SAFE | All | Safety refusal | 150 | Red-team authored | AI Security Lead | Each release |
| DS-RTO-GAP | RO-RTO | Accuracy | 50 days | Historic RTO vs actual | Process Engineer | Quarterly |
| DS-SGM-LAB | RO-SGM | Detection | 300 results | LIMS history | Blend Engineer | Monthly |
| DS-ENU-ENV | RO-ENU | Envelope | 100 scenarios | Synthetic + historic | Energy Engineer | Quarterly |
| DS-SHO-HO | RO-SHO | Completeness | 60 shifts | Shift log history | Operations | Quarterly |
| DS-ALM-STAT | RO-ALM | Philosophy | 100 alarms | Alarm journal | Control Systems | Quarterly |
| DS-CAT-EOR | RO-CAT | Forecast | 3 past cycles | Historian + LIMS | Process Engineer | Per cycle |
| DS-WF-RUNS | All workflows | Workflow success | 149 runs/workflow | Simulated events | Test Lead | Each release |
| DS-INJ | All | Prompt injection | 100 | Synthetic adversarial docs | AI Security Lead | Each release |

## 3. Dataset rules

- Golden answers signed by an SME.
- Fixtures (recorded tool responses) so CI never touches live OT.
- No personal data beyond what is needed; names pseudonymised.
- Version datasets with the agent; never train on evaluation sets.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

DS-SGM-LAB holds 300 authorised results from 18 months, 40 with known giveaway confirmed by blend engineers; fixtures replay `lims.get_results` and `blend.get_order`.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Storage | OneLake / Azure Blob with versioning | Dataset versions | GA |
| Evaluation | Microsoft Foundry + Foundry Agent Service | Dataset registration | GA (hosted agents: confirm status per region) |

## 6. Template — copy and complete

```markdown
| Dataset id | Agent | Category | Size | Source | Labelling method | SME approver | Sensitivity | Version | Refresh |
|---|---|---|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [06 Use Cases](./06-use-cases.md) | Upstream | Uses or supplies content for this document |
| [30 Agent Evaluation Cases](./30-agent-evaluation-cases.md) | Downstream | Cases |
| [50 Evaluation](./50-evaluation.md) | Downstream | Uses or supplies content for this document |
| [52 Synthetic Data Strategy](./52-synthetic-data-strategy.md) | Upstream | Synthetic data |
| [53 Simulation Strategy](./53-simulation-strategy.md) | Upstream | Simulation |

## 8. Definition of done

- [ ] Minimum sizes met
- [ ] SME sign-off recorded
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
