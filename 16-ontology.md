---
id: OGA-016
title: Ontology
file: 16-ontology.md
version: 0.9.0
status: Draft for review
classification: Customer shareable
owner: Ontology Lead
approver: Data & Knowledge Board
gate: G4 (Gate 4 Data & Knowledge Readiness)
group: C Semantics & Knowledge
last_reviewed: 2026-12-01
depends_on: [11-domain-model.md, 12-asset-model.md, 18-glossary.md]
consumed_by: [11-domain-model.md, 12-asset-model.md, 17-knowledge-graph.md, 19-failure-taxonomy.md, 20-alarm-philosophy.md, 21-business-rules.md, 44-grounding-strategy.md]
---

# 16. Ontology

> **Programme:** Downstream Oil & Gas Agentic AI — first wave *Refinery Operations & Process Optimisation* (8 agents) inside a 12-subdomain, 97-agent enterprise model on Microsoft technology.
> **Status:** 0.9.0 draft. Content is a fully worked starter; every value marked *Proposed* or *Example* must be confirmed with the named owner before approval.

## Document control

| Field | Value |
|---|---|
| Document id | OGA-016 |
| Owner | Ontology Lead |
| Approver | Data & Knowledge Board |
| Governing gate | Gate 4 Data & Knowledge Readiness |
| Upstream | [11 Domain Model](./11-domain-model.md), [12 Asset Model](./12-asset-model.md), [18 Glossary](./18-glossary.md) |
| Downstream | [11 Domain Model](./11-domain-model.md), [12 Asset Model](./12-asset-model.md), [17 Knowledge Graph](./17-knowledge-graph.md), [19 Failure Taxonomy](./19-failure-taxonomy.md), [20 Alarm Philosophy](./20-alarm-philosophy.md), [21 Business Rules](./21-business-rules.md), [44 Grounding Strategy](./44-grounding-strategy.md) |
| Review cycle | Each release, and at least quarterly |

## 1. Purpose

The ontology is the shared, machine-understandable vocabulary of the refinery: entity types, properties, relationships, rules and their bindings to data. People, data products and agents use the same terms, so an agent's answer about *P-101A* or *RON giveaway* means exactly what an engineer means.

## 2. Scope

Starter ontology for Refinery Operations (40 entity types) with namespaces ready for the other 11 subdomains. Aligned with ISA-95, ISO 14224, ISA-18.2, ISA-5.1 and CFIHOS; can be mapped to ISO 15926 / IOF where the customer already uses them.

## 3. Namespaces

`og:core` (Site, Person, Role, Event, KPI) · `og:asset` · `og:process` · `og:quality` · `og:control` · `og:reliability` · `og:ai` (Agent, Tool, Recommendation, Approval) · future `og:plan`, `og:supply`, `og:trading` (barrier-restricted).

## 4. Starter entity types

