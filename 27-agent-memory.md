---
id: OGA-027
title: Agent Memory
file: 27-agent-memory.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead AI Architect
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: E Agents
last_reviewed: 2026-12-01
depends_on: [26-agent-contracts.md, 31-memory-architecture.md]
consumed_by: []
---

# 27. Agent Memory

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-027 |
| Owner | Lead AI Architect |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [26 Agent Contracts](./26-agent-contracts.md), [31 Memory Architecture](./31-memory-architecture.md) |
| Downstream | None |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Specifies, per agent, what each agent remembers, for how long and why — short-term conversation state, workflow state, long-term episodic and semantic memory — with privacy and safety limits.

## 2. Memory profile per RO agent

| Agent | Session memory | Workflow state | Long-term memory | Never remembered |
|---|---|---|---|---|
| RO-SUP | Conversation turns (session) | Checkpoints of supervisor workflow | Resolved-case summaries (90 days) | Personal opinions about people |
| RO-RTO | Session | — | Validated gap causes per unit | Unvalidated hypotheses as fact |
| RO-APC | Session | — | Controller behaviour notes approved by APC engineer | Limits not in APC system |
| RO-SGM | Session | Approval wait state | Accepted/rejected corrections (feedback) | Commercial prices |
| RO-ENU | Session | Approval wait state | Seasonal patterns | — |
| RO-SHO | Shift context | Draft in progress | Prior handovers via shift log (system of record) | Content not in shift log |
| RO-ALM | Session | — | Rationalisation decisions (via MOC refs) | — |
| RO-CAT | Session | — | Run history per catalyst charge | Vendor confidential terms |

## 3. Memory rules

- Long-term memory is **curated**: only validated outcomes (approved/rejected with reason) are written.
- System-of-record data is re-read, not memorised.
- Memories carry source, author, date and expiry.
- Users can see and request deletion of memories about them (privacy).

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

RO-SGM learns that the blend engineer rejected three reformate-reduction drafts because of tank availability; memory stores *'tank T-305 constraint during summer RVP season'* with source approvals A-2190/A-2201/A-2209, and future drafts check tank availability first.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Session and memory | Foundry Agent Service memory / Agent Framework context providers | Session and long-term memory | GA (hosted agents: confirm status per region) |
| State store | Azure Cosmos DB | Checkpoints and memory records | GA |
| Vector recall | Foundry IQ (Azure AI Search agentic retrieval) | Semantic recall of case summaries | GA core; Fabric Ontology knowledge source Preview (API 2026-11-01-preview) |

## 6. Template — copy and complete

```markdown
| Agent | Memory type | Content | Store | Write rule | Retention | Access | Deletion |
|---|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [26 Agent Contracts](./26-agent-contracts.md) | Upstream | Uses or supplies content for this document |
| [31 Memory Architecture](./31-memory-architecture.md) | Upstream | Memory architecture |
| [56 Compliance](./56-compliance.md) | Related | Privacy |

## 8. Definition of done

- [ ] Memory profile approved per agent
- [ ] Retention aligned to records policy
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
