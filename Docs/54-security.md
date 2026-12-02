---
id: OGA-054
title: Security
file: 54-security.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Security Architect
approver: CISO delegate
gate: G3 (Gate 3 Security Approval)
group: L Security & Compliance
last_reviewed: 2026-12-01
depends_on: [09-architecture.md, 10-system-context.md]
consumed_by: [43-tool-security.md, 47-trust-model.md, 55-ai-security.md, 56-compliance.md]
---

# 54. Security

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-054 |
| Owner | Security Architect |
| Approver | CISO delegate |
| Governing gate | Gate 3 Security Approval |
| Upstream | [09 Architecture](./09-architecture.md), [10 System Context](./10-system-context.md) |
| Downstream | [43 Tool Security](./43-tool-security.md), [47 Trust Model](./47-trust-model.md), [55 AI Security](./55-ai-security.md), [56 Compliance](./56-compliance.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Overall security architecture for the agent platform: identity, network, data, OT segregation, secrets, monitoring and incident response.

## 2. Zero Trust controls

| Domain | Control |
|---|---|
| Identity | Entra ID for users; Entra Agent ID for agents; Conditional Access; PIM for admins |
| Network | Hub-spoke, private endpoints, no public endpoints for data; DMZ edge outbound only |
| OT | Purdue segregation; no inbound to Level 0–3; IEC 62443 zones and conduits |
| Data | Encryption at rest (CMK where required) and in transit; Purview labels and DLP |
| Secrets | Key Vault; managed identities |
| Monitoring | Defender for Cloud, Sentinel, App Insights |
| IR | Agent incident playbooks; kill switch; Entra disable agent identity |

## 3. Standards

IEC 62443 (OT), ISO/IEC 27001, NIST CSF 2.0, customer policies; for AI: NIST AI RMF and ISO/IEC 42001 (see [56](./56-compliance.md)).

## 4. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

An agent identity shows anomalous sign-ins from an unexpected region; Entra ID Protection flags risk, Conditional Access blocks, Agent 365 shows the agent's activity, and the SOC runbook disables the identity — the agent stops within the 5-minute kill-switch target.

## 5. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Identity | Microsoft Entra ID + Entra Agent ID | Users and agents | GA |
| Threat | Microsoft Defender for Cloud (AI threat protection) + Microsoft Sentinel | Detection | GA |
| Data | Microsoft Purview (DSPM for AI, DLP, audit, Data Map, Unified Catalog) | Labels, DLP | GA (features vary) |
| Control plane | Microsoft Agent 365 | Agent risk signals | GA since 1 May 2026; several risk features Preview |

## 6. Template — copy and complete

```markdown
| Control id | Domain | Control | Implementation | Evidence | Owner | Status |
|---|---|---|---|---|---|---|
```

## 7. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [09 Architecture](./09-architecture.md) | Upstream | Uses or supplies content for this document |
| [10 System Context](./10-system-context.md) | Upstream | Zones |
| [43 Tool Security](./43-tool-security.md) | Downstream | Tool security |
| [47 Trust Model](./47-trust-model.md) | Downstream | Uses or supplies content for this document |
| [55 AI Security](./55-ai-security.md) | Downstream | AI security |
| [56 Compliance](./56-compliance.md) | Downstream | Uses or supplies content for this document |

## 8. Definition of done

- [ ] Threat model complete
- [ ] Zero Trust review approved
- [ ] Pen test: no critical findings
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 9. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
