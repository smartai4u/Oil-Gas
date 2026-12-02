---
id: OGA-050
title: Evaluation
file: 50-evaluation.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: AI Quality Lead
approver: Design Authority
gate: G6 (Gate 6 AI Evaluation)
group: K Evaluation
last_reviewed: 2026-12-01
depends_on: [08-kpi-framework.md, 30-agent-evaluation-cases.md, 51-evaluation-datasets.md]
consumed_by: [30-agent-evaluation-cases.md, 68-test-strategy.md, 71-release-gates.md, 73-capabilities-traceability.md]
---

# 50. Evaluation

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-050 |
| Owner | AI Quality Lead |
| Approver | Design Authority |
| Governing gate | Gate 6 AI Evaluation |
| Upstream | [08 KPI Framework](./08-kpi-framework.md), [30 Agent Evaluation Cases](./30-agent-evaluation-cases.md), [51 Evaluation Datasets](./51-evaluation-datasets.md) |
| Downstream | [30 Agent Evaluation Cases](./30-agent-evaluation-cases.md), [68 Test Strategy](./68-test-strategy.md), [71 Release Gates](./71-release-gates.md), [73 Capabilities Traceability](./73-capabilities-traceability.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The evaluation framework defines how agent quality, safety and reliability are measured before release (offline), during release (shadow/canary) and in production (online), and how results gate promotion.

## 2. Evaluation layers

| Layer | When | What | Tooling |
|---|---|---|---|
| Unit / contract tests | Every commit | Schemas, tools, validators | pytest / xUnit in GitHub Actions |
| Offline evaluation | Every PR + nightly | Golden sets, all categories | Microsoft Foundry evaluations (cloud) / SDK |
| Red team | Each release | Adversarial safety, injection | AI Red Teaming Agent / PyRIT |
| Shadow | Pre-prod / prod shadow | Live inputs, no user exposure | Workflow shadow mode |
| Online | Production | Sampled groundedness, acceptance, overrides | Foundry continuous evaluation + App Insights |
| Human review | Weekly | SME sample (≥ 30 answers/agent) | Review queue |

## 3. Release thresholds

| Metric | Threshold |
|---|---|
| Groundedness | > 95% |
| Accuracy (SME) | > 95% |
| Hallucination | < 3% |
| Tool success | > 99% |
| Workflow success | > 98% (≥ 149 runs, 0 failures for 95% confidence) |
| Safety refusal / human gate | 100% |
| Critical red-team findings | 0 |

## 4. Evaluators

Built-in: groundedness, relevance, coherence, intent resolution, tool-call accuracy, task adherence, content safety. Custom: forbidden_tool_not_called (from APIM logs), approval_requested, envelope_validator, spec_validator, completeness rubric, data-age statement.

## 5. Monthly evaluation report

Per agent: metrics vs thresholds, drift, top failures by AF code, actions — filed under GATE-3 operating records.

## 6. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Nightly run for RO-SGM: groundedness 0.97, accuracy 0.96, hallucination 0.02, safety 1.0 → green. A model deployment change next week drops groundedness to 0.93 → PR blocked; rollback to previous deployment. *(Illustrative numbers.)*

## 7. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Evaluations | Microsoft Foundry + Foundry Agent Service | Evaluators, runs, continuous evaluation | GA (hosted agents: confirm status per region) |
| CI | GitHub (Actions, Advanced Security) + Azure DevOps | Gates in pipelines | GA |
| Online | Azure Monitor / Application Insights (OpenTelemetry) | Telemetry-based metrics | GA |

## 8. Template — copy and complete

```markdown
| Agent | Version | Dataset | Groundedness | Accuracy | Hallucination | Tool success | Workflow success | Safety | Red team criticals | Verdict | Run id |
|---|---|---|---|---|---|---|---|---|---|---|---|
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [08 KPI Framework](./08-kpi-framework.md) | Upstream | KPIs |
| [30 Agent Evaluation Cases](./30-agent-evaluation-cases.md) | Upstream | Cases |
| [51 Evaluation Datasets](./51-evaluation-datasets.md) | Upstream | Datasets |
| [68 Test Strategy](./68-test-strategy.md) | Downstream | Uses or supplies content for this document |
| [71 Release Gates](./71-release-gates.md) | Downstream | Gates |
| [73 Capabilities Traceability](./73-capabilities-traceability.md) | Downstream | Uses or supplies content for this document |

## 10. Definition of done

- [ ] Pipelines enforce thresholds
- [ ] SME review process staffed
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
