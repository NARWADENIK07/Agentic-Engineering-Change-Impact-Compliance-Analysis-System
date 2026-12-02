# DATA DICTIONARY
## Agentic Engineering Change Impact & Compliance Analysis System

**Project:** `engineering-change-agent`  
**Document:** `DATA_DICTIONARY.md`  
**Version:** 1.0  
**Status:** Proposed Data Model  
**Database:** PostgreSQL  
**Graph Engine:** NetworkX  
**Validation:** Pydantic  

---

# 1. Purpose

This document defines the logical data model, field definitions, relationships, validation rules, and synthetic data structures used by the Agentic Engineering Change Impact & Compliance Analysis System.

The system investigates downstream engineering impacts caused by supplier engineering changes.

The primary demonstration scenario involves:

- Existing component: `HV-CON-001`
- Replacement component: `HV-CON-009`
- Product: 800V EV traction inverter
- Supplier notification: `PCN-2026-015`

All identifiers and example records in this document are synthetic. They do not represent actual Siemens customer records or supplier specifications.

The data model simulates information from:

1. Siemens Teamcenter — Product structures and BOM management.
2. Siemens Designcenter — CAD metadata.
3. Siemens Polarion — Requirements and verification traceability.
4. ERP/Manufacturing — Inventory and production information.
5. Compliance Repository — Engineering reference documents.

The purpose is to provide a consistent data foundation for graph traversal, engineering validation, compliance retrieval, and agent execution.

# 2. Data Architecture

The system uses PostgreSQL as its persistent structured data store and NetworkX as its in-memory property graph engine.

```mermaid
flowchart TD
    A["Synthetic Enterprise Data"]

    A --> B["Teamcenter Data"]
    A --> C["Designcenter Data"]
    A --> D["Polarion Data"]
    A --> E["ERP Data"]
    A --> F["Compliance Documents"]

    B --> G["PostgreSQL"]
    C --> G
    D --> G
    E --> G

    G --> H["NetworkX Property Graph"]

    F --> I["PyMuPDF Extraction"]
    I --> J["BM25 + BGE-M3"]
    J --> K["ChromaDB"]

    H --> L["LangGraph Agent"]
    K --> L

    L --> M["Engineering Validation"]
    M --> N["Impact Findings"]
    N --> O["HITL Approval"]
    O --> P["Draft ECR"]
```

## 2.1 Data categories

| Category | Source simulator | Purpose |
|---|---|---|
| Product data | Teamcenter | Parts and assemblies |
| BOM data | Teamcenter | Component hierarchy |
| Revision data | Teamcenter | Version consistency |
| Variant data | Teamcenter | Product configuration |
| CAD data | Designcenter | Mechanical properties |
| Requirement data | Polarion | Engineering requirements |
| Verification data | Polarion | Test cases and results |
| Manufacturing data | ERP | Inventory and production exposure |
| Compliance data | Document repository | Technical evidence |
| Agent data | LangGraph | Execution state |
| Approval data | HITL | Human decisions |

# 3. Entity Relationship Model

The following is the proposed logical relationship model. It is not a claim that these database tables have already been implemented.

```mermaid
erDiagram
    SUPPLIER ||--o{ SUPPLIER_NOTIFICATION : submits
    SUPPLIER_NOTIFICATION ||--o{ CHANGE_COMPONENT : identifies
    PART ||--o{ CHANGE_COMPONENT : references

    PART ||--o{ BOM_LINK : participates
    ASSEMBLY ||--o{ BOM_LINK : contains
    VARIANT ||--o{ BOM_LINK : filters

    PART ||--o{ CAD_METADATA : has
    PART ||--o{ REQUIREMENT_LINK : affects
    REQUIREMENT ||--o{ REQUIREMENT_LINK : references

    REQUIREMENT ||--o{ TEST_CASE : verified_by
    TEST_CASE ||--o{ TEST_EXECUTION : has

    PART ||--o{ INVENTORY_RECORD : stocked_as
    PART ||--o{ PURCHASE_ORDER_LINE : ordered_as

    SUPPLIER_NOTIFICATION ||--o{ AGENT_RUN : triggers
    AGENT_RUN ||--o{ IMPACT_FINDING : produces
    AGENT_RUN ||--o{ AUDIT_EVENT : records
    AGENT_RUN ||--o{ APPROVAL_RECORD : requires

    IMPACT_FINDING ||--o{ EVIDENCE_REFERENCE : supported_by
    EVIDENCE_REFERENCE }o--|| COMPLIANCE_DOCUMENT : references
```

