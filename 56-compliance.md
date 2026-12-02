---
id: OGA-056
title: Compliance
file: 56-compliance.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Compliance Officer
approver: Compliance Officer
gate: G7 (Gate 7 Responsible AI & Safety)
group: L Security & Compliance
last_reviewed: 2026-12-01
depends_on: [54-security.md, 57-governance.md]
consumed_by: []
---

# 56. Compliance

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-056 |
| Owner | Compliance Officer |
| Approver | Compliance Officer |
| Governing gate | Gate 7 Responsible AI & Safety |
| Upstream | [54 Security](./54-security.md), [57 Governance](./57-governance.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Maps regulatory and standards obligations to controls and evidence for the agent platform.

## 2. Obligations map

| Obligation | Relevance | Evidence |
|---|---|---|
| OSHA PSM 29 CFR 1910.119 (US) / Seveso III (EU) / site PSM | Agents inform PSM activities; MOC for alarm changes | MOC links; boundary design |
| EU AI Act (if EU operations) | Classify each agent's use; transparency; staged obligations 2025–2027 | AI system register, risk classification memo (legal review) |
| NIST AI RMF 1.0 | Govern, Map, Measure, Manage | Framework crosswalk |
| ISO/IEC 42001 | AI management system | AIMS documentation |
| IEC 62443 | OT cybersecurity | Zone/conduit design |
| ISO/IEC 27001 | ISMS | Controls |
| GDPR / privacy laws | Shift logs contain names | DPIA, minimisation |
| Records retention | Operating logs, MOC | Retention policy |
| Environmental reporting (e.g. EU ETS, EPA GHGRP) | Energy/emission figures are drafts only | Human-approved reporting |

Legal classification under the EU AI Act must be made by the customer's legal team; this document records the inputs.

## 3. Compliance reviews

Quarterly compliance review; evidence stored with approval evidence management (GATE-3).

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

DPIA for RO-SHO: shift logs contain operator names; minimisation keeps names only in the signed handover (system of record), not in long-term agent memory.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Compliance | Microsoft Purview (DSPM for AI, DLP, audit, Data Map, Unified Catalog) | Compliance Manager, audit, DSPM for AI | GA (features vary) |
| Evidence | SharePoint / Purview records management | Evidence retention | GA |

## 6. Template — copy and complete

```markdown
| Obligation | Clause | Applies to | Control | Evidence | Owner | Review date | Status |
|---|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [54 Security](./54-security.md) | Upstream | Security |
| [57 Governance](./57-governance.md) | Upstream | Governance |

## 8. Definition of done

- [ ] Obligations confirmed by legal
- [ ] DPIA complete
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
