---
id: OGA-040
title: MCP Catalog
file: 40-mcp-catalog.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Integration Lead
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: I MCP & Tools
last_reviewed: 2026-12-01
depends_on: [10-system-context.md, 41-tool-catalog.md]
consumed_by: [39-mcp-contracts.md]
---

# 40. MCP Catalog

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-040 |
| Owner | Integration Lead |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [10 System Context](./10-system-context.md), [41 Tool Catalog](./41-tool-catalog.md) |
| Downstream | [39 MCP Contracts](./39-mcp-contracts.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The MCP catalog lists every MCP server available to agents, with owner, backing system, status and environments.

## 2. MCP servers (Refinery Operations)

| Server | Backing system | Tools (risk tier) | Implementation | Status |
|---|---|---|---|---|
| apim-historian-mcp | Process historian (e.g. AVEVA PI) via REST | historian.read_tags (R1); historian.get_tag_metadata (R1) | Azure API Management MCP | GA |
| apim-lims-mcp | LIMS | lims.list_samples (R1); lims.get_results (R1) | Azure API Management MCP | GA |
| apim-apc-rto-mcp | APC / RTO read replica | apc.list_controllers (R1); apc.get_controller_variables (R1); rto.get_latest_solution (R1) | Azure API Management MCP | GA |
| apim-blend-mcp | Blend management system | blend.get_order (R1) | Azure API Management MCP | GA |
| apim-alarms-mcp | Alarm journal | alarms.query (R1); alarms.get_statistics (R1) | Azure API Management MCP | GA |
| apim-shiftlog-mcp | Electronic shift log | shiftlog.list_entries (R1); shiftlog.create_handover_draft (R2) | Azure API Management MCP | GA |
| fabric-rti-mcp | Fabric Real-Time Intelligence Eventhouse | rti.query_eventhouse (R1) | Fabric RTI MCP server | Preview: feature flag, L0-L1 only |
| foundry-iq | Foundry IQ knowledge bases | knowledge.search (R0) and named knowledge bases | Foundry IQ (Azure AI Search) | GA (knowledge base); some knowledge sources Preview |
| teams-approvals | Microsoft Teams approvals | teams.post_approval_card (R2) | Teams / Power Automate approvals | GA |

## 3. Risk tiers

R0 read non-sensitive · R1 read operational · R2 create draft/request (no execution) · R3 execute — **none exist in refops**.

## 4. Onboarding a new server

Request → owner & backing system → OpenAPI → risk tiering → APIM policies → security review → contract tests → catalog entry → permission matrix update → evaluation impact.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Fabric RTI MCP is Preview: registered with status *Preview*, flag `ff.rti-mcp` off in prod by default, allowed only for RO-ENU at L0–L1; fallback is the historian tool for the same tags.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Servers | Azure API Management (MCP gateway) | 6 APIM-hosted servers | GA |
| Real-time | Fabric RTI MCP server | Eventhouse KQL | Preview |
| Knowledge | Foundry IQ (Azure AI Search agentic retrieval) | knowledge.* tools | GA core; Fabric Ontology knowledge source Preview (API 2026-11-01-preview) |

## 7. Template — copy and complete

```markdown
| Server id | Backing system | Owner | Transport | Tools | Highest risk tier | Status | Envs | Feature flag | Fallback |
|---|---|---|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [10 System Context](./10-system-context.md) | Upstream | Uses or supplies content for this document |
| [39 MCP Contracts](./39-mcp-contracts.md) | Downstream | Contracts |
| [41 Tool Catalog](./41-tool-catalog.md) | Upstream | Uses or supplies content for this document |
| [42 Tool Governance](./42-tool-governance.md) | Related | Governance |

## 9. Definition of done

- [ ] Every server has owner and status
- [ ] No R3 tools in refops
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
