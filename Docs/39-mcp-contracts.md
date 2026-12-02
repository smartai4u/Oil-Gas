---
id: OGA-039
title: MCP Contracts
file: 39-mcp-contracts.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Integration Lead
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: I MCP & Tools
last_reviewed: 2026-12-01
depends_on: [40-mcp-catalog.md, 41-tool-catalog.md, 43-tool-security.md]
consumed_by: []
---

# 39. MCP Contracts

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-039 |
| Owner | Integration Lead |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [40 MCP Catalog](./40-mcp-catalog.md), [41 Tool Catalog](./41-tool-catalog.md), [43 Tool Security](./43-tool-security.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

MCP contracts define, for each MCP server, its transport, authentication, tool schemas, error model, rate limits and versioning so that agents and servers can evolve independently.

## 2. Contract elements

| Element | Standard |
|---|---|
| Transport | Streamable HTTP via Azure API Management |
| Auth | OAuth 2.x bearer from Entra (agent identity); validate-jwt at APIM |
| Tool schema | JSON Schema input/output; descriptions written for the model |
| Errors | Structured error {code, message, retryable}; codes: NOT_FOUND, STALE_DATA, DENIED, TIMEOUT, INVALID_INPUT |
| Limits | Rate-limit-by-key per agent; max window per call (e.g. 24 h for 1-min data) |
| Versioning | Tool name stable; breaking change → new tool name suffix _v2 |
| Audit | log-to-eventhub policy for every call |

## 3. Example tool definition (historian.read_tags)

```json
{
  "name": "historian.read_tags",
  "description": "Read time-series values for up to 20 historian tags over a window of at most 24 hours. Read-only. Returns values with quality flags and data age.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "tags": {"type": "array", "items": {"type": "string"}, "maxItems": 20},
      "start": {"type": "string", "format": "date-time"},
      "end": {"type": "string", "format": "date-time"},
      "interval": {"type": "string", "enum": ["raw", "1m", "5m", "1h"]}
    },
    "required": ["tags", "start", "end"]
  },
  "annotations": {"readOnlyHint": true}
}
```

## 4. Server registration

Each server is registered in [40](./40-mcp-catalog.md) with owner, status (GA/Preview), environments and risk tiers; servers are discoverable via the API Center / APIM inventory.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

RO-SHO calls `shiftlog.create_handover_draft` (R2). APIM verifies the token's agent identity is `agent-refops-shift-handover`, that the method is on the draft allow-list of the read-only-ot policy, and logs the call; the shift log stores an unsigned draft.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| MCP gateway | Azure API Management (MCP gateway) | Expose REST as MCP; policies | GA |
| Inventory | Azure API Center | Catalogue of APIs and MCP servers | GA (confirm MCP features) |
| Identity | Microsoft Entra ID + Entra Agent ID | Tokens | GA |

## 7. Template — copy and complete

```markdown
| Server | Tool | Description (for model) | Input schema ref | Output schema ref | Risk tier | Errors | Rate limit | Version | Owner |
|---|---|---|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [40 MCP Catalog](./40-mcp-catalog.md) | Upstream | Catalog |
| [41 Tool Catalog](./41-tool-catalog.md) | Upstream | Tool list |
| [43 Tool Security](./43-tool-security.md) | Upstream | Security |

## 9. Definition of done

- [ ] All wave-1 tools have schemas and error model
- [ ] Contract tests pass against mock and test servers
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
