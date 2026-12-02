---
id: OGA-047
title: Trust Model
file: 47-trust-model.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: AI Governance Lead
approver: Design Authority
gate: G7 (Gate 7 Responsible AI & Safety)
group: J Grounding, Prompts & Models
last_reviewed: 2026-12-01
depends_on: [34-decision-boundaries.md, 54-security.md]
consumed_by: [33-human-in-the-loop.md, 34-decision-boundaries.md]
---

# 47. Trust Model

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-047 |
| Owner | AI Governance Lead |
| Approver | Design Authority |
| Governing gate | Gate 7 Responsible AI & Safety |
| Upstream | [34 Decision Boundaries](./34-decision-boundaries.md), [54 Security](./54-security.md) |
| Downstream | [33 Human-in-the-Loop](./33-human-in-the-loop.md), [34 Decision Boundaries](./34-decision-boundaries.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The trust model explains why users, operators and regulators can trust agent outputs: identity, provenance, transparency, verification, accountability and calibrated confidence.

## 2. Trust pillars

| Pillar | Mechanism |
|---|---|
| Identity | Every agent has Entra Agent ID, sponsor, owner |
| Provenance | Evidence ids, data age, agent/prompt/model versions |
| Transparency | Why + evidence in every answer; AI disclosure in UI |
| Verification | Deterministic validators; evaluations; SME sampling |
| Accountability | Named human decides; approvals recorded |
| Containment | Autonomy cap, read-only OT, kill switch |
| Calibration | Confidence bands checked against outcomes |

## 3. Trust levels by evidence

High: authorised data < 15 min + current procedure. Medium: partial data or older data. Low: inference without direct evidence → must say so.

## 4. Trust-erosion signals

Override rate rising, acceptance falling, operator complaints, groundedness drop → trigger review.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Operators were sceptical of energy recommendations. Showing envelope margin and two past accepted cases next to each recommendation raised acceptance over subsequent weeks (to be measured as KPI K-06).

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Identity | Microsoft Entra ID + Entra Agent ID | Agent identities | GA |
| Observability | Microsoft Agent 365 | Agent activity | GA since 1 May 2026; several risk features Preview |
| Responsible AI | Microsoft Responsible AI Standard; Foundry safety evaluations | Assessment | GA |

## 7. Template — copy and complete

```markdown
| Trust pillar | Mechanism | Evidence artefact | Owner | Metric |
|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [33 Human-in-the-Loop](./33-human-in-the-loop.md) | Downstream | Uses or supplies content for this document |
| [34 Decision Boundaries](./34-decision-boundaries.md) | Upstream | Boundaries |
| [50 Evaluation](./50-evaluation.md) | Related | Evaluation |
| [54 Security](./54-security.md) | Upstream | Uses or supplies content for this document |
| [56 Compliance](./56-compliance.md) | Related | Compliance |

## 9. Definition of done

- [ ] Trust mechanisms demonstrated in OAT
- [ ] Confidence calibration measured
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
