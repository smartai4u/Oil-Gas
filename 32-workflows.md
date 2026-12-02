---
id: OGA-032
title: Workflows
file: 32-workflows.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead Solution Architect
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: G Workflows & Collaboration
last_reviewed: 2026-12-01
depends_on: [25-agent-catalog.md, 33-human-in-the-loop.md, 34-decision-boundaries.md]
consumed_by: [35-agent-handoffs.md, 36-agent-collaboration.md, 46-reasoning-patterns.md]
---

# 32. Workflows

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-032 |
| Owner | Lead Solution Architect |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [25 Agent Catalog](./25-agent-catalog.md), [33 Human-in-the-Loop](./33-human-in-the-loop.md), [34 Decision Boundaries](./34-decision-boundaries.md) |
| Downstream | [35 Agent Handoffs](./35-agent-handoffs.md), [36 Agent Collaboration](./36-agent-collaboration.md), [46 Reasoning Patterns](./46-reasoning-patterns.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Catalogues the workflows that connect agents, people and systems — 14 Refinery Operations workflows and 16 end-to-end operating-model workflows — with their trigger, orchestration pattern, human gates and autonomy. Detailed step specifications are maintained in SD-005 / SD-006.

## 2. Refinery Operations workflows

| Id | Workflow | Trigger | Pattern | Human gate | Autonomy |
|---|---|---|---|---|---|
| WF-01 | Operator question to briefing | Chat message in Microsoft Teams or Microsoft 365 Copilot addressed to the Refinery Ops Supervisor | Handoff (single specialist) - Agent Framework handoff orchestration | None (L0 to L1) | L1 |
| WF-02 | Margin-gap investigation | Chat request or processDeviation event on a margin-relevant variable | Concurrent (RTO and APC in parallel) - Agent Framework concurrent orchestration | Shift Superintendent, only if a shift instruction draft is requested | L2 (draft only) |
| WF-03 | Multi-issue investigation | Chat request spanning several intents (for example energy, giveaway and catalyst on one unit) | Magentic (manager plans and calls several specialists) | Per specialist L2 step | L2 (draft only) |
| WF-04 | Process deviation response | processDeviation event (Fabric Real-Time Intelligence rule over the Eventhouse) | Handoff or concurrent per routing table | Per specialist L2 step | L1 |
| WF-05 | Alarm-flood deferral | alarmFlood event from the alarm journal | Rule inside supervisor step S2 | None | L0 |
| WF-06 | Lab result giveaway check | labResultAuthorised event from LIMS | Handoff (SGM may call CAT in-process) | None at L1 | L1 |
| WF-07 | Blend adjustment with MOC or shift instruction draft | From WF-06 or chat | Handoff plus human gate (Agent Framework request/response pause) | Shift Superintendent | L2 (draft only) |
| WF-08 | Shift handover draft | shiftChange event or chat | Handoff | Outgoing Shift Supervisor publishes | L2 (draft only) |
| WF-09 | Energy rebalancing recommendation | Chat or processDeviation on a utilities variable | Handoff plus human gate | Shift Superintendent | L2 (draft only) |
| WF-10 | Alarm rationalisation review | Chat from the Alarm Management Lead | Handoff | None (L1 cap) | L1 |
| WF-11 | Catalyst end-of-run estimate | Chat or in-process call from SGM | Handoff | None (L1 cap) | L1 |
| WF-12 | Cross-domain request | A2A task from plan, maint or hse supervisor | A2A task to supervisor, then WF-01 path | INPUT_REQUIRED for any L2 step | L1 (A2A packages Preview: L0 to L1 only) |
| WF-13 | Approval decision handling | approvalDecision event or 60-minute timer | Human-in-the-loop (checkpoint resume) | Named approver | L2 (draft only) |
| WF-14 | Agent disable (kill switch) | Operator or platform request; automated alert | Platform control | Agent Platform Owner | Not applicable |

## 3. WF-04 Process deviation response — step specification

| # | Actor | Step | Input | Output | Exception |
|---|---|---|---|---|---|
| 1 | RO-SUP | Receive processDeviation; validate schema; de-duplicate | Event Hubs (Kafka endpoint); AsyncAPI schema | Accepted event | Invalid: dead-letter and alert |
| 2 | RO-SUP | S2 Check alarm-flood state on the affected console | alarms.get_statistics | Flood flag | Flood: WF-05 |
| 3 | RO-SUP | S3 Route by variable class (quality, margin, utilities, catalyst) | Routing table | Task to specialist(s) | - |
| 4 | RO-SGM | Specialist analyses deviation (example: quality variable) | lims.get_results; historian.read_tags | Cause and recommendation | - |
| 5 | RO-SUP | S4 Merge and verify; S6 respond to console owner and record | Teams; audit store | Briefing; audit | - |

## 4. End-to-end operating-model workflows

| Id | Workflow | Value-stream owner | Pattern |
|---|---|---|---|
| OM-01 | Opportunity crude: evaluate-to-commit | VP Supply & Trading with Refinery Planning Manager | Magentic in planning; concurrent LP cases; A2A to refops, trading and HSE |
| OM-02 | Plan-to-produce | Refinery Planning Manager | Sequential in planning; A2A to refops; events for plan-vs-actual |
| OM-03 | Blend-to-release-to-ship | Blending and Quality Lead | Handoff in refops; events to supply and commercial |
| OM-04 | Detect-to-repair | Maintenance Manager | Handoff in maintenance; A2A to refops and HSE; events |
| OM-05 | Change-to-approve (MOC) | MOC Authority | Concurrent reviews; group chat for panel; human approval |
| OM-06 | Incident-to-learning | HSE Manager | Magentic in HSE; A2A evidence requests |
| OM-07 | Flare-to-disclosure | Sustainability Controller | Events plus sequential calculation |
| OM-08 | Energy-to-carbon optimisation | Utilities Lead with Decarbonization Lead | Concurrent options; A2A between refops and low-carbon |
| OM-09 | Co-processing molecule-to-credit | Low-Carbon Fuels Manager | Sequential with events |
| OM-10 | Disruption-to-recovery | Supply Chain Director | Handoff for exception; concurrent re-supply options; group chat for planner review |
| OM-11 | Price-to-pump | Retail Pricing Manager | Handoff in retail; events |
| OM-12 | Quote-to-cash (B2B) | Commercial Director | Concurrent checks; sequential order-to-cash |
| OM-13 | Feedstock-to-polymer integration | Petrochemicals Operations Manager | Magentic in petchem; A2A to planning and refops |
| OM-14 | Turnaround plan-to-restart | Turnaround Manager | Sequential phases; checkpointed long-running workflow |
| OM-15 | Record-to-report (month-end close) | Financial Controller | Sequential with concurrent reconciliations |
| OM-16 | Govern-to-operate (agent lifecycle) | Agent Platform Owner | Platform control; events |

## 5. Orchestration patterns used

| Pattern | When | Examples |
|---|---|---|
| Sequential | Fixed order where each step needs the previous output | Plan-to-produce (OM-02), record-to-report (OM-15), turnaround phases (OM-14) |
| Concurrent | Independent checks on the same input; latency matters | Margin gap (WF-02), LP cases (OM-01), re-supply options (OM-10) |
| Handoff | One specialist owns the answer | Operator question (WF-01), giveaway (WF-06), detect-to-repair (OM-04) |
| Group chat | People and agents review options together | Recovery plan review (OM-10), MOC panel (OM-05) |
| Magentic | Open-ended problem; manager plans and re-plans | Multi-issue (WF-03), crude evaluation (OM-01), incident investigation (OM-06), polymer drift (OM-13) |
| Human-in-the-loop | Any L2 draft or request | WF-07, WF-08, WF-09, WF-13 and every OM human decision |
| Event-driven start | A detected fact starts the work | WF-04, WF-05, WF-06, WF-08; OM-03, OM-04, OM-07, OM-10 |

## 6. Workflow standards

- Built as Agent Framework graph workflows with checkpoints (stable executor ids, serialisable state).
- Each human gate: approver role, channel, timeout (default 60 min), expiry action.
- Each step: owning agent, tool calls, outputs, exception code EX-nn.
- Each workflow: SLO, success definition, and ≥ 149 test runs before G6.

## 7. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

WF-04 runs concurrent specialists (RTO, APC) after the supervisor classifies the deviation; if APC is unavailable the workflow continues with RTO evidence and marks the APC section *'unavailable — tool timeout'* (exception EX-03).

## 8. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Workflow engine | Microsoft Agent Framework 1.0 (.NET, Python) | Graph workflows, 5 orchestration patterns, checkpoints, HITL | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |
| Triggers | Fabric Activator / Event Hubs | Event-driven starts | GA |
| Approvals | Teams adaptive cards | Human gates | GA |

## 9. Agent contract touchpoints

Every step names the agent whose contract allows the action; supervisor steps S1–S6 are defined in the RO supervisor `workflow.yaml`.

## 10. Template — copy and complete

```markdown
### WF-xx <name>
| Field | Value |
|---|---|
| Owner | |
| Trigger | |
| Preconditions | |
| Pattern | |
| Human gate (role, channel, timeout, expiry) | |
| Autonomy | |
| SLO | |
| Exceptions | |

| # | Actor | Step | Input | Output | Exception |
|---|---|---|---|---|---|
```

## 11. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [25 Agent Catalog](./25-agent-catalog.md) | Upstream | Uses or supplies content for this document |
| [33 Human-in-the-Loop](./33-human-in-the-loop.md) | Upstream | Human gates |
| [34 Decision Boundaries](./34-decision-boundaries.md) | Upstream | Uses or supplies content for this document |
| [35 Agent Handoffs](./35-agent-handoffs.md) | Downstream | Handoffs |
| [36 Agent Collaboration](./36-agent-collaboration.md) | Downstream | Collaboration |
| [46 Reasoning Patterns](./46-reasoning-patterns.md) | Downstream | Uses or supplies content for this document |

## 12. Definition of done

- [ ] Every agent participates in ≥ 1 workflow (97/97 coverage)
- [ ] Every human gate has timeout and expiry
- [ ] Every workflow has tests
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 13. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
