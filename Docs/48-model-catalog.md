---
id: OGA-048
title: Model Catalog
file: 48-model-catalog.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: AI Platform Lead
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: J Grounding, Prompts & Models
last_reviewed: 2026-12-01
depends_on: [09-architecture.md, 49-model-governance.md]
consumed_by: [49-model-governance.md]
---

# 48. Model Catalog

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-048 |
| Owner | AI Platform Lead |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [09 Architecture](./09-architecture.md), [49 Model Governance](./49-model-governance.md) |
| Downstream | [49 Model Governance](./49-model-governance.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Lists approved models, their purpose, deployment, region and evaluation status. Models are chosen per task, not per programme.

## 2. Model roles

| Role | Requirement | Candidate (Microsoft Foundry catalog, confirm at build) | Used by |
|---|---|---|---|
| Planner / reasoner | Strong reasoning, tool use | GPT-5.x reasoning family (e.g. gpt-5.4 as shown in Microsoft samples, July 2026) | RO-SUP, Magentic |
| Specialist answerer | Tool use, grounded answers | GPT-5.x general / mini (e.g. gpt-5.4-mini) | Specialists |
| Classifier / router | Low latency, low cost | Small model (mini or Phi family) | Intent routing |
| Embeddings | Retrieval | Azure OpenAI text-embedding-3-large or newer | Foundry IQ |
| Safety | Prompt attack and content | Azure AI Content Safety | All |

Model names and versions change frequently; the approved list is maintained in the registry below and re-evaluated on each change.

## 3. Model registry template

| Model | Version | Deployment type | Region | Data zone | Agents | Eval run | Approved |
|---|---|---|---|---|---|---|---|
| <model> | <version> | Global/DataZone/Regional | D-10 region | <EU/US> | <agents> | <run id> | No |

## 4. Selection criteria

Quality on golden sets, latency SLO, cost per request, data residency, content-safety compatibility, lifecycle (retirement dates).

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Router moved from a general model to a mini model: routing accuracy 0.97 → 0.96 (within tolerance), latency halved, cost reduced; approved by model governance.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Model catalog | Microsoft Foundry | Deployments | GA (hosted agents: confirm status per region) |
| Agent Framework multi-provider | Microsoft Agent Framework 1.0 (.NET, Python) | Provider-agnostic clients | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |

## 7. Template — copy and complete

```markdown
| Model | Version | Role | Deployment | Region | Retirement date | Eval results | Cost | Approver | Status |
|---|---|---|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [09 Architecture](./09-architecture.md) | Upstream | Architecture |
| [49 Model Governance](./49-model-governance.md) | Upstream | Governance |

## 9. Definition of done

- [ ] Each agent has approved model per role
- [ ] Retirement dates tracked
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