# 4. Common Data Conventions

All entities should follow consistent data conventions.

| Convention | Format |
|---|---|
| Identifiers | String |
| Dates | ISO 8601 |
| Timestamps | ISO 8601 with timezone |
| Length | Millimetres (mm) |
| Voltage | Volts (V) |
| Current | Amperes (A) |
| Temperature | Degrees Celsius (°C) |
| Mass | Kilograms (kg) |
| Angles | Degrees (°) |
| Revision | String |
| Status | Controlled enumeration |
| Evidence references | Document ID, revision, page, clause |

## 4.1 Identifier conventions

Example identifiers:

| Entity | Example |
|---|---|
| Part | `HV-CON-001` |
| Assembly | `INV-ASSY-001` |
| Variant | `EV-PREMIUM` |
| Requirement | `REQ-HV-014` |
| Test case | `TEST-HV-021` |
| Supplier notification | `PCN-2026-015` |
| Agent run | `RUN-000001` |
| Finding | `FIND-000001` |
| Document | `DOC-COMP-001` |

Identifiers are unique within their respective entity types.

# 5. Teamcenter Logical Data Model

## 5.1 Part Entity

Represents an individual engineering component.

| Field | Type | Required | Description |
|---|---|---|---|
| part_id | String | Yes | Unique component identifier |
| part_number | String | Yes | Engineering part number |
| name | String | Yes | Component name |
| description | String | No | Component description |
| part_type | String | Yes | Component classification |
| revision | String | Yes | Current revision |
| lifecycle_status | Enum | Yes | Lifecycle state |
| material | String | No | Material designation |
| manufacturer | String | No | Manufacturer name |
| voltage_rating_v | Float | No | Rated voltage |
| current_rating_a | Float | No | Rated current |
| created_at | Datetime | Yes | Record creation time |
| updated_at | Datetime | Yes | Last update time |

Example:

```json
{
  "part_id": "HV-CON-001",
  "part_number": "HV-CON-001",
  "name": "High Voltage Connector",
  "description": "Synthetic 800V inverter connector",
  "part_type": "ELECTRICAL_CONNECTOR",
  "revision": "A",
  "lifecycle_status": "ACTIVE",
  "material": "Synthetic Polymer",
  "manufacturer": "Example Supplier",
  "voltage_rating_v": 800,
  "current_rating_a": 250
}
```

Lifecycle status values:

- `DRAFT`
- `ACTIVE`
- `OBSOLETE`
- `UNDER_REVIEW`
- `RELEASED`

## 5.2 Assembly Entity

Represents a product assembly or subassembly.

| Field | Type | Required | Description |
|---|---|---|---|
| assembly_id | String | Yes | Unique assembly ID |
| name | String | Yes | Assembly name |
| assembly_type | String | Yes | Assembly classification |
| revision | String | Yes | Assembly revision |
| product_id | String | No | Parent product |
| lifecycle_status | Enum | Yes | Lifecycle status |

Example:

```json
{
  "assembly_id": "INV-ASSY-001",
  "name": "EV Traction Inverter Assembly",
  "assembly_type": "POWER_ELECTRONICS",
  "revision": "B",
  "product_id": "EV-PLATFORM-001",
  "lifecycle_status": "RELEASED"
}
```

## 5.3 BOM Link Entity

Represents the relationship between a component and an assembly.

This entity is essential for multi-hop graph traversal.

