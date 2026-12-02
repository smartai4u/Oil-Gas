---
id: OGA-046
title: Reasoning Patterns
file: 46-reasoning-patterns.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead AI Architect
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: J Grounding, Prompts & Models
last_reviewed: 2026-12-01
depends_on: [32-workflows.md, 44-grounding-strategy.md]
consumed_by: [45-prompts.md]
---

# 46. Reasoning Patterns

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-046 |
| Owner | Lead AI Architect |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [32 Workflows](./32-workflows.md), [44 Grounding Strategy](./44-grounding-strategy.md) |
| Downstream | [45 Prompts](./45-prompts.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Catalogues reasoning patterns used by agents and when each is appropriate, with guardrails.

## 2. Patterns

| Pattern | Use | Guardrail | Example |
|---|---|---|---|
| Retrieve-then-reason (RAG) | Factual Q&A | Cite every claim | Procedure question |
| Tool-augmented calculation | Numbers | Calculations in code/tools, not model arithmetic | Giveaway volume |
| Plan-and-execute | Multi-step investigations | Plan visible; max steps | WF-03 |
| Hypothesis ranking | Root cause | Evidence for/against each | Deviation causes |
| Reflection / self-check | Before final answer | Checklist: evidence, units, boundary | All |
| Constraint checking | Recommendations | Deterministic validator | Spec/envelope |
| Forecast with uncertainty | Catalyst EOR | P10/P50/P90; back-test | RO-CAT |
| Escalate on doubt | Low confidence | Human handoff | All |

## 3. Reasoning model selection

Reasoning-capable models for planning (supervisor, Magentic); smaller fast models for classification and extraction; see [48](./48-model-catalog.md).

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

RO-RTO ranks three hypotheses for a margin gap: (1) APC constraint at overhead condenser — strong evidence; (2) feed quality change — partial; (3) RTO model staleness — weak. Each with evidence ids.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Orchestration | Microsoft Agent Framework 1.0 (.NET, Python) | Plan/execute, Magentic | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |
| Models | Microsoft Foundry models | Reasoning vs fast models | GA (hosted agents: confirm status per region) |

## 6. Template — copy and complete

```markdown
| Pattern | Agent | Trigger | Steps | Guardrails | Evaluation metric |
|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [32 Workflows](./32-workflows.md) | Upstream | Uses or supplies content for this document |
| [36 Agent Collaboration](./36-agent-collaboration.md) | Related | Collaboration |
| [44 Grounding Strategy](./44-grounding-strategy.md) | Upstream | Grounding |
| [45 Prompts](./45-prompts.md) | Downstream | Uses or supplies content for this document |

## 8. Definition of done

- [ ] Pattern per agent documented
- [ ] Calculations verified to run in tools/code
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