| Entity | Category | Definition | Key properties | Key relationships | Standard alignment |
|---|---|---|---|---|---|
| Site | Organisation | A refinery or terminal location | siteId, name, country, timeZone | hasUnit → ProcessUnit | ISA-95 Site |
| Area | Organisation | Plant area within a site | areaId, name | partOf → Site | ISA-95 Area |
| ProcessUnit | Asset | Operating unit (CDU, VDU, FCC, HDS, Reformer, Alkylation, Utilities) | unitId, type, capacity_bpd, status | contains → Equipment; feeds → Stream | ISA-95 Process Cell / Unit |
| Equipment | Asset | Physical equipment (pump, compressor, heat exchanger, column, furnace, reactor) | tag, class, manufacturer, criticality | partOf → ProcessUnit; hasFailureMode → FailureMode | ISO 14224 equipment class |
| Instrument | Asset | Measurement or final element | tag, type, range, unitOfMeasure | measures → Tag | ISA-5.1 tagging |
| Tag | Data | Historian time-series point | tagName, description, eu, sourceSystem | of → Instrument; inUnit → ProcessUnit | Historian |
| ControlLoop | Control | Basic control loop (PID) | loopId, mode, setpoint | uses → Instrument | ISA-88/95 |
| APCController | Control | Multivariable controller | controllerId, serviceFactor, status | manipulates → ControlLoop | Vendor APC |
| OperatingEnvelope | Constraint | Safe/optimal limit for a variable | variable, low, high, type (IOW/SOL) | appliesTo → Tag | API RP 584 IOW |
| Stream | Material | Material flow between units | streamId, phase | from/to → ProcessUnit; carries → Material | — |
| Crude | Material | Crude oil grade | grade, API, sulphur_wt | assayedBy → Assay | — |
| Product | Material | Finished product grade (gasoline, diesel, jet, LPG) | grade, market | hasSpec → ProductSpecification | — |
| ProductSpecification | Constraint | Specification limits for a product | property, min, max, method | for → Product | EN 228, EN 590, ASTM D4814, D975, Def Stan 91-091 |
| Component | Material | Blend component (reformate, alkylate, FCC gasoline, butane) | componentId, properties | in → BlendOrder | — |
| BlendOrder | Transaction | Recipe and batch for blending | orderId, product, volume, recipe | produces → Batch | — |
| Batch | Transaction | Product batch in a tank | batchId, volume, status | storedIn → Tank; testedBy → LabSample | — |
| Tank | Asset | Storage tank | tankId, capacity, service | partOf → Site | — |
| LabSample | Quality | LIMS sample | sampleId, point, time, status | of → Stream/Batch; hasResult → LabResult | — |
| LabResult | Quality | Analytical result | property, value, method, authorised | of → LabSample | ASTM methods |
| Alarm | Event | DCS alarm occurrence | alarmId, tag, priority, state, time | on → Tag; definedBy → AlarmDefinition | ISA-18.2 / IEC 62682 |
| AlarmDefinition | Control | Rationalised alarm | limit, priority, consequence, response | for → Tag | Master alarm database |
| Event | Event | Business/process event (deviation, flood, shift change) | eventType, time, severity | about → ProcessUnit | AsyncAPI |
| Shift | Organisation | Shift period and crew | shiftId, start, end, crew | has → ShiftLogEntry | — |
| ShiftLogEntry | Record | Operator log entry | entryId, text, author, time | about → ProcessUnit | — |
| Catalyst | Material | Catalyst charge in a reactor | chargeId, type, vendor, loadDate | in → Equipment | — |
| FailureMode | Reliability | How equipment fails | code, mechanism, cause | of → Equipment class | ISO 14224 Annex B |
| WorkOrder | Record | Maintenance work order | woId, priority, status | on → Equipment | SAP PM / Maximo |
| Permit | Record | Permit to work | permitId, type, status | for → WorkOrder | — |
| MOC | Record | Management of change | mocId, type, status | changes → Equipment/Envelope | OSHA PSM 1910.119(l) |
| Procedure | Knowledge | Operating or emergency procedure | docId, version, section | for → ProcessUnit | — |
| EnergyMeter | Asset | Steam, fuel gas, power meter | meterId, utility | in → ProcessUnit | ISO 50001 |
| EmissionSource | Asset | Flare, furnace stack, vent | sourceId, type | emits → EmissionRecord | GHG Protocol |
| KPI | Measure | Key performance indicator | kpiId, formula | measures → ProcessUnit/Agent | — |
| Capability | Business | Business capability | capId, level | realisedBy → Agent | — |
| Agent | AI | AI agent | agentId, version, autonomy | uses → Tool; realises → Capability | Entra Agent ID |
| Tool | AI | MCP tool | toolName, riskTier | exposedBy → MCPServer; reads → DataProduct | MCP |
| Recommendation | AI | Agent output | recId, confidence, status | basedOn → Evidence; approvedBy → Person | — |
| Approval | AI | Human decision on L2 action | approvalId, decision, approver, time | for → Recommendation | — |
| Person | Organisation | Named individual | upn, name | holds → Role | Entra ID |
| Role | Organisation | Role / authority | roleId, name | authorisedFor → Decision | — |

## 5. Key relationship types

| Relationship | Domain → Range | Cardinality | Example |
|---|---|---|---|
| partOf | Equipment → ProcessUnit | N:1 | P-101A partOf CDU-1 |
| measures | Instrument → Tag | 1:N | PT-1012 measures PI-1012.PV |
| hasEnvelope | Tag → OperatingEnvelope | 1:N | PI-1012 IOW 1.2–1.6 barg |
| hasSpec | Product → ProductSpecification | 1:N | EU95 RON ≥ 95.0 |
| testedBy | Batch → LabSample | 1:N | B-1187 testedBy S-88412 |
| hasFailureMode | Equipment → FailureMode | N:M | Pump → seal leak |
| realisedBy | Capability → Agent | N:M | C3.1 realisedBy RO-SGM |
| basedOn | Recommendation → Evidence | 1:N | R-5531 basedOn S-88412 |
| approvedBy | Recommendation → Person | N:1 | R-5531 approvedBy blend engineer |

## 6. Business rules in the ontology

- `Recommendation.autonomy` ≤ `Agent.maxAutonomy` (≤ L2 in refops).
- A `BlendCorrectionDraft` must keep all `ProductSpecification` limits satisfied.
- An `Alarm` with priority *Emergency* cannot be listed as a rationalisation candidate without MOC.
(Rules catalogue: [21](./21-business-rules.md).)