| Field | Type | Required | Description |
|---|---|---|---|
| bom_link_id | String | Yes | Unique relationship ID |
| parent_assembly_id | String | Yes | Parent assembly |
| child_part_id | String | Yes | Child component |
| quantity | Float | Yes | Required quantity |
| child_revision | String | Yes | Referenced revision |
| find_number | String | No | Position in assembly |
| effectivity_start | Date | No | Effective from |
| effectivity_end | Date | No | Effective until |
| variant_id | String | No | Applicable variant |
| relationship_status | Enum | Yes | Relationship state |

Example:

```json
{
  "bom_link_id": "BOM-LINK-001",
  "parent_assembly_id": "INV-ASSY-001",
  "child_part_id": "HV-CON-001",
  "quantity": 1,
  "child_revision": "A",
  "find_number": "010",
  "effectivity_start": "2026-01-01",
  "effectivity_end": null,
  "variant_id": "EV-PREMIUM",
  "relationship_status": "ACTIVE"
}
```

Important:

A component can appear in several assemblies. Therefore, the BOM relationship must be represented separately rather than storing only a single parent assembly inside the Part entity.

# 6. Variant and Effectivity Model

## 6.1 Variant Entity

Represents a configurable product variant.

| Field | Type | Required | Description |
|---|---|---|---|
| variant_id | String | Yes | Unique variant ID |
| product_id | String | Yes | Associated product |
| variant_name | String | Yes | Variant name |
| market | String | No | Target market |
| configuration | JSON | No | Configuration attributes |
| status | Enum | Yes | Variant status |

Example:

```json
{
  "variant_id": "EV-PREMIUM",
  "product_id": "EV-PLATFORM-001",
  "variant_name": "Premium EV",
  "market": "GLOBAL",
  "configuration": {
    "battery_voltage_v": 800,
    "motor_type": "DUAL_MOTOR"
  },
  "status": "ACTIVE"
}
```

## 6.2 Effectivity Rules

Effectivity defines when and where a BOM relationship applies.

Supported dimensions:

- Date effectivity.
- Product variant.
- Configuration attributes.
- Revision validity.

Example:

```json
{
  "effectivity_id": "EFF-001",
  "bom_link_id": "BOM-LINK-001",
  "valid_from": "2026-01-01",
  "valid_to": null,
  "applicable_variants": [
    "EV-PREMIUM",
    "EV-PERFORMANCE"
  ],
  "status": "ACTIVE"
}
```

### Effectivity validation rules

1. The start date must not be later than the end date.
2. The selected variant must satisfy the relationship's applicability conditions.
3. Expired BOM relationships must not be treated as currently applicable.
4. Revision references must exist.
5. Missing effectivity information must be reported as unknown, not assumed to be universal.

# 7. Designcenter Logical Data Model

## 7.1 CAD Metadata Entity

Represents extracted engineering properties from a synthetic CAD model.

| Field | Type | Required | Description |
|---|---|---|---|
| cad_metadata_id | String | Yes | Metadata record ID |
| part_id | String | Yes | Associated component |
| revision | String | Yes | CAD revision |
| length_mm | Float | Yes | Overall length |
| width_mm | Float | Yes | Overall width |
| height_mm | Float | Yes | Overall height |
| mounting_pitch_mm | Float | No | Mounting pitch |
| clearance_mm | Float | No | Available clearance |
| mass_kg | Float | No | Component mass |
| material | String | No | Material |
| temperature_limit_c | Float | No | Temperature limit |
| voltage_rating_v | Float | No | Voltage rating |
| current_rating_a | Float | No | Current rating |
| ip_rating | String | No | Ingress protection rating |
| source_revision | String | Yes | Source CAD revision |

Example:

```json
{
  "cad_metadata_id": "CAD-009-A",
  "part_id": "HV-CON-009",
  "revision": "A",
  "length_mm": 52.0,
  "width_mm": 31.0,
  "height_mm": 28.0,
  "mounting_pitch_mm": 24.0,
  "clearance_mm": 12.0,
  "mass_kg": 0.18,
  "temperature_limit_c": 125,
  "voltage_rating_v": 800,
  "current_rating_a": 250,
  "ip_rating": "IP67",
  "source_revision": "A"
}
```

