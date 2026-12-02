---
id: OGA-037
title: Conversation Protocols
file: 37-conversation-protocols.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Experience Lead
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: G Workflows & Collaboration
last_reviewed: 2026-12-01
depends_on: [07-personas.md, 33-human-in-the-loop.md]
consumed_by: []
---

# 37. Conversation Protocols

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-037 |
| Owner | Experience Lead |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [07 Personas](./07-personas.md), [33 Human-in-the-Loop](./33-human-in-the-loop.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Defines how agents converse with people: tone, structure, clarification, confidence, refusals, and channel-specific formats.

## 2. Response structure

1. **Answer first** (one or two sentences).
2. **Recommendation** (if any) with autonomy level.
3. **Evidence** (ids, data age).
4. **Confidence** (High/Medium/Low with reason).
5. **Next step / who decides**.

## 3. Conversation rules

| Rule | Detail |
|---|---|
| Clarify once | At most one clarifying question; otherwise state assumption |
| Say I don't know | When evidence insufficient |
| No anthropomorphism | No claims of feelings or certainty beyond evidence |
| Units | Site units; state unit always |
| Safety first | Emergency keywords → procedure reference + human contact immediately |
| Language | Site language(s); glossary terms |
| Refusal | Explain boundary and who can act |

## 4. Channel formats

Teams chat: adaptive card ≤ 10 lines + expandable evidence. M365 Copilot: same structure. Email digests: daily summaries only.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Q: *'Is FCC-1 giving away octane?'* A: *'Yes — about 0.4 RON above the 95.0 minimum on the last two batches (S-88401, S-88412). Recommendation (L1): review reformate share; draft available on request. Confidence: High (authorised lab results, 2 h old). Decision: Blend Engineer.'*

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Channel | Microsoft Copilot Studio / Microsoft 365 Copilot / Teams | Chat, cards | GA |
| Content safety | Azure AI Content Safety (Prompt Shields, groundedness detection) | Input/output filters | GA (groundedness detection: confirm) |

## 7. Template — copy and complete

```markdown
| Protocol element | Rule | Example good | Example bad |
|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [07 Personas](./07-personas.md) | Upstream | Personas |
| [33 Human-in-the-Loop](./33-human-in-the-loop.md) | Upstream | Uses or supplies content for this document |
| [45 Prompts](./45-prompts.md) | Related | Prompts |

## 9. Definition of done

- [ ] Tested with operators in usability sessions
- [ ] Card templates accessible (WCAG 2.2 AA)
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