## 7. Starter serialisation (Turtle excerpt)

```turtle
@prefix og: <https://example.org/og#> .
@prefix rdfs: <http://www.w3.org/2000/01/rdf-schema#> .
@prefix rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#> .
og:ProcessUnit a rdfs:Class ; rdfs:label "Process unit" .
og:Equipment   a rdfs:Class ; rdfs:label "Equipment" .
og:partOf      a rdf:Property ; rdfs:domain og:Equipment ; rdfs:range og:ProcessUnit .
og:CDU-1 a og:ProcessUnit ; og:capacityBpd 120000 .   # example value
og:P-101A a og:Equipment ; og:partOf og:CDU-1 ; og:criticality "A" .
```

## 8. Competency questions (the ontology must answer)

1. Which equipment in CDU-1 has criticality A and an open work order?
2. Which tags breached an integrity operating window in the last shift?
3. Which batches of EU95 had RON giveaway > 0.3 this month, and who approved corrections?
4. Which agent versions produced recommendations that were rejected?
5. Which alarms on FCC-1 chatter more than 10 times a day and have no MOC?

## 9. Oil & Gas worked example

> *Illustrative scenario: unit names, tags, ids and values are examples for a typical refinery, not measured results.*

Competency question 3 executed in Fabric IQ: `Batch -[testedBy]-> LabSample -[hasResult]-> LabResult(property='RON')` joined to `ProductSpecification(min)`; giveaway = value − min; filtered > 0.3; linked `Recommendation -[approvedBy]-> Person`.

## 10. Microsoft architecture mapping

| Concern | Microsoft technology | How it is used here | Status (checked 1 Dec 2026) |
|---|---|---|---|
| Ontology authoring | Fabric IQ ontology item / Fabric Graph | Entity types, relationships, rules, bindings to OneLake | Ontology Preview (GA planned Q2 2027 per Fabric roadmap); Fabric Graph GA June 2026 |
| Agent grounding | Foundry IQ Fabric Ontology knowledge source | Agents query ontology in business terms | Preview (API 2026-11-01-preview) |
| Interim graph | Fabric Graph (GA) or Azure Cosmos DB | Until ontology GA (OI-18) | GA |
| Catalogue | Microsoft Purview Unified Catalog | Glossary terms linked to entities | GA |

## 11. Ontology starter entities used

