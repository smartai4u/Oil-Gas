---
id: OGA-036
title: Agent Collaboration
file: 36-agent-collaboration.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead AI Architect
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: G Workflows & Collaboration
last_reviewed: 2026-12-01
depends_on: [28-agent-interaction-matrix.md, 32-workflows.md, 35-agent-handoffs.md]
consumed_by: []
---

# 36. Agent Collaboration

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-036 |
| Owner | Lead AI Architect |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [28 Agent Interaction Matrix](./28-agent-interaction-matrix.md), [32 Workflows](./32-workflows.md), [35 Agent Handoffs](./35-agent-handoffs.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Describes how agents collaborate to solve problems: which orchestration patterns, how results are merged, how conflicts are resolved and how collaboration is bounded.

## 2. Collaboration patterns

| Pattern | Use | Merge rule | Example |
|---|---|---|---|
| Sequential | Fixed order where each step needs the previous output | Supervisor merges; conflicting evidence shown side by side | Plan-to-produce (OM-02), record-to-report (OM-15), turnaround phases (OM-14) |
| Concurrent | Independent checks on the same input; latency matters | Supervisor merges; conflicting evidence shown side by side | Margin gap (WF-02), LP cases (OM-01), re-supply options (OM-10) |
| Handoff | One specialist owns the answer | Supervisor merges; conflicting evidence shown side by side | Operator question (WF-01), giveaway (WF-06), detect-to-repair (OM-04) |
| Group chat | People and agents review options together | Supervisor merges; conflicting evidence shown side by side | Recovery plan review (OM-10), MOC panel (OM-05) |
| Magentic | Open-ended problem; manager plans and re-plans | Supervisor merges; conflicting evidence shown side by side | Multi-issue (WF-03), crude evaluation (OM-01), incident investigation (OM-06), polymer drift (OM-13) |
| Human-in-the-loop | Any L2 draft or request | Supervisor merges; conflicting evidence shown side by side | WF-07, WF-08, WF-09, WF-13 and every OM human decision |
| Event-driven start | A detected fact starts the work | Supervisor merges; conflicting evidence shown side by side | WF-04, WF-05, WF-06, WF-08; OM-03, OM-04, OM-07, OM-10 |

## 3. Conflict resolution

1. Prefer the specialist owning the bounded context.
2. If evidence conflicts, show both with evidence and lower confidence.
3. Never average safety-relevant numbers; escalate to human.

## 4. Bounding

Max specialists per request (default 4), max rounds for Magentic (default 6), token and time budgets per workflow, kill switch applies to whole workflow.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Multi-issue investigation (WF-03, Magentic): the supervisor's plan calls RTO, Energy and Catalyst; Catalyst finds HDS-2 WABT rising which explains extra furnace fuel flagged by Energy; the merged briefing explains one root cause rather than two problems.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Patterns | Microsoft Agent Framework 1.0 (.NET, Python) | Sequential, concurrent, handoff, group chat, Magentic | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |
| Cross-domain | A2A protocol support in Agent Framework | Peer collaboration | Programme treats as Preview until verified (finding OI-20); L0-L1 only |

## 7. Template — copy and complete

```markdown
| Scenario | Pattern | Participants | Merge rule | Conflict rule | Bounds (agents/rounds/time) | Human role |
|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [28 Agent Interaction Matrix](./28-agent-interaction-matrix.md) | Upstream | Interaction matrix |
| [32 Workflows](./32-workflows.md) | Upstream | Uses or supplies content for this document |
| [35 Agent Handoffs](./35-agent-handoffs.md) | Upstream | Uses or supplies content for this document |
| [46 Reasoning Patterns](./46-reasoning-patterns.md) | Related | Reasoning patterns |

## 9. Definition of done

- [ ] Pattern chosen per workflow with rationale
- [ ] Bounds configured
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