These values are illustrative synthetic values only.

## 7.2 Engineering Comparison

The validator compares old and replacement components.

Example:

| Property | Old component | Replacement |
|---|---:|---:|
| Length | 48 mm | 52 mm |
| Width | 30 mm | 31 mm |
| Height | 26 mm | 28 mm |
| Mounting pitch | 22 mm | 24 mm |
| Temperature limit | 120°C | 125°C |

The system calculates deltas.

\[
\Delta L = L_{new} - L_{old}
\]

\[
\Delta W = W_{new} - W_{old}
\]

\[
\Delta H = H_{new} - H_{old}
\]

These calculations identify differences; they do not independently establish design compatibility.

## 7.3 IP Rating Handling

IP ratings must be interpreted structurally.

Do not compare them as ordinary strings.

For example:

- `IP54`
- `IP65`
- `IP67`
- `IP68`

The first digit represents solid-particle protection, while the second represents liquid-ingress protection.

The validator should compare each protection dimension separately and account for the applicable product specification.

# 8. Polarion Logical Data Model

## 8.1 Requirement Entity

Represents a system or engineering requirement.

| Field | Type | Required | Description |
|---|---|---|---|
| requirement_id | String | Yes | Unique requirement ID |
| title | String | Yes | Requirement title |
| description | String | Yes | Requirement statement |
| category | Enum | Yes | Requirement classification |
| asil_level | Enum | No | ASIL classification |
| priority | Enum | Yes | Requirement priority |
| status | Enum | Yes | Requirement status |
| revision | String | Yes | Requirement revision |
| source_document_id | String | No | Originating document |

Example:

```json
{
  "requirement_id": "REQ-HV-014",
  "title": "High Voltage Insulation",
  "description": "The connector shall satisfy the applicable insulation requirements.",
  "category": "ELECTRICAL_SAFETY",
  "asil_level": "ASIL-C",
  "priority": "CRITICAL",
  "status": "APPROVED",
  "revision": "A",
  "source_document_id": "DOC-COMP-001"
}
```

ASIL values are categorical:

- `QM`
- `ASIL-A`
- `ASIL-B`
- `ASIL-C`
- `ASIL-D`

They must not be treated as ordinary numerical scores.

ASIL applicability must be determined from the actual safety lifecycle and allocated safety requirements, not inferred merely from a component type.

## 8.2 Test Case Entity

Represents a verification procedure.

| Field | Type | Required | Description |
|---|---|---|---|
| test_case_id | String | Yes | Unique test ID |
| title | String | Yes | Test title |
| description | String | No | Test description |
| test_category | Enum | Yes | Test classification |
| requirement_id | String | Yes | Associated requirement |
| acceptance_criteria | String | Yes | Expected outcome |
| status | Enum | Yes | Test status |
| revision | String | Yes | Test revision |

Example:

```json
{
  "test_case_id": "TEST-HV-021",
  "title": "High Voltage Insulation Test",
  "description": "Verify connector insulation performance.",
  "test_category": "ELECTRICAL",
  "requirement_id": "REQ-HV-014",
  "acceptance_criteria": "Meet the approved engineering test specification.",
  "status": "APPROVED",
  "revision": "A"
}
```

## 8.3 Test Execution Entity

Stores actual or simulated test results.

| Field | Type | Required | Description |
|---|---|---|---|
| execution_id | String | Yes | Execution identifier |
| test_case_id | String | Yes | Associated test |
| execution_date | Datetime | Yes | Execution timestamp |
| result | Enum | Yes | PASS, FAIL, or INCONCLUSIVE |
| measured_values | JSON | No | Recorded measurements |
| tester | String | No | Responsible tester |
| evidence_reference | String | No | Supporting evidence |

Example:

