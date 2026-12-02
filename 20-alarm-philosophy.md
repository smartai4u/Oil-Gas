---
id: OGA-020
title: Alarm Philosophy
file: 20-alarm-philosophy.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Control Systems Lead
approver: Design Authority
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: C Semantics & Knowledge
last_reviewed: 2026-12-01
depends_on: [16-ontology.md, 19-failure-taxonomy.md]
consumed_by: []
---

# 20. Alarm Philosophy

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-020 |
| Owner | Control Systems Lead |
| Approver | Design Authority |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | [16 Ontology](./16-ontology.md), [19 Failure Taxonomy](./19-failure-taxonomy.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Summarises the site alarm philosophy (per ISA-18.2 / IEC 62682 and EEMUA 191) as machine-readable rules the Alarm Rationalization agent applies. The site's approved philosophy document remains authoritative.

## 2. Alarm lifecycle (ISA-18.2)

Philosophy → identification → rationalisation → detailed design → implementation → operation → maintenance → monitoring & assessment → MOC → audit. The agent supports **monitoring & assessment** and **rationalisation candidates** only.

## 3. Priority scheme (example, confirm with site)

| Priority | Consequence severity | Time to respond | Target share of alarms |
|---|---|---|---|
| Emergency | Severe | < 5 min | ~5% |
| High | Major | 5–15 min | ~15% |
| Low | Minor | 15–30 min | ~80% |

## 4. Performance KPIs

| KPI | Guidance | Agent action |
|---|---|---|
| Average alarm rate | ~6 per operator per hour very likely acceptable; ~12 maximum manageable | Trend and flag |
| Flood | > 10 alarms per 10 min per operator | Trigger WF-05 support |
| Top 10 contributors | < ~1–5% of load | Rationalisation candidates |
| Chattering | ≥ 3 in 1 min | Candidate for deadband/delay |
| Standing | > 24 h active | Candidate review |
| Stale/suppressed without authorisation | 0 | Report |

## 5. Agent rules

- Never shelve, suppress or change an alarm (L1 max).
- Every candidate cites the philosophy clause and the alarm statistics.
- Emergency-priority alarms always require MOC and SME review.

## 6. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

FCC-1 `TAH-2214` chattered 146 times in 24 h. RO-ALM proposes: add 2 °C deadband and 5 s on-delay (philosophy §6.3), consequence unchanged, route to MOC. The control systems engineer accepts and raises MOC-3381.

## 7. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Alarm data | Alarm journal via APIM MCP; Fabric Eventhouse | Statistics | GA |
| Analytics | Fabric RTI KQL | Flood detection | GA |

## 8. Ontology starter entities used

`Alarm`, `AlarmDefinition`, `Tag`, `MOC`.

## 9. Template — copy and complete

```markdown
| Clause | Rule | Parameter | Value | Agent check | Evidence required |
|---|---|---|---|---|---|
```

## 10. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [16 Ontology](./16-ontology.md) | Upstream | Uses or supplies content for this document |
| [19 Failure Taxonomy](./19-failure-taxonomy.md) | Upstream | Uses or supplies content for this document |
| [21 Business Rules](./21-business-rules.md) | Related | Rules |
| [25 Agent Catalog](./25-agent-catalog.md) | Related | RO-ALM |

## 11. Definition of done

- [ ] Site philosophy loaded into knowledge base
- [ ] Rules reviewed by control systems lead
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 12. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
