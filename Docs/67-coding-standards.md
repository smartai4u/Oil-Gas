---
id: OGA-067
title: Coding Standards
file: 67-coding-standards.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Lead Developer
approver: Design Authority
gate: G2 (Gate 2 Spec Readiness)
group: O Engineering
last_reviewed: 2026-12-01
depends_on: [66-repository-structure.md]
consumed_by: [68-test-strategy.md]
---

# 67. Coding Standards

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-067 |
| Owner | Lead Developer |
| Approver | Design Authority |
| Governing gate | Gate 2 Spec Readiness |
| Upstream | [66 Repository Structure](./66-repository-structure.md) |
| Downstream | [68 Test Strategy](./68-test-strategy.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

Coding standards for agent code, tools, workflows, prompts and infrastructure.

## 2. Standards

| Area | Standard |
|---|---|
| Languages | Python 3.11+ or .NET 8+ with Agent Framework 1.x |
| Style | ruff/black (Python), dotnet format (.NET) |
| Typing | Type hints / nullable enabled; schemas for all I/O |
| Secrets | Never in code or prompts; managed identity |
| Tools | Pure functions where possible; idempotency keys for R2 |
| Workflows | Stable executor ids; serialisable state; explicit timeouts |
| Telemetry | OpenTelemetry on every agent/tool; corr_id propagation |
| Errors | Structured errors; no silent catch |
| Prompts | Prompty files; no business logic hidden in prompts |
| Dependencies | Pinned; Dependabot; licence check |
| Tests | ≥ 80% coverage on deterministic code; contract tests per tool |

## 3. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Giveaway calculation lives in `sgm/calc.py` with unit tests against known blend cases; the prompt only tells the model to call the calculation tool.

## 4. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Quality | GitHub Advanced Security (CodeQL, secret scanning) | Scans | GA |
| SDK | Microsoft Agent Framework 1.0 (.NET, Python) | Framework | GA since April 2026; Agent Harness GA July 2026; some features (DevUI, skills) Preview |

## 5. Template — copy and complete

```markdown
| Rule | Applies to | Check (tool) | Blocking? |
|---|---|---|---|
```

## 6. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [66 Repository Structure](./66-repository-structure.md) | Upstream | Repository |
| [68 Test Strategy](./68-test-strategy.md) | Downstream | Tests |

## 7. Definition of done

- [ ] Linters and scans in CI
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 8. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
