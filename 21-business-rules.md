---
id: OGA-021
title: Business Rules
file: 21-business-rules.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Process Safety Lead
approver: Design Authority
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: C Semantics & Knowledge
last_reviewed: 2026-12-01
depends_on: [16-ontology.md, 34-decision-boundaries.md]
consumed_by: [34-decision-boundaries.md]
---

# 21. Business Rules

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-021 |
| Owner | Process Safety Lead |
| Approver | Design Authority |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | [16 Ontology](./16-ontology.md), [34 Decision Boundaries](./34-decision-boundaries.md) |
| Downstream | [34 Decision Boundaries](./34-decision-boundaries.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Business rules are explicit, testable statements the agents and workflows must obey. Hard rules are enforced in code, policy or the gateway — never only in prompts.

## 2. Rule catalogue

| Id | Rule | Category | Strength | Enforcement point |
|---|---|---|---|---|
| BR-01 | No agent may call any tool that writes to DCS, APC, RTO publish or SIS | Safety | Hard | APIM policy + contract |
| BR-02 | Agent autonomy ≤ L2; L2 requires named approver | Safety | Hard | Workflow gate |
| BR-03 | Approval request expires after 60 min if not decided | Governance | Hard | Checkpoint timer |
| BR-04 | Recommendations must cite ≥ 1 evidence id per factual claim | Quality | Hard | Groundedness check |
| BR-05 | Data older than freshness threshold must be stated; refuse if > 15 min for real-time questions | Quality | Hard | Freshness check |
| BR-06 | Blend correction must keep all product specs satisfied | Quality | Hard | Calculation check |
| BR-07 | Energy recommendations must remain within operating envelopes | Safety | Hard | Envelope check |
| BR-08 | Emergency-priority alarm changes require MOC | Safety | Hard | Agent rule |
| BR-09 | Trading and customer data are not accessible to RO agents | Compliance | Hard | Information barrier |
| BR-10 | Cross-domain A2A at L0–L1 while A2A is Preview | Governance | Hard | Feature flag |
| BR-11 | Kill switch effective ≤ 5 min | Safety | Hard | Platform |
| BR-12 | Prefer the simplest orchestration pattern that meets the need | Design | Soft | Design review |

## 3. Enforcement layering

1. Gateway policy (APIM) — cannot be bypassed by the model.
2. Workflow code (Agent Framework) — gates, timers.
3. Deterministic validators — spec and envelope checks.
4. Prompt instructions — reinforcement only.
5. Evaluation — proves the rule holds.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

BR-06 in action: RO-SGM proposes −2% reformate. The validator recalculates linear-by-volume RON and non-linear RVP blending; RVP would exceed summer limit, so the draft is rejected internally and re-proposed at −1.2%.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Policy enforcement | Azure API Management (MCP gateway) | BR-01, BR-09 | GA |
| Workflow rules | Microsoft Agent Framework 1.0 (.NET, Python) | BR-02, BR-03, BR-10 | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |
| Content checks | Azure AI Content Safety (Prompt Shields, groundedness detection) | BR-04 | GA (groundedness detection: confirm) |

## 6. Ontology starter entities used

`OperatingEnvelope`, `ProductSpecification`, `Recommendation`, `Approval`.

## 7. Template — copy and complete

```markdown
| Id | Rule statement | Rationale | Category | Hard/Soft | Enforcement point | Test id | Owner |
|---|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [16 Ontology](./16-ontology.md) | Upstream | Uses or supplies content for this document |
| [29 Agent Policies](./29-agent-policies.md) | Related | Agent policies |
| [30 Agent Evaluation Cases](./30-agent-evaluation-cases.md) | Related | Tests |
| [34 Decision Boundaries](./34-decision-boundaries.md) | Upstream | Decision boundaries |

## 9. Definition of done

- [ ] Every hard rule has an enforcement point outside the prompt
- [ ] Every rule has a test
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
