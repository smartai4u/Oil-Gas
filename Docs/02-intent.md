---
id: OGA-002
title: Intent
file: 02-intent.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Business Sponsor
approver: Design Authority
gate: G0 (Gate 0 Strategy Approval)
group: A Strategy & Business
last_reviewed: 2026-12-01
depends_on: [01-vision.md]
consumed_by: [03-business-capabilities.md, 04-requirements.md, 09-architecture.md]
---

# 02. Intent

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-002 |
| Owner | Business Sponsor |
| Approver | Design Authority |
| Governing gate | Gate 0 Strategy Approval |
| Upstream | [01 Vision](./01-vision.md) |
| Downstream | [03 Business Capabilities](./03-business-capabilities.md), [04 Requirements](./04-requirements.md), [09 Architecture](./09-architecture.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Intent turns the vision into precise, testable statements of what the programme intends each agent system to achieve, for whom, under which constraints. Spec-driven development (SDD) starts here: an intent is the input to a specification, which becomes requirements, contracts and tests.

## 2. Intent statement format

Each intent uses the form: **"For <persona>, when <trigger/situation>, the system will <outcome> within <constraint>, so that <business value>; it will never <boundary>."**

## 3. Programme intents

| Id | Intent | Persona | Boundary | Vision outcome |
|---|---|---|---|---|
| INT-01 | When a process deviation occurs, give the shift superintendent an evidence-backed briefing within 60 s (p95) | Shift Superintendent | Never change a setpoint or controller mode | O1, O4 |
| INT-02 | Daily, explain the gap between RTO targets and actual operation in USD/day with causes | Process Engineer | Never publish RTO targets | O1 |
| INT-03 | On each authorised lab result, detect giveaway and draft a blend correction for approval | Blend Engineer | Never release product; draft only | O2 |
| INT-04 | Each shift, draft a structured handover the outgoing operator edits and signs | Console Operator | Never sign on behalf of a person | O5 |
| INT-05 | During an alarm flood, rank alarms by consequence and suggest which to address first | Console Operator | Never shelve or suppress an alarm | O4 |
| INT-06 | Weekly, propose alarm-rationalisation candidates against the alarm philosophy | Control Systems Engineer | Changes go through MOC | O4 |
| INT-07 | Recommend steam/fuel-gas/power rebalancing within envelopes | Energy Engineer | No utility setpoint writes | O3 |
| INT-08 | Estimate catalyst end-of-run with confidence bands for planning | Process Engineer / Planner | No vendor commitments | O1 |
| INT-09 | Answer cross-domain requests from Planning, Maintenance and HSE supervisors | Peer supervisor agents | L0–L1 only while A2A is Preview | O1 |
| INT-10 | Stop any agent within 5 minutes on request | Agent Operations | Kill switch cannot be overridden by an agent | O6 |

## 4. Intent quality rules

- One measurable outcome and one explicit boundary per intent.
- Each intent names a persona from [07 Personas](./07-personas.md).
- Each intent maps to at least one use case in [06](./06-use-cases.md) and one requirement in [04](./04-requirements.md).
- Intents never mention a specific model; models are chosen in [48](./48-model-catalog.md).

## 5. From intent to specification (SDD chain)

```text
02 intent  ->  06 use case  ->  04 requirement (REQ-RO-nnn)  ->  26 agent contract  ->  30 evaluation case  ->  71 release gate
```

## 6. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

**INT-03 worked through.** LIMS authorises a gasoline sample with RON 95.6 against a 95.0 minimum. The Giveaway agent calculates 0.6 RON over spec on a 40 kbbl batch, retrieves the blend recipe (`blend.get_order`), and drafts a component reduction for the blend engineer to approve in Teams. Boundary: product release remains with the quality laboratory.

## 7. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Intent capture | Azure DevOps Boards / GitHub Issues | Intent as a work item linked to requirements | GA |
| Spec authoring | GitHub Spec Kit style `/specify` flow in repository | Intent becomes spec.md per agent | Open-source tooling |
| Agent instructions | Microsoft Foundry + Foundry Agent Service | Intent summarised in agent instructions | GA (hosted agents: confirm status per region) |

## 8. Template — copy and complete

```markdown
| Id | For (persona) | When (trigger) | Will (outcome) | Within (constraint) | So that (value) | Never (boundary) | Outcome ref |
|---|---|---|---|---|---|---|---|
| INT-xx | | | | | | | O? |
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [01 Vision](./01-vision.md) | Upstream | Uses or supplies content for this document |
| [03 Business Capabilities](./03-business-capabilities.md) | Downstream | Uses or supplies content for this document |
| [04 Requirements](./04-requirements.md) | Downstream | Requirements derive from intents |
| [09 Architecture](./09-architecture.md) | Downstream | Uses or supplies content for this document |
| [34 Decision Boundaries](./34-decision-boundaries.md) | Related | Boundaries become decision boundaries |

## 10. Definition of done

- [ ] Each intent has persona, trigger, measurable outcome and boundary
- [ ] Process Safety Lead has reviewed all boundaries
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