```json
{
  "execution_id": "EXEC-001",
  "test_case_id": "TEST-HV-021",
  "execution_date": "2026-11-15T10:30:00Z",
  "result": "PASS",
  "measured_values": {
    "test_voltage_v": 1000
  },
  "tester": "ENGINEER-001",
  "evidence_reference": "DOC-TEST-001"
}
```

The sample measurement is synthetic and must not be interpreted as an actual normative test procedure.

# 9. Supplier and Engineering Change Model

## 9.1 Supplier Entity

| Field | Type | Required | Description |
|---|---|---|---|
| supplier_id | String | Yes | Supplier identifier |
| supplier_name | String | Yes | Supplier name |
| country | String | No | Country |
| status | Enum | Yes | Supplier status |

## 9.2 Supplier Notification Entity

Represents the supplier PCN.

| Field | Type | Required | Description |
|---|---|---|---|
| notification_id | String | Yes | PCN identifier |
| supplier_id | String | Yes | Supplier reference |
| notification_type | Enum | Yes | Change type |
| old_part_id | String | Yes | Existing component |
| new_part_id | String | Yes | Replacement component |
| reason | String | Yes | Change reason |
| issue_date | Date | Yes | Notification date |
| effective_date | Date | No | Proposed effective date |
| source_file | String | Yes | PCN source |
| status | Enum | Yes | Notification status |

Example:

```json
{
  "notification_id": "PCN-2026-015",
  "supplier_id": "SUP-001",
  "notification_type": "PART_REPLACEMENT",
  "old_part_id": "HV-CON-001",
  "new_part_id": "HV-CON-009",
  "reason": "Existing connector discontinuation",
  "issue_date": "2026-11-20",
  "effective_date": "2027-03-01",
  "source_file": "mock_data/PCN-2026-015.pdf",
  "status": "RECEIVED"
}
```

All example notification details are synthetic.

# 10. ERP and Manufacturing Data Model

## 10.1 Inventory Entity

| Field | Type | Required | Description |
|---|---|---|---|
| inventory_id | String | Yes | Inventory identifier |
| part_id | String | Yes | Associated component |
| plant_id | String | Yes | Manufacturing plant |
| available_quantity | Integer | Yes | Available stock |
| reserved_quantity | Integer | Yes | Reserved stock |
| unit | String | Yes | Inventory unit |
| last_updated | Datetime | Yes | Last update |

Example:

```json
{
  "inventory_id": "INV-STOCK-001",
  "part_id": "HV-CON-001",
  "plant_id": "PLANT-001",
  "available_quantity": 450,
  "reserved_quantity": 100,
  "unit": "PCS",
  "last_updated": "2026-11-25T09:00:00Z"
}
```

## 10.2 Manufacturing Order Entity

| Field | Type | Required | Description |
|---|---|---|---|
| manufacturing_order_id | String | Yes | Order identifier |
| plant_id | String | Yes | Plant |
| product_id | String | Yes | Product |
| part_id | String | Yes | Associated component |
| planned_quantity | Integer | Yes | Planned production |
| completed_quantity | Integer | Yes | Completed production |
| status | Enum | Yes | Production status |
| planned_start | Date | No | Planned start date |
| planned_end | Date | No | Planned end date |

The agent uses these records to identify possible manufacturing exposure.

# 11. Compliance Document and Evidence Model

## 11.1 Compliance Document Entity

| Field | Type | Required | Description |
|---|---|---|---|
| document_id | String | Yes | Document ID |
| document_name | String | Yes | Document name |
| document_type | Enum | Yes | Document classification |
| revision | String | Yes | Document revision |
| publisher | String | No | Document publisher |
| source_file | String | Yes | Document path |
| licensing_status | String | Yes | Usage permission |
| classification | Enum | Yes | Document classification |

## 11.2 Evidence Reference Entity