| Entity | Category | Definition | Key properties | Key relationships | Standard alignment |
|---|---|---|---|---|---|
| Site | Organisation | A refinery or terminal location | siteId, name, country, timeZone | hasUnit → ProcessUnit | ISA-95 Site |
| Area | Organisation | Plant area within a site | areaId, name | partOf → Site | ISA-95 Area |
| ProcessUnit | Asset | Operating unit (CDU, VDU, FCC, HDS, Reformer, Alkylation, Utilities) | unitId, type, capacity_bpd, status | contains → Equipment; feeds → Stream | ISA-95 Process Cell / Unit |
| Equipment | Asset | Physical equipment (pump, compressor, heat exchanger, column, furnace, reactor) | tag, class, manufacturer, criticality | partOf → ProcessUnit; hasFailureMode → FailureMode | ISO 14224 equipment class |
| Instrument | Asset | Measurement or final element | tag, type, range, unitOfMeasure | measures → Tag | ISA-5.1 tagging |
| Tag | Data | Historian time-series point | tagName, description, eu, sourceSystem | of → Instrument; inUnit → ProcessUnit | Historian |
| ControlLoop | Control | Basic control loop (PID) | loopId, mode, setpoint | uses → Instrument | ISA-88/95 |
| APCController | Control | Multivariable controller | controllerId, serviceFactor, status | manipulates → ControlLoop | Vendor APC |
| OperatingEnvelope | Constraint | Safe/optimal limit for a variable | variable, low, high, type (IOW/SOL) | appliesTo → Tag | API RP 584 IOW |
| Stream | Material | Material flow between units | streamId, phase | from/to → ProcessUnit; carries → Material | — |
| Crude | Material | Crude oil grade | grade, API, sulphur_wt | assayedBy → Assay | — |
| Product | Material | Finished product grade (gasoline, diesel, jet, LPG) | grade, market | hasSpec → ProductSpecification | — |
| ProductSpecification | Constraint | Specification limits for a product | property, min, max, method | for → Product | EN 228, EN 590, ASTM D4814, D975, Def Stan 91-091 |
| Component | Material | Blend component (reformate, alkylate, FCC gasoline, butane) | componentId, properties | in → BlendOrder | — |
| BlendOrder | Transaction | Recipe and batch for blending | orderId, product, volume, recipe | produces → Batch | — |
| Batch | Transaction | Product batch in a tank | batchId, volume, status | storedIn → Tank; testedBy → LabSample | — |
| Tank | Asset | Storage tank | tankId, capacity, service | partOf → Site | — |
| LabSample | Quality | LIMS sample | sampleId, point, time, status | of → Stream/Batch; hasResult → LabResult | — |
| LabResult | Quality | Analytical result | property, value, method, authorised | of → LabSample | ASTM methods |
| Alarm | Event | DCS alarm occurrence | alarmId, tag, priority, state, time | on → Tag; definedBy → AlarmDefinition | ISA-18.2 / IEC 62682 |
| AlarmDefinition | Control | Rationalised alarm | limit, priority, consequence, response | for → Tag | Master alarm database |
| Event | Event | Business/process event (deviation, flood, shift change) | eventType, time, severity | about → ProcessUnit | AsyncAPI |
| Shift | Organisation | Shift period and crew | shiftId, start, end, crew | has → ShiftLogEntry | — |
| ShiftLogEntry | Record | Operator log entry | entryId, text, author, time | about → ProcessUnit | — |
| Catalyst | Material | Catalyst charge in a reactor | chargeId, type, vendor, loadDate | in → Equipment | — |
| FailureMode | Reliability | How equipment fails | code, mechanism, cause | of → Equipment class | ISO 14224 Annex B |
| WorkOrder | Record | Maintenance work order | woId, priority, status | on → Equipment | SAP PM / Maximo |
| Permit | Record | Permit to work | permitId, type, status | for → WorkOrder | — |
| MOC | Record | Management of change | mocId, type, status | changes → Equipment/Envelope | OSHA PSM 1910.119(l) |
| Procedure | Knowledge | Operating or emergency procedure | docId, version, section | for → ProcessUnit | — |
| EnergyMeter | Asset | Steam, fuel gas, power meter | meterId, utility | in → ProcessUnit | ISO 50001 |
| EmissionSource | Asset | Flare, furnace stack, vent | sourceId, type | emits → EmissionRecord | GHG Protocol |
| KPI | Measure | Key performance indicator | kpiId, formula | measures → ProcessUnit/Agent | — |
| Capability | Business | Business capability | capId, level | realisedBy → Agent | — |
| Agent | AI | AI agent | agentId, version, autonomy | uses → Tool; realises → Capability | Entra Agent ID |
| Tool | AI | MCP tool | toolName, riskTier | exposedBy → MCPServer; reads → DataProduct | MCP |
| Recommendation | AI | Agent output | recId, confidence, status | basedOn → Evidence; approvedBy → Person | — |
| Approval | AI | Human decision on L2 action | approvalId, decision, approver, time | for → Recommendation | — |
| Person | Organisation | Named individual | upn, name | holds → Role | Entra ID |
| Role | Organisation | Role / authority | roleId, name | authorisedFor → Decision | — |

## 12. Template — copy and complete

```markdown
| Entity type | Namespace | Definition | Key | Properties (name:type:unit) | Relationships | Rules | Data binding (table/column) | Standard | Steward |
|---|---|---|---|---|---|---|---|---|---|
```

## 13. Cross-references

| Document | Relationship | Why |
|---|---|---|
| [11 Domain Model](./11-domain-model.md) | Upstream | Domain model |
| [12 Asset Model](./12-asset-model.md) | Upstream | Uses or supplies content for this document |
| [17 Knowledge Graph](./17-knowledge-graph.md) | Downstream | Graph instance |
| [18 Glossary](./18-glossary.md) | Upstream | Terms |
| [19 Failure Taxonomy](./19-failure-taxonomy.md) | Downstream | Uses or supplies content for this document |
| [20 Alarm Philosophy](./20-alarm-philosophy.md) | Downstream | Uses or supplies content for this document |
| [21 Business Rules](./21-business-rules.md) | Downstream | Uses or supplies content for this document |
| [44 Grounding Strategy](./44-grounding-strategy.md) | Downstream | Grounding |

## 14. Definition of done

- [ ] 40 starter entities reviewed by domain SMEs
- [ ] Bindings exist for wave-1 entities
- [ ] All 5 competency questions answerable
- [ ] Owner and approver named; open items have owner and due date
- [ ] Cross-references resolve; no placeholder text left in approved version

## 15. Change log

| Version | Date | Author | Change |
|---|---|---|---|
| 0.9.0 | 2026-12-01 | Programme architecture team | Fully populated starter content for customer review |
