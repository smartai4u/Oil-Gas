---
id: OGA-026
title: Agent Contracts
file: 26-agent-contracts.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead AI Architect
approver: Design Authority + Process Safety Lead
gate: G2 (Gate 2 Spec Readiness)
group: E Agents
last_reviewed: 2026-12-01
depends_on: [25-agent-catalog.md, 34-decision-boundaries.md, 41-tool-catalog.md]
consumed_by: [27-agent-memory.md, 29-agent-policies.md, 30-agent-evaluation-cases.md, 38-a2a-contracts.md, 45-prompts.md]
---

# 26. Agent Contracts

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-026 |
| Owner | Lead AI Architect |
| Approver | Design Authority + Process Safety Lead |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [25 Agent Catalog](./25-agent-catalog.md), [34 Decision Boundaries](./34-decision-boundaries.md), [41 Tool Catalog](./41-tool-catalog.md) |
| Downstream | [27 Agent Memory](./27-agent-memory.md), [29 Agent Policies](./29-agent-policies.md), [30 Agent Evaluation Cases](./30-agent-evaluation-cases.md), [38 A2A Contracts](./38-a2a-contracts.md), [45 Prompts](./45-prompts.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Agent contracts are the binding specification of each agent: purpose, autonomy, tools, inbound callers, outputs, quality thresholds, SLOs and traced requirements. CI fails if the deployed agent, permission matrix or tool allow-list diverges from its contract.

## 2. Contract schema (programme convention)

| Section | Content | Validated by |
|---|---|---|
| metadata | id, version, owners, wave | Schema lint |
| purpose / out_of_scope | What it does and never does | Design review |
| autonomy | initial, max, actions, human gates, forbidden actions | Policy test + evaluation |
| tools | allowed / denied | APIM policy + permission matrix diff |
| a2a | inbound callers | A2A gateway allow-list |
| outputs | schema + required fields | JSON-schema test |
| quality / slo | thresholds | Evaluation + monitoring |
| traces_to | REQ ids | Traceability check |

## 3. Refinery Operations contracts

### RO-SUP — Refinery Ops Supervisor

```yaml
apiVersion: downstream.agents/v1
kind: AgentContract
metadata:
  id: refops.refinery-ops-supervisor
  name: Refinery Ops Supervisor
  version: 1.0.0
  subdomain: refinery-operations-and-process-optimisation
  owner: {business: <named business owner>, technical: Refinery Ops Agent Platform Team, process_safety_reviewer: Process Safety Lead}
  build_wave: 0
purpose: >-
  Single entry point for refinery-operations questions and events; plans, routes, merges specialist answers into one evidence-backed briefing; manages approvals
autonomy:
  initial: L1
  max: L2
  actions:
  - id: analyse_and_explain
    level: L0
  - id: recommend
    level: L1
  - id: request_approval
    level: L2
    human_gate: {approver_role: Shift Superintendent or delegated engineer, channel: Teams adaptive card, timeout_minutes: 60, on_timeout: expire_request}
  forbidden_actions: [write_setpoint, change_apc_limits, change_controller_mode, publish_rto_targets, bypass_or_read_sis_logic, release_product]
tools:
  allowed:
    - historian.read_tags
    - knowledge.search
    - knowledge.operating-procedures
    - teams.post_approval_card
  denied: [all tools not listed, any SIS or Level 0-2 endpoint, trading-context data]
a2a:
  inbound_callers:
    - plan.margin-planning-supervisor
    - maint.reliability-supervisor
    - hse.hse-supervisor
outputs:
  schema: ./schemas/refinery-ops-supervisor-result.schema.json
  required_fields: [summary, recommendations, evidence, confidence, data_age]
quality:
  groundedness: ">0.95"
  accuracy: ">0.95"
  hallucination: "<0.03"
  tool_success: ">0.99"
slo: {latency_p95_s: 60}
kpi: "Briefing p95 <= 60 s; routing accuracy >= 0.95"
evaluation: ./eval.yaml
traces_to: [REQ-RO-001, REQ-RO-002, REQ-RO-003, REQ-RO-012, REQ-RO-014, REQ-RO-015, REQ-RO-016, REQ-RO-017, REQ-RO-018, REQ-RO-019, REQ-RO-020]
```

### RO-RTO — Real-Time Optimization

```yaml
apiVersion: downstream.agents/v1
kind: AgentContract
metadata:
  id: refops.real-time-optimization
  name: Real-Time Optimization
  version: 1.0.0
  subdomain: refinery-operations-and-process-optimisation
  owner: {business: <named business owner>, technical: Refinery Ops Agent Platform Team, process_safety_reviewer: Process Safety Lead}
  build_wave: 3
purpose: >-
  Explains RTO solutions, finds margin gaps between RTO targets and actual operation, and recommends targets for engineer review
autonomy:
  initial: L1
  max: L2
  actions:
  - id: analyse_and_explain
    level: L0
  - id: recommend
    level: L1
  - id: request_approval
    level: L2
    human_gate: {approver_role: Shift Superintendent or delegated engineer, channel: Teams adaptive card, timeout_minutes: 60, on_timeout: expire_request}
  forbidden_actions: [write_setpoint, change_apc_limits, change_controller_mode, publish_rto_targets, bypass_or_read_sis_logic, release_product]
tools:
  allowed:
    - rto.get_latest_solution
    - apc.get_controller_variables
    - historian.read_tags
    - lims.get_results
    - knowledge.search
    - knowledge.operating-envelopes
  denied: [all tools not listed, any SIS or Level 0-2 endpoint, trading-context data]
a2a:
  inbound_callers:
    - refops.refinery-ops-supervisor
outputs:
  schema: ./schemas/real-time-optimization-result.schema.json
  required_fields: [summary, recommendations, evidence, confidence, data_age]
quality:
  groundedness: ">0.95"
  accuracy: ">0.95"
  hallucination: "<0.03"
  tool_success: ">0.99"
slo: {latency_p95_s: 30}
kpi: "Margin gap explained (USD/day) with evidence"
evaluation: ./eval.yaml
traces_to: [REQ-RO-004, REQ-RO-014, REQ-RO-015, REQ-RO-016, REQ-RO-017, REQ-RO-018, REQ-RO-019, REQ-RO-020]
```

### RO-APC — APC/RTO Orchestrator

```yaml
apiVersion: downstream.agents/v1
kind: AgentContract
metadata:
  id: refops.apc-rto-orchestrator
  name: APC/RTO Orchestrator
  version: 1.0.0
  subdomain: refinery-operations-and-process-optimisation
  owner: {business: <named business owner>, technical: Refinery Ops Agent Platform Team, process_safety_reviewer: Process Safety Lead}
  build_wave: 3
purpose: >-
  Monitors APC service factor and constraint status; explains controller behaviour; recommends limit reviews (never changes them)
autonomy:
  initial: L1
  max: L1
  actions:
  - id: analyse_and_explain
    level: L0
  - id: recommend
    level: L1
  forbidden_actions: [write_setpoint, change_apc_limits, change_controller_mode, publish_rto_targets, bypass_or_read_sis_logic, release_product]
tools:
  allowed:
    - apc.list_controllers
    - apc.get_controller_variables
    - rto.get_latest_solution
    - historian.read_tags
    - knowledge.search
    - knowledge.operating-procedures
  denied: [all tools not listed, any SIS or Level 0-2 endpoint, trading-context data]
a2a:
  inbound_callers:
    - refops.refinery-ops-supervisor
outputs:
  schema: ./schemas/apc-rto-orchestrator-result.schema.json
  required_fields: [summary, recommendations, evidence, confidence, data_age]
quality:
  groundedness: ">0.95"
  accuracy: ">0.95"
  hallucination: "<0.03"
  tool_success: ">0.99"
slo: {latency_p95_s: 30}
kpi: "APC service factor visibility; limit-review recommendations"
evaluation: ./eval.yaml
traces_to: [REQ-RO-005, REQ-RO-014, REQ-RO-015, REQ-RO-016, REQ-RO-017, REQ-RO-018, REQ-RO-019, REQ-RO-020]
```

### RO-SGM — Spec Giveaway Minimizer

```yaml
apiVersion: downstream.agents/v1
kind: AgentContract
metadata:
  id: refops.spec-giveaway-minimizer
  name: Spec Giveaway Minimizer
  version: 1.0.0
  subdomain: refinery-operations-and-process-optimisation
  owner: {business: <named business owner>, technical: Refinery Ops Agent Platform Team, process_safety_reviewer: Process Safety Lead}
  build_wave: 1
purpose: >-
  Detects quality giveaway against specification (octane, RVP, sulphur, flash, cloud point) and drafts blend adjustments for approval
autonomy:
  initial: L1
  max: L2
  actions:
  - id: analyse_and_explain
    level: L0
  - id: recommend
    level: L1
  - id: request_approval
    level: L2
    human_gate: {approver_role: Shift Superintendent or delegated engineer, channel: Teams adaptive card, timeout_minutes: 60, on_timeout: expire_request}
  forbidden_actions: [write_setpoint, change_apc_limits, change_controller_mode, publish_rto_targets, bypass_or_read_sis_logic, release_product]
tools:
  allowed:
    - historian.read_tags
    - lims.get_results
    - blend.get_order
    - knowledge.product_specs
    - teams.post_approval_card
  denied: [all tools not listed, any SIS or Level 0-2 endpoint, trading-context data]
a2a:
  inbound_callers:
    - refops.refinery-ops-supervisor
    - plan.product-blend-optimization
outputs:
  schema: ./schemas/spec-giveaway-minimizer-result.schema.json
  required_fields: [summary, recommendations, evidence, confidence, data_age]
quality:
  groundedness: ">0.95"
  accuracy: ">0.95"
  hallucination: "<0.03"
  tool_success: ">0.99"
slo: {latency_p95_s: 30}
kpi: "Giveaway reduction (e.g. octane-barrels/day)"
evaluation: ./eval.yaml
traces_to: [REQ-RO-006, REQ-RO-007, REQ-RO-014, REQ-RO-015, REQ-RO-016, REQ-RO-017, REQ-RO-018, REQ-RO-019, REQ-RO-020]
```

### RO-ENU — Energy & Utilities

```yaml
apiVersion: downstream.agents/v1
kind: AgentContract
metadata:
  id: refops.energy-and-utilities
  name: Energy & Utilities
  version: 1.0.0
  subdomain: refinery-operations-and-process-optimisation
  owner: {business: <named business owner>, technical: Refinery Ops Agent Platform Team, process_safety_reviewer: Process Safety Lead}
  build_wave: 2
purpose: >-
  Tracks energy intensity, steam/fuel-gas/power balance and recommends rebalancing within operating envelopes
autonomy:
  initial: L1
  max: L2
  actions:
  - id: analyse_and_explain
    level: L0
  - id: recommend
    level: L1
  - id: request_approval
    level: L2
    human_gate: {approver_role: Shift Superintendent or delegated engineer, channel: Teams adaptive card, timeout_minutes: 60, on_timeout: expire_request}
  forbidden_actions: [write_setpoint, change_apc_limits, change_controller_mode, publish_rto_targets, bypass_or_read_sis_logic, release_product]
tools:
  allowed:
    - historian.read_tags
    - rti.query_eventhouse
    - knowledge.search
    - knowledge.energy-targets
    - knowledge.operating-envelopes
  denied: [all tools not listed, any SIS or Level 0-2 endpoint, trading-context data]
a2a:
  inbound_callers:
    - refops.refinery-ops-supervisor
outputs:
  schema: ./schemas/energy-and-utilities-result.schema.json
  required_fields: [summary, recommendations, evidence, confidence, data_age]
quality:
  groundedness: ">0.95"
  accuracy: ">0.95"
  hallucination: "<0.03"
  tool_success: ">0.99"
slo: {latency_p95_s: 30}
kpi: "Energy intensity index; fuel-gas and steam balance deviation"
evaluation: ./eval.yaml
traces_to: [REQ-RO-011, REQ-RO-014, REQ-RO-015, REQ-RO-016, REQ-RO-017, REQ-RO-018, REQ-RO-019, REQ-RO-020]
```

### RO-SHO — Shift Handover

```yaml
apiVersion: downstream.agents/v1
kind: AgentContract
metadata:
  id: refops.shift-handover
  name: Shift Handover
  version: 1.0.0
  subdomain: refinery-operations-and-process-optimisation
  owner: {business: <named business owner>, technical: Refinery Ops Agent Platform Team, process_safety_reviewer: Process Safety Lead}
  build_wave: 1
purpose: >-
  Drafts structured shift handover from logs, alarms, lab samples and process data for the outgoing operator to edit and sign
autonomy:
  initial: L1
  max: L2
  actions:
  - id: analyse_and_explain
    level: L0
  - id: recommend
    level: L1
  - id: request_approval
    level: L2
    human_gate: {approver_role: Shift Superintendent or delegated engineer, channel: Teams adaptive card, timeout_minutes: 60, on_timeout: expire_request}
  forbidden_actions: [write_setpoint, change_apc_limits, change_controller_mode, publish_rto_targets, bypass_or_read_sis_logic, release_product]
tools:
  allowed:
    - shiftlog.list_entries
    - shiftlog.create_handover_draft
    - alarms.query
    - historian.read_tags
    - lims.list_samples
    - knowledge.search
    - knowledge.operating-procedures
  denied: [all tools not listed, any SIS or Level 0-2 endpoint, trading-context data]
a2a:
  inbound_callers:
    - refops.refinery-ops-supervisor
outputs:
  schema: ./schemas/shift-handover-result.schema.json
  required_fields: [summary, recommendations, evidence, confidence, data_age]
quality:
  groundedness: ">0.95"
  accuracy: ">0.95"
  hallucination: "<0.03"
  tool_success: ">0.99"
slo: {latency_p95_s: 30}
kpi: "Handover preparation time; handover completeness score"
evaluation: ./eval.yaml
traces_to: [REQ-RO-008, REQ-RO-014, REQ-RO-015, REQ-RO-016, REQ-RO-017, REQ-RO-018, REQ-RO-019, REQ-RO-020]
```

### RO-ALM — Alarm Rationalization

```yaml
apiVersion: downstream.agents/v1
kind: AgentContract
metadata:
  id: refops.alarm-rationalization
  name: Alarm Rationalization
  version: 1.0.0
  subdomain: refinery-operations-and-process-optimisation
  owner: {business: <named business owner>, technical: Refinery Ops Agent Platform Team, process_safety_reviewer: Process Safety Lead}
  build_wave: 1
purpose: >-
  Analyses alarm floods, chattering and standing alarms against the alarm philosophy (ISA-18.2 / IEC 62682) and proposes rationalisation candidates
autonomy:
  initial: L1
  max: L1
  actions:
  - id: analyse_and_explain
    level: L0
  - id: recommend
    level: L1
  forbidden_actions: [write_setpoint, change_apc_limits, change_controller_mode, publish_rto_targets, bypass_or_read_sis_logic, release_product]
tools:
  allowed:
    - alarms.get_statistics
    - alarms.query
    - historian.get_tag_metadata
    - knowledge.search
    - knowledge.alarm-philosophy
  denied: [all tools not listed, any SIS or Level 0-2 endpoint, trading-context data]
a2a:
  inbound_callers:
    - refops.refinery-ops-supervisor
outputs:
  schema: ./schemas/alarm-rationalization-result.schema.json
  required_fields: [summary, recommendations, evidence, confidence, data_age]
quality:
  groundedness: ">0.95"
  accuracy: ">0.95"
  hallucination: "<0.03"
  tool_success: ">0.99"
slo: {latency_p95_s: 30}
kpi: "Alarms per operator per 10 min; standing/chattering alarm counts"
evaluation: ./eval.yaml
traces_to: [REQ-RO-009, REQ-RO-010, REQ-RO-014, REQ-RO-015, REQ-RO-016, REQ-RO-017, REQ-RO-018, REQ-RO-019, REQ-RO-020]
```

### RO-CAT — Catalyst Performance

```yaml
apiVersion: downstream.agents/v1
kind: AgentContract
metadata:
  id: refops.catalyst-performance
  name: Catalyst Performance
  version: 1.0.0
  subdomain: refinery-operations-and-process-optimisation
  owner: {business: <named business owner>, technical: Refinery Ops Agent Platform Team, process_safety_reviewer: Process Safety Lead}
  build_wave: 2
purpose: >-
  Tracks catalyst activity/deactivation (WABT, delta-P, conversion) and estimates end-of-run for planning
autonomy:
  initial: L1
  max: L1
  actions:
  - id: analyse_and_explain
    level: L0
  - id: recommend
    level: L1
  forbidden_actions: [write_setpoint, change_apc_limits, change_controller_mode, publish_rto_targets, bypass_or_read_sis_logic, release_product]
tools:
  allowed:
    - historian.read_tags
    - lims.get_results
    - knowledge.search
    - knowledge.catalyst-vendor-guidance
    - knowledge.operating-envelopes
  denied: [all tools not listed, any SIS or Level 0-2 endpoint, trading-context data]
a2a:
  inbound_callers:
    - refops.refinery-ops-supervisor
outputs:
  schema: ./schemas/catalyst-performance-result.schema.json
  required_fields: [summary, recommendations, evidence, confidence, data_age]
quality:
  groundedness: ">0.95"
  accuracy: ">0.95"
  hallucination: "<0.03"
  tool_success: ">0.99"
slo: {latency_p95_s: 30}
kpi: "End-of-run estimate error; deactivation trend"
evaluation: ./eval.yaml
traces_to: [REQ-RO-013, REQ-RO-014, REQ-RO-015, REQ-RO-016, REQ-RO-017, REQ-RO-018, REQ-RO-019, REQ-RO-020]
```

## 4. Contract versioning

SemVer: MAJOR for autonomy, tool or output-schema change; MINOR for new capability; PATCH for prompt wording. MAJOR/MINOR need re-certification ([71](./71-release-gates.md)).

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Raising RO-ENU from L1 to L2 is a MAJOR change: contract 2.0.0, Process Safety Lead approval, 90-day production record (autonomy-ladder promotion rule), full evaluation and certification.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Contract storage | GitHub repository `/contracts` | YAML per agent | GA |
| Enforcement | Azure API Management (MCP gateway) | Tool allow-lists | GA |
| Identity | Microsoft Entra ID + Entra Agent ID | Scopes per contract | GA |

## 7. Agent contract touchpoints

This document **is** the contract set; see also [29](./29-agent-policies.md) and [38](./38-a2a-contracts.md).

## 8. Template — copy and complete

```yaml
apiVersion: downstream.agents/v1
kind: AgentContract
metadata: {id: , name: , version: , subdomain: , owner: {business: , technical: , process_safety_reviewer: }, build_wave: }
purpose: 
out_of_scope: []
autonomy: {initial: , max: , actions: [], forbidden_actions: []}
tools: {allowed: [], denied: []}
a2a: {inbound_callers: []}
outputs: {schema: , required_fields: []}
quality: {groundedness: , accuracy: , hallucination: , tool_success: }
slo: {}
evaluation: 
traces_to: []
```

## 9. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [25 Agent Catalog](./25-agent-catalog.md) | Upstream | Uses or supplies content for this document |
| [27 Agent Memory](./27-agent-memory.md) | Downstream | Uses or supplies content for this document |
| [29 Agent Policies](./29-agent-policies.md) | Downstream | Policies |
| [30 Agent Evaluation Cases](./30-agent-evaluation-cases.md) | Downstream | Evaluation cases |
| [34 Decision Boundaries](./34-decision-boundaries.md) | Upstream | Uses or supplies content for this document |
| [38 A2A Contracts](./38-a2a-contracts.md) | Downstream | Uses or supplies content for this document |
| [41 Tool Catalog](./41-tool-catalog.md) | Upstream | Tools |
| [45 Prompts](./45-prompts.md) | Downstream | Uses or supplies content for this document |

## 10. Definition of done

- [ ] 8 RO contracts complete
- [ ] Permission matrix generated from contracts with zero diff
- [ ] Business owner names filled
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 11. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
