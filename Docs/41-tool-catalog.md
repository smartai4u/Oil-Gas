---
id: OGA-041
title: Tool Catalog
file: 41-tool-catalog.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Integration Lead
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: I MCP & Tools
last_reviewed: 2026-12-01
depends_on: [10-system-context.md, 23-data-contracts.md]
consumed_by: [26-agent-contracts.md, 39-mcp-contracts.md, 40-mcp-catalog.md, 42-tool-governance.md, 43-tool-security.md]
---

# 41. Tool Catalog

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-041 |
| Owner | Integration Lead |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [10 System Context](./10-system-context.md), [23 Data Contracts](./23-data-contracts.md) |
| Downstream | [26 Agent Contracts](./26-agent-contracts.md), [39 MCP Contracts](./39-mcp-contracts.md), [40 MCP Catalog](./40-mcp-catalog.md), [42 Tool Governance](./42-tool-governance.md), [43 Tool Security](./43-tool-security.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The tool catalog lists every tool agents can call, its server, risk tier and which agents may use it. It is the source of the permission matrix.

## 2. Tools

| Tool | Server | Purpose | Risk tier | Allowed agents |
|---|---|---|---|---|
| historian.read_tags | apim-historian-mcp | Read time-series values for tags and window | R1 | RO-SUP, RTO, APC, SGM, ENU, SHO, CAT |
| historian.get_tag_metadata | apim-historian-mcp | Tag description, units, ranges | R1 | RO-ALM |
| lims.list_samples | apim-lims-mcp | List samples by point/time | R1 | RO-SHO |
| lims.get_results | apim-lims-mcp | Authorised results for samples | R1 | RO-RTO, SGM, CAT |
| apc.list_controllers | apim-apc-rto-mcp | Controllers and status | R1 | RO-APC |
| apc.get_controller_variables | apim-apc-rto-mcp | MV/CV/DV values and limits (read) | R1 | RO-RTO, APC |
| rto.get_latest_solution | apim-apc-rto-mcp | Latest RTO solution (read) | R1 | RO-RTO, APC |
| blend.get_order | apim-blend-mcp | Blend order and recipe | R1 | RO-SGM |
| alarms.query | apim-alarms-mcp | Alarm events by unit/time | R1 | RO-SHO, ALM |
| alarms.get_statistics | apim-alarms-mcp | Alarm KPIs | R1 | RO-ALM |
| shiftlog.list_entries | apim-shiftlog-mcp | Shift log entries | R1 | RO-SHO |
| shiftlog.create_handover_draft | apim-shiftlog-mcp | Create unsigned handover draft | R2 | RO-SHO |
| rti.query_eventhouse | fabric-rti-mcp | KQL over Eventhouse (Preview) | R1 | RO-ENU |
| knowledge.search (+ named KBs) | foundry-iq | Retrieve procedures, specs, envelopes, philosophy, vendor guidance | R0 | All |
| teams.post_approval_card | teams-approvals | Post approval request card | R2 | RO-SUP, SGM |

## 3. Tool design rules

- Tools are narrow and named for the business action.
- Read tools return data age and quality flags.
- Write tools only create drafts or requests (R2) with idempotency key.
- Descriptions are evaluated (tool-call accuracy) like prompts.

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

`blend.get_order` returns recipe, target properties and status. RO-SGM cannot call `blend.update_order` because it does not exist; the draft path is the approval card.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Tool hosting | Azure API Management (MCP gateway) | Tools as MCP | GA |
| Permissions | Microsoft Entra ID + Entra Agent ID | Scopes per tool | GA |

## 6. Agent contract touchpoints

Agent → tool mapping is generated from contracts ([26](./26-agent-contracts.md)).

## 7. Template — copy and complete

```markdown
| Tool | Server | Purpose | Inputs | Outputs | Risk tier | Idempotent | Allowed agents | Data contract | Owner |
|---|---|---|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [10 System Context](./10-system-context.md) | Upstream | Uses or supplies content for this document |
| [23 Data Contracts](./23-data-contracts.md) | Upstream | Data contracts |
| [26 Agent Contracts](./26-agent-contracts.md) | Downstream | Contracts |
| [39 MCP Contracts](./39-mcp-contracts.md) | Downstream | Uses or supplies content for this document |
| [40 MCP Catalog](./40-mcp-catalog.md) | Downstream | Uses or supplies content for this document |
| [42 Tool Governance](./42-tool-governance.md) | Downstream | Uses or supplies content for this document |
| [43 Tool Security](./43-tool-security.md) | Downstream | Uses or supplies content for this document |

## 9. Definition of done

- [ ] 15 wave-1 tools catalogued
- [ ] Permission matrix diff = 0
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