| Field | Type | Required | Description |
|---|---|---|---|
| evidence_id | String | Yes | Evidence ID |
| document_id | String | Yes | Source document |
| page_number | Integer | Yes | Source page |
| clause_id | String | No | Clause identifier |
| extracted_text | String | Yes | Retrieved excerpt |
| retrieval_method | Enum | Yes | BM25 or semantic |
| confidence | Float | No | Retrieval score |
| document_revision | String | Yes | Source revision |

Example:

```json
{
  "evidence_id": "EVID-001",
  "document_id": "DOC-COMP-001",
  "page_number": 4,
  "clause_id": "ILLUSTRATIVE-CLAUSE-5.4",
  "extracted_text": "Illustrative insulation coordination requirement.",
  "retrieval_method": "HYBRID",
  "confidence": 0.92,
  "document_revision": "1.0"
}
```

The confidence value is an illustrative retrieval score, not a probability of engineering correctness.

Official ISO 6469-3 and IEC 60664-1 publications are copyrighted/licensed standards. Use authorized material or clearly labelled synthetic reference documents. Never present synthetic clauses as official standard text.

# 12. Agent Execution Data Model

## 12.1 Agent Run Entity

Represents one execution of the engineering change agent.

| Field | Type | Required | Description |
|---|---|---|---|
| run_id | String | Yes | Unique execution ID |
| notification_id | String | Yes | Triggering PCN |
| started_at | Datetime | Yes | Start timestamp |
| completed_at | Datetime | No | Completion timestamp |
| execution_status | Enum | Yes | Run status |
| current_node | String | No | Current LangGraph node |
| iteration_count | Integer | Yes | Number of execution cycles |
| unresolved_issue_count | Integer | Yes | Outstanding issues |
| checkpoint_reference | String | No | Workflow checkpoint |

Suggested execution statuses:

- `PENDING`
- `RUNNING`
- `WAITING_FOR_APPROVAL`
- `COMPLETED`
- `FAILED`
- `NEEDS_REVIEW`

## 12.2 Audit Event Entity

Records agent activities and tool calls.

| Field | Type | Required | Description |
|---|---|---|---|
| audit_event_id | String | Yes | Unique event ID |
| run_id | String | Yes | Associated execution |
| event_type | Enum | Yes | Event classification |
| node_name | String | No | LangGraph node |
| tool_name | String | No | Executed tool |
| input_summary | JSON | No | Tool input |
| output_summary | JSON | No | Tool output |
| timestamp | Datetime | Yes | Event timestamp |
| outcome | Enum | Yes | Execution outcome |

Audit events should be append-only at the application level.

Sensitive information should not be unnecessarily copied into logs.

# 13. Impact Finding Data Model

Represents an individual impact discovered by the agent.

| Field | Type | Required | Description |
|---|---|---|---|
| finding_id | String | Yes | Finding identifier |
| run_id | String | Yes | Associated agent run |
| object_type | Enum | Yes | Affected object type |
| object_id | String | Yes | Affected object ID |
| impact_category | Enum | Yes | Impact classification |
| severity | Enum | Yes | Impact severity |
| description | String | Yes | Finding description |
| evidence_ids | Array | No | Supporting evidence |
| validation_status | Enum | Yes | Validation state |
| confidence | Float | No | Model/retrieval confidence |
| requires_human_review | Boolean | Yes | Human review requirement |

Example:

```json
{
  "finding_id": "FIND-000001",
  "run_id": "RUN-000001",
  "object_type": "REQUIREMENT",
  "object_id": "REQ-HV-014",
  "impact_category": "ELECTRICAL_SAFETY",
  "severity": "HIGH",
  "description": "Replacement connector requires electrical insulation revalidation.",
  "evidence_ids": [
    "EVID-001"
  ],
  "validation_status": "REQUIRES_REVIEW",
  "confidence": 0.90,
  "requires_human_review": true
}
```

Severity values:

- `CRITICAL`
- `HIGH`
- `MEDIUM`
- `LOW`
- `UNKNOWN`

Severity is a workflow classification, not a substitute for a formal safety risk assessment.

# 14. Human Approval Data Model

## 14.1 Approval Record

