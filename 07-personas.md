---
id: OGA-007
title: Personas
file: 07-personas.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Change & Adoption Lead
approver: Design Authority
gate: G0 (Gate 0 Strategy Approval)
group: A Strategy & Business
last_reviewed: 2026-12-01
depends_on: [03-business-capabilities.md]
consumed_by: [04-requirements.md, 06-use-cases.md, 37-conversation-protocols.md, 59-operating-model.md]
---

# 07. Personas

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-007 |
| Owner | Change & Adoption Lead |
| Approver | Design Authority |
| Governing gate | Gate 0 Strategy Approval |
| Upstream | [03 Business Capabilities](./03-business-capabilities.md) |
| Downstream | [04 Requirements](./04-requirements.md), [06 Use Cases](./06-use-cases.md), [37 Conversation Protocols](./37-conversation-protocols.md), [59 Operating Model](./59-operating-model.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Personas describe who uses or governs the agents, what they need, and how they interact. They drive conversation design ([37](./37-conversation-protocols.md)), human-in-the-loop design ([33](./33-human-in-the-loop.md)) and training.

## 2. Personas

| Persona | Context | Needs | Channel | Use cases |
|---|---|---|---|---|
| Console Operator | Runs units from the control room; 12-h shifts | Fast, trustworthy answers; less alarm noise; easy handover | Teams on control-room PC (not DCS HMI) | UC-02, UC-05, UC-08 |
| Shift Superintendent | Accountable for safe operation on shift | Situation awareness; approve L2 actions | Teams + mobile approvals | UC-01, UC-13 |
| Process Engineer | Unit performance and optimisation | Margin gap causes; catalyst forecasts | Teams, M365 Copilot, Power BI | UC-03, UC-11 |
| Blend Engineer | Product quality and blending | Giveaway detection and corrections | Teams, blend system | UC-06, UC-07 |
| Energy Engineer | Utilities and energy efficiency | Rebalancing opportunities | Teams, Power BI | UC-09 |
| Control Systems Engineer | Alarms, APC and DCS configuration | Rationalisation candidates; APC health | Teams | UC-10 |
| Operations Manager | Site performance | Multi-issue overview | M365 Copilot | UC-04 |
| Process Safety Lead | Safety governance | Boundaries enforced; evidence | Governance dashboards | Reviews |
| Agent Operations (SRE) | Runs the agent platform | Health, kill switch, incidents | Azure Monitor, Agent 365 | UC-14 |

## 3. Persona card — Console Operator

- **Goals:** keep the unit stable and on spec; avoid surprises at handover.
- **Pain points:** alarm floods, searching procedures, re-typing logs.
- **Trust triggers:** answers that cite tags and procedures; agent says *I don't know* when unsure.
- **Red lines:** nothing may touch the DCS; no extra clicks during upsets.
- **Design implication:** short answers first, evidence on expand, no more than one clarifying question.

## 4. Accessibility and working conditions

Control-room screens, gloves, noise and shift fatigue: favour large adaptive cards, short sentences, and voice-free interaction; follow WCAG 2.2 AA in Teams cards.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

During an alarm flood the Console Operator receives a ranked list of top 5 alarms with consequence and recommended first response from the alarm response manual — not a paragraph of prose.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Channels | Microsoft Copilot Studio / Microsoft 365 Copilot / Teams | Persona-specific entry points | GA |
| Identity | Microsoft Entra ID groups | Persona → role → permissions | GA |

## 7. Ontology starter entities used

`Person`, `Role`, `Shift`, `Crew`.

## 8. Template — copy and complete

```markdown
### Persona: <name>
- Role and context:
- Goals:
- Pain points:
- Decisions they own:
- Trust triggers / red lines:
- Channel and device:
- Use cases:
- Training needs:
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [03 Business Capabilities](./03-business-capabilities.md) | Upstream | Uses or supplies content for this document |
| [04 Requirements](./04-requirements.md) | Downstream | Uses or supplies content for this document |
| [06 Use Cases](./06-use-cases.md) | Downstream | Uses or supplies content for this document |
| [33 Human-in-the-Loop](./33-human-in-the-loop.md) | Related | Approver roles |
| [37 Conversation Protocols](./37-conversation-protocols.md) | Downstream | Conversation style |
| [59 Operating Model](./59-operating-model.md) | Downstream | Uses or supplies content for this document |

## 10. Definition of done

- [ ] Personas validated with at least 3 real users each
- [ ] Each persona mapped to an Entra group
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
