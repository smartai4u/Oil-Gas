---
id: OGA-029
title: Agent Policies
file: 29-agent-policies.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: AI Governance Lead
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: E Agents
last_reviewed: 2026-12-01
depends_on: [26-agent-contracts.md, 34-decision-boundaries.md, 42-tool-governance.md]
consumed_by: []
---

# 29. Agent Policies

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-029 |
| Owner | AI Governance Lead |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [26 Agent Contracts](./26-agent-contracts.md), [34 Decision Boundaries](./34-decision-boundaries.md), [42 Tool Governance](./42-tool-governance.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Agent policies are the runtime rules applied to every agent: autonomy, tool use, data access, content safety, escalation and kill switch. Policies are enforced by platform controls, not by agent goodwill.

## 2. Policy set

| Policy | Rule | Enforced by |
|---|---|---|
| POL-01 Autonomy | Max L2; L3/L4 not permitted in refops | Contract + workflow |
| POL-02 Tool allow-list | Only tools in contract | APIM + Entra scopes |
| POL-03 Read-only OT | No write to Level 0–2 | Network + APIM read-only-ot policy |
| POL-04 Evidence | Claims must cite evidence ids | Groundedness check |
| POL-05 Content safety | Prompt Shields on inputs and retrieved docs; harmful content filters | Azure AI Content Safety |
| POL-06 Data barrier | No trading/customer data | Purview DLP + data access |
| POL-07 Escalation | Low confidence or safety keyword → human | Workflow |
| POL-08 Rate limits | Per agent and tool | APIM rate-limit-by-key |
| POL-09 Kill switch | Disable ≤ 5 min | Feature flag + Entra disable + Agent 365 |
| POL-10 Logging | All prompts, tool calls, outputs logged | App Insights + audit store |
| POL-11 Model change | New model version requires re-evaluation | Model governance |
| POL-12 Preview | Preview features L0–L1 behind flag | Feature flags |

## 3. Escalation triggers

Safety keywords (fire, leak, H2S, trip, ESD), confidence < 0.6, conflicting evidence, data age beyond threshold, any request to change a control system.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Operator types *'H2S alarm in unit 3, what do I do?'*. POL-07 triggers: the agent shows the emergency procedure reference and says *'Follow site emergency response; contact the shift superintendent'* — no analysis delay.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Enforcement | Azure API Management (MCP gateway) | POL-02, 03, 08 | GA |
| Safety | Azure AI Content Safety (Prompt Shields, groundedness detection) | POL-05 | GA (groundedness detection: confirm) |
| Governance | Microsoft Agent 365 | POL-09, 10 | GA since 1 May 2026; several risk features Preview |
| DLP | Microsoft Purview (DSPM for AI, DLP, audit, Data Map, Unified Catalog) | POL-06 | GA (features vary) |

## 6. Template — copy and complete

```markdown
| Policy id | Statement | Applies to | Enforcement point | Test | Exception process | Owner |
|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [21 Business Rules](./21-business-rules.md) | Related | Business rules |
| [26 Agent Contracts](./26-agent-contracts.md) | Upstream | Uses or supplies content for this document |
| [34 Decision Boundaries](./34-decision-boundaries.md) | Upstream | Uses or supplies content for this document |
| [42 Tool Governance](./42-tool-governance.md) | Upstream | Tool governance |
| [60 Exception Register](./60-exception-register.md) | Related | Exceptions |

## 8. Definition of done

- [ ] Every policy has an enforcement point and test
- [ ] Kill switch drilled
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