| Field | Type | Required | Description |
|---|---|---|---|
| approval_id | String | Yes | Approval identifier |
| run_id | String | Yes | Associated agent run |
| reviewer_id | String | Yes | Human reviewer |
| decision | Enum | Yes | Approval decision |
| comments | String | No | Reviewer comments |
| decision_timestamp | Datetime | Yes | Decision time |
| report_revision | String | Yes | Reviewed report revision |

Allowed decisions:

- `APPROVED_FOR_DRAFT_PREPARATION`
- `REJECTED`
- `REQUEST_MORE_ANALYSIS`

Approval of the analysis package does not mean safety certification or production release.

The system must not allow an LLM-generated approval decision.

# 15. NetworkX Property Graph Mapping

PostgreSQL stores the persistent records.

NetworkX represents their relationships during impact analysis.

## 15.1 Graph Node Types

| Node type | Example | Description |
|---|---|---|
| PART | HV-CON-001 | Engineering component |
| ASSEMBLY | INV-ASSY-001 | Product assembly |
| VARIANT | EV-PREMIUM | Product configuration |
| REQUIREMENT | REQ-HV-014 | Engineering requirement |
| TEST_CASE | TEST-HV-021 | Verification procedure |
| DOCUMENT | DOC-COMP-001 | Technical document |
| MANUFACTURING_ORDER | MO-001 | Production order |

## 15.2 Graph Edge Types

| Edge | Meaning |
|---|---|
| CONTAINS | Assembly contains component |
| USED_IN | Component used in assembly |
| APPLIES_TO | BOM relationship applies to variant |
| HAS_CAD_METADATA | Part has CAD metadata |
| AFFECTS | Component affects requirement |
| VERIFIED_BY | Requirement verified by test |
| SUPPORTED_BY | Finding supported by evidence |
| STOCKED_AT | Component stored at plant |
| USED_IN_ORDER | Component appears in manufacturing order |

Example:

```python
import networkx as nx

graph = nx.DiGraph()

graph.add_node(
    "HV-CON-001",
    node_type="PART",
    revision="A"
)

graph.add_node(
    "INV-ASSY-001",
    node_type="ASSEMBLY",
    revision="B"
)

graph.add_edge(
    "INV-ASSY-001",
    "HV-CON-001",
    relationship="CONTAINS",
    variant_id="EV-PREMIUM"
)
```

Graph traversal must apply variant, effectivity, and revision constraints.

A relationship that is not applicable to the selected configuration must not be included in the active impact path.

# 16. Pydantic Data Validation Rules

All incoming records should be validated before entering the engineering analysis pipeline.

Recommended rules:

| Rule | Validation |
|---|---|
| Unique identifiers | No duplicate primary identifiers |
| Required fields | Mandatory attributes cannot be null |
| Positive dimensions | Length, width, height must be positive |
| Positive voltage | Voltage values must be non-negative |
| Positive current | Current values must be non-negative |
| Revision consistency | Referenced revisions must exist |
| BOM integrity | Parent and child references must exist |
| Effectivity integrity | Start date cannot exceed end date |
| Test integrity | Test case must reference an existing requirement |
| Evidence integrity | Source document and revision must exist |
| Inventory integrity | Quantities must be non-negative |
| Confidence range | Values must be between 0 and 1 |

## 16.1 Engineering-specific validation

The validator must perform deterministic calculations using explicitly supplied engineering inputs.

Required checks include:

1. 3D envelope comparison.
2. Mounting pitch tolerance.
3. Mechanical clearance.
4. Creepage and electrical clearance assessment.
5. Thermal current derating.
6. IP protection comparison.
7. Revision compatibility.

Important engineering boundary:

The data dictionary defines input structures. It does not establish official safety thresholds.

Actual validation limits must come from authorized engineering specifications, approved design requirements, and properly licensed standards.

# 17. Data Provenance

Every engineering finding must retain its source information.

A finding should identify:

