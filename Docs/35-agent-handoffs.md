---
id: OGA-035
title: Agent Handoffs
file: 35-agent-handoffs.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead AI Architect
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: G Workflows & Collaboration
last_reviewed: 2026-12-01
depends_on: [32-workflows.md, 38-a2a-contracts.md]
consumed_by: [36-agent-collaboration.md, 38-a2a-contracts.md]
---

# 35. Agent Handoffs

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-035 |
| Owner | Lead AI Architect |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [32 Workflows](./32-workflows.md), [38 A2A Contracts](./38-a2a-contracts.md) |
| Downstream | [36 Agent Collaboration](./36-agent-collaboration.md), [38 A2A Contracts](./38-a2a-contracts.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Specifies how work passes between agents (and between agents and people): what context is transferred, who owns the task after transfer, and how failures are handled.

## 2. Handoff types

| Type | From → To | Mechanism | Context transferred |
|---|---|---|---|
| Delegate | Supervisor → specialist | Workflow handoff | Intent, scope, corr_id, evidence so far |
| Return | Specialist → supervisor | Workflow result | Structured result + evidence + confidence |
| Escalate | Agent → human | Teams card / request info | Summary, evidence, question |
| Cross-domain | Supervisor → peer supervisor | A2A task | Task spec, caller identity, barrier tag |
| Resume | Human → workflow | approvalDecision | Decision + comment |

## 3. Handoff envelope (standard)

```json
{
  "corr_id": "c-2026-12-01-000123",
  "traceparent": "00-<trace-id>-<span-id>-01",
  "from": "refops.refinery-ops-supervisor",
  "to": "refops.real-time-optimization",
  "intent": "explain_deviation",
  "scope": {"unit": "CDU-1", "window": "PT2H"},
  "evidence": ["tag:PI-1012"],
  "autonomy_ceiling": "L1",
  "deadline_s": 30
}
```

## 4. Rules

- Ownership is explicit: exactly one owner per task at any time.
- Autonomy ceiling never increases across a handoff.
- Handoff fails closed: on timeout the sender records EX code and continues or escalates.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

RO-SUP hands RO-RTO an intent with a 30 s deadline; RO-RTO returns at 22 s with a margin-gap explanation; RO-SUP merges it with RO-APC's result.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Handoff | Microsoft Agent Framework 1.0 (.NET, Python) | Handoff orchestration | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |
| Cross-domain | A2A protocol support in Agent Framework | A2A | Programme treats as Preview until verified (finding OI-20); L0-L1 only |
| Trace | Azure Monitor / Application Insights (OpenTelemetry) | W3C trace context | GA |

## 7. Template — copy and complete

```markdown
| Handoff id | From | To | Type | Envelope fields | Deadline | Failure behaviour | Ownership after |
|---|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [32 Workflows](./32-workflows.md) | Upstream | Uses or supplies content for this document |
| [36 Agent Collaboration](./36-agent-collaboration.md) | Downstream | Collaboration |
| [38 A2A Contracts](./38-a2a-contracts.md) | Upstream | A2A |

## 9. Definition of done

- [ ] Envelope schema published
- [ ] Correlation standard adopted (OI-23)
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
