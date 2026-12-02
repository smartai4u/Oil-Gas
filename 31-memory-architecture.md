---
id: OGA-031
title: Memory Architecture
file: 31-memory-architecture.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead Solution Architect
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: F Memory
last_reviewed: 2026-12-01
depends_on: [09-architecture.md, 22-data-architecture.md]
consumed_by: [27-agent-memory.md]
---

# 31. Memory Architecture

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-031 |
| Owner | Lead Solution Architect |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [09 Architecture](./09-architecture.md), [22 Data Architecture](./22-data-architecture.md) |
| Downstream | [27 Agent Memory](./27-agent-memory.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Defines the platform memory architecture shared by all agents: memory types, stores, retrieval, retention and security.

## 2. Memory types

| Type | Content | Store | Lifetime |
|---|---|---|---|
| Working (context window) | Current turn, retrieved evidence | Model context | Request |
| Session / thread | Conversation history | Foundry Agent Service threads | Session (≤ 24 h default) |
| Workflow state | Checkpoints, pending approvals, timers | Azure Cosmos DB (ADR-005 proposed) | Until workflow ends + 90 days |
| Episodic | Case summaries with outcome | Cosmos DB + AI Search vector index | 90 days–2 years (policy) |
| Semantic | Ontology, glossary, procedures | Fabric IQ / Foundry IQ | Versioned |
| Procedural | Prompts, skills, playbooks | Repository + prompt registry | Versioned |
| Audit | Immutable record of actions | Append-only Lakehouse / immutable Blob | ≥ site record retention |

## 3. Context engineering

Compaction of long histories (Agent Framework harness), retrieval budgets per agent, evidence-first ordering, and data-age stamping on every retrieved item.

## 4. Security

Memory encrypted at rest with customer-managed keys where required; access by agent identity; no cross-agent memory reads except through supervisor.

## 5. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

A multi-hour Magentic investigation (WF-03) checkpoints after each specialist step; a pod restart resumes from checkpoint 4 with the same corr_id instead of restarting the analysis.

## 6. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Sessions | Microsoft Foundry + Foundry Agent Service | Threads | GA (hosted agents: confirm status per region) |
| Checkpoints | Microsoft Agent Framework 1.0 (.NET, Python) | Checkpoint + resume | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |
| Store | Azure Container Apps / AKS, Azure Key Vault, Azure Cosmos DB | Cosmos DB | GA |
| Recall | Foundry IQ (Azure AI Search agentic retrieval) | Vector + hybrid search | GA core; Fabric Ontology knowledge source Preview (API 2026-11-01-preview) |

## 7. Template — copy and complete

```markdown
| Memory type | Store | Schema | Write path | Read path | Retention | Encryption | Owner |
|---|---|---|---|---|---|---|---|
```

## 8. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [09 Architecture](./09-architecture.md) | Upstream | Uses or supplies content for this document |
| [22 Data Architecture](./22-data-architecture.md) | Upstream | Data |
| [27 Agent Memory](./27-agent-memory.md) | Downstream | Per-agent memory |
| [54 Security](./54-security.md) | Related | Security |

## 9. Definition of done

- [ ] ADR-005 decided
- [ ] Retention approved by records management
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 10. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