- Source system simulator.
- Source entity ID.
- Source revision.
- Document ID, where applicable.
- Page and clause, where applicable.
- Retrieval method.
- Agent run ID.
- Timestamp.
- Validation method.

The system should distinguish:

- Direct source facts.
- Calculated values.
- Retrieved document evidence.
- LLM-generated interpretations.
- Human decisions.

This distinction is essential for auditability and hallucination prevention.

# 18. Synthetic Dataset Requirements

The initial dataset should contain interconnected records sufficient to exercise the complete workflow.

Recommended initial dataset:

| Entity | Suggested records |
|---|---:|
| Parts | 100 |
| Assemblies | 20 |
| BOM relationships | 150 |
| Variants | 5 |
| CAD metadata records | 100 |
| Requirements | 50 |
| Test cases | 60 |
| Test executions | 80 |
| Supplier notifications | 10 |
| Inventory records | 30 |
| Manufacturing orders | 20 |
| Compliance documents | 5–10 |

These counts are proposed development targets, not actual industrial data volumes.

The dataset should deliberately include:

- Deep multi-level BOM relationships.
- Shared components across variants.
- Expired effectivity relationships.
- Revision conflicts.
- Missing requirement links.
- Missing verification cases.
- Incomplete CAD metadata.
- Conflicting supplier information.
- Missing compliance evidence.

# 19. Data Quality and Integrity Requirements

The following principles must be enforced.

### Referential integrity

Every BOM link must reference valid parent and child objects.

Every verification test must reference an existing requirement.

Every evidence reference must identify an existing document.

### Revision integrity

A finding must retain the revision used during analysis.

The agent must not silently substitute a newer revision when the original record is unavailable.

### Temporal integrity

Effectivity dates must be evaluated against the analysis context.

Expired relationships must not be treated as currently applicable.

### Provenance integrity

Retrieved compliance clauses must retain their original document and page references.

### Unknown-value handling

Missing information must remain explicitly unknown.

The agent must not automatically assume that a missing property satisfies an engineering requirement.

# 20. Evaluation Test Scenarios

The data model must support the following automated tests.

| Test ID | Scenario | Expected result |
|---|---|---|
| DATA-001 | Duplicate part ID | Reject record |
| DATA-002 | Invalid BOM reference | Reject relationship |
| DATA-003 | Missing parent assembly | Detect missing dependency |
| DATA-004 | Expired effectivity | Exclude inactive relationship |
| DATA-005 | Wrong component revision | Flag inconsistency |
| DATA-006 | Missing requirement link | Trigger gap audit |
| DATA-007 | Missing test case | Report verification gap |
| DATA-008 | Invalid CAD dimensions | Reject metadata |
| DATA-009 | Missing compliance source | Mark evidence unavailable |
| DATA-010 | Missing approval | Prevent draft finalization beyond approval gate |

# 21. Safety and Governance Boundary

This data model supports investigation and controlled engineering change preparation.

The agent may:

- Analyze engineering dependencies.
- Identify potentially affected components.
- Compare CAD properties.
- Retrieve compliance evidence.
- Identify missing verification records.
- Prepare a draft ECR.
- Recommend a validation plan.

The agent must never:

- Independently certify safety.
- Approve its own engineering recommendations.
- Release production BOMs.
- Modify released product configurations without authorized human-controlled processes.

All sample data is synthetic.

Illustrative analysis-time targets, such as a 16–24-hour manual baseline versus an under-4-hour agent-assisted target, are project evaluation assumptions, not official Siemens customer statistics.

# 22. Final Data Model Principle

The data model follows one central rule:

**Every engineering object must have an identifiable source, revision, relationship, and traceable history.**

PostgreSQL provides persistent structured records.

NetworkX provides multi-hop relationship traversal.

Pydantic enforces data integrity.

ChromaDB provides document retrieval.

LangGraph coordinates the investigation.

Human approval governs the final engineering decision.

This creates the data foundation for an evidence-driven Engineering Change Impact & Compliance Analysis System.

---

**End of DATA_DICTIONARY.md**