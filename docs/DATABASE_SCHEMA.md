# DATABASE SCHEMA
## Agentic Engineering Change Impact & Compliance Analysis System

**Project:** `engineering-change-agent`  
**Document:** `DATABASE_SCHEMA.md`  
**Version:** 1.0  
**Database:** PostgreSQL  
**ORM:** SQLAlchemy  
**Graph Engine:** NetworkX  
**Status:** Proposed Implementation Design

---

# 1. Purpose

This document defines the proposed PostgreSQL database schema for the Agentic Engineering Change Impact & Compliance Analysis System.

The database stores synthetic engineering information used to investigate the impact of supplier engineering changes.

The demonstration scenario involves a supplier discontinuing synthetic connector `HV-CON-001` and proposing `HV-CON-009` as a replacement in an 800V EV traction inverter.

The database must support:

- Product and component management.
- Multi-level Bill of Materials (BOM).
- Product variants and effectivity.
- Engineering revisions.
- CAD metadata.
- Requirements and verification traceability.
- Supplier change notifications.
- Compliance evidence.
- Inventory and manufacturing exposure.
- Agent execution history.
- Engineering impact findings.
- Human approval records.
- Audit logging.

This is an independently developed database design using synthetic records. It does not represent the internal database schema of Siemens Teamcenter, Designcenter, or Polarion.

# 2. Database Technology

| Component | Technology |
|---|---|
| Database | PostgreSQL |
| ORM | SQLAlchemy |
| Data validation | Pydantic |
| Graph processing | NetworkX |
| Backend | FastAPI |
| Agent orchestration | LangGraph |
| Vector database | ChromaDB |

PostgreSQL acts as the persistent source of truth.

NetworkX loads the relevant engineering relationships into memory for graph traversal.

ChromaDB separately stores compliance document embeddings and metadata.

# 3. Database Architecture

```mermaid
flowchart TD
    A["FastAPI Backend"] --> B["SQLAlchemy ORM"]

    B --> C["PostgreSQL"]

    C --> D["Teamcenter Data"]
    C --> E["Designcenter Metadata"]
    C --> F["Polarion Data"]
    C --> G["ERP Data"]
    C --> H["Agent and Audit Data"]

    C --> I["NetworkX Graph Builder"]

    I --> J["Engineering Dependency Graph"]

    J --> K["LangGraph Agent"]

    L["ChromaDB"] --> K

    K --> M["Impact Findings"]
    M --> C
```

# 4. Database Design Principles

The schema follows these principles:

1. Normalize structured engineering records.
2. Represent BOM relationships independently.
3. Preserve component and assembly revisions.
4. Separate product variants from effectivity rules.
5. Preserve source-system identifiers.
6. Maintain requirement-to-test traceability.
7. Store agent findings separately from source engineering data.
8. Maintain an auditable execution history.
9. Require human approval before controlled workflow progression.
10. Prevent agent-generated findings from directly modifying released engineering configurations.

# 5. Logical Database Entities

The proposed database contains the following logical tables.

| Category | Table |
|---|---|
| Product structure | `parts` |
| Product structure | `assemblies` |
| Product structure | `bom_links` |
| Configuration | `variants` |
| Configuration | `bom_effectivities` |
| Revision control | `part_revisions` |
| CAD | `cad_metadata` |
| Requirements | `requirements` |
| Traceability | `requirement_part_links` |
| Verification | `test_cases` |
| Verification | `test_executions` |
| Supplier | `suppliers` |
| Engineering change | `supplier_notifications` |
| Engineering change | `change_components` |
| Manufacturing | `inventory_records` |
| Manufacturing | `purchase_orders` |
| Manufacturing | `manufacturing_orders` |
| Compliance | `compliance_documents` |
| Compliance | `evidence_references` |
| Agent | `agent_runs` |
| Agent | `impact_findings` |
| Agent | `audit_events` |
| Governance | `approval_records` |

These are proposed application-level table names, not existing Siemens database tables.

# 6. Entity Relationship Diagram

```mermaid
erDiagram

    PARTS ||--o{ PART_REVISIONS : has
    PARTS ||--o{ BOM_LINKS : appears_in
    ASSEMBLIES ||--o{ BOM_LINKS : contains

    VARIANTS ||--o{ BOM_EFFECTIVITIES : controls
    BOM_LINKS ||--o{ BOM_EFFECTIVITIES : governed_by

    PARTS ||--o{ CAD_METADATA : has

    PARTS ||--o{ REQUIREMENT_PART_LINKS : linked_to
    REQUIREMENTS ||--o{ REQUIREMENT_PART_LINKS : references

    REQUIREMENTS ||--o{ TEST_CASES : verified_by
    TEST_CASES ||--o{ TEST_EXECUTIONS : executed_as

    SUPPLIERS ||--o{ SUPPLIER_NOTIFICATIONS : submits
    SUPPLIER_NOTIFICATIONS ||--o{ CHANGE_COMPONENTS : identifies
    PARTS ||--o{ CHANGE_COMPONENTS : affected

    PARTS ||--o{ INVENTORY_RECORDS : stocked
    PARTS ||--o{ PURCHASE_ORDERS : ordered
    PARTS ||--o{ MANUFACTURING_ORDERS : consumed

    COMPLIANCE_DOCUMENTS ||--o{ EVIDENCE_REFERENCES : contains

    SUPPLIER_NOTIFICATIONS ||--o{ AGENT_RUNS : triggers
    AGENT_RUNS ||--o{ IMPACT_FINDINGS : produces
    AGENT_RUNS ||--o{ AUDIT_EVENTS : records
    AGENT_RUNS ||--o{ APPROVAL_RECORDS : requires

    IMPACT_FINDINGS ||--o{ EVIDENCE_REFERENCES : supported_by
```

# 7. Table Definitions

## 7.1 parts

Stores the master engineering component records.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| part_id | VARCHAR(100) | Unique, Not Null |
| part_number | VARCHAR(100) | Not Null |
| name | VARCHAR(255) | Not Null |
| description | TEXT | Nullable |
| part_type | VARCHAR(100) | Not Null |
| current_revision | VARCHAR(50) | Not Null |
| lifecycle_status | VARCHAR(30) | Not Null |
| manufacturer | VARCHAR(255) | Nullable |
| created_at | TIMESTAMPTZ | Not Null |
| updated_at | TIMESTAMPTZ | Not Null |

## 7.2 assemblies

Stores product assemblies and subassemblies.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| assembly_id | VARCHAR(100) | Unique, Not Null |
| name | VARCHAR(255) | Not Null |
| assembly_type | VARCHAR(100) | Not Null |
| revision | VARCHAR(50) | Not Null |
| product_id | VARCHAR(100) | Nullable |
| lifecycle_status | VARCHAR(30) | Not Null |

## 7.3 part_revisions

Maintains revision history for components.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| part_id | UUID | Foreign key |
| revision | VARCHAR(50) | Not Null |
| revision_status | VARCHAR(30) | Not Null |
| effective_date | DATE | Nullable |
| created_at | TIMESTAMPTZ | Not Null |
| source_reference | VARCHAR(255) | Nullable |

Unique constraint: `(part_id, revision)`.

Revision records should be retained rather than overwritten.

## 7.4 bom_links

Stores parent-child product structure relationships.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| bom_link_id | VARCHAR(100) | Unique |
| parent_assembly_id | UUID | Foreign key |
| child_part_id | UUID | Foreign key |
| child_revision | VARCHAR(50) | Not Null |
| quantity | NUMERIC(12,3) | Not Null |
| find_number | VARCHAR(50) | Nullable |
| relationship_status | VARCHAR(30) | Not Null |
| created_at | TIMESTAMPTZ | Not Null |

A component can appear in multiple assemblies.

## 7.5 variants

Stores configurable product variants.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| variant_id | VARCHAR(100) | Unique |
| product_id | VARCHAR(100) | Not Null |
| variant_name | VARCHAR(255) | Not Null |
| market | VARCHAR(100) | Nullable |
| configuration | JSONB | Nullable |
| status | VARCHAR(30) | Not Null |

## 7.6 bom_effectivities

Stores variant and date applicability rules.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| bom_link_id | UUID | Foreign key |
| variant_id | UUID | Foreign key |
| valid_from | DATE | Not Null |
| valid_to | DATE | Nullable |
| status | VARCHAR(30) | Not Null |

Validation:

```sql
CHECK (
    valid_to IS NULL
    OR valid_to >= valid_from
)
```

Effectivity filtering must be applied during graph construction and traversal.

## 7.7 cad_metadata

Stores extracted Designcenter-style engineering properties.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| cad_metadata_id | VARCHAR(100) | Unique |
| part_id | UUID | Foreign key |
| revision | VARCHAR(50) | Not Null |
| length_mm | NUMERIC(12,3) | Not Null |
| width_mm | NUMERIC(12,3) | Not Null |
| height_mm | NUMERIC(12,3) | Not Null |
| mounting_pitch_mm | NUMERIC(12,3) | Nullable |
| clearance_mm | NUMERIC(12,3) | Nullable |
| mass_kg | NUMERIC(12,5) | Nullable |
| temperature_limit_c | NUMERIC(8,2) | Nullable |
| voltage_rating_v | NUMERIC(12,2) | Nullable |
| current_rating_a | NUMERIC(12,2) | Nullable |
| ip_rating | VARCHAR(10) | Nullable |
| source_revision | VARCHAR(50) | Not Null |

Dimension values must be positive.

## 7.8 requirements

Stores Polarion-style engineering requirements.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| requirement_id | VARCHAR(100) | Unique |
| title | VARCHAR(255) | Not Null |
| description | TEXT | Not Null |
| category | VARCHAR(100) | Not Null |
| asil_level | VARCHAR(20) | Nullable |
| priority | VARCHAR(30) | Not Null |
| status | VARCHAR(30) | Not Null |
| revision | VARCHAR(50) | Not Null |
| source_document_id | VARCHAR(100) | Nullable |

ASIL is a categorical classification, not a numeric score.

## 7.9 requirement_part_links

Represents traceability between components and requirements.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| requirement_id | UUID | Foreign key |
| part_id | UUID | Foreign key |
| relationship_type | VARCHAR(50) | Not Null |
| source_reference | VARCHAR(255) | Nullable |

## 7.10 test_cases

Stores verification test definitions.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| test_case_id | VARCHAR(100) | Unique |
| requirement_id | UUID | Foreign key |
| title | VARCHAR(255) | Not Null |
| description | TEXT | Nullable |
| test_category | VARCHAR(100) | Not Null |
| acceptance_criteria | TEXT | Not Null |
| revision | VARCHAR(50) | Not Null |
| status | VARCHAR(30) | Not Null |

## 7.11 test_executions

Stores verification execution results.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| execution_id | VARCHAR(100) | Unique |
| test_case_id | UUID | Foreign key |
| execution_date | TIMESTAMPTZ | Not Null |
| result | VARCHAR(30) | Not Null |
| measured_values | JSONB | Nullable |
| tester | VARCHAR(100) | Nullable |
| evidence_reference | VARCHAR(255) | Nullable |

## 7.12 suppliers

Stores synthetic supplier records.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| supplier_id | VARCHAR(100) | Unique |
| supplier_name | VARCHAR(255) | Not Null |
| country | VARCHAR(100) | Nullable |
| status | VARCHAR(30) | Not Null |

## 7.13 supplier_notifications

Stores supplier PCNs.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| notification_id | VARCHAR(100) | Unique |
| supplier_id | UUID | Foreign key |
| notification_type | VARCHAR(50) | Not Null |
| reason | TEXT | Not Null |
| issue_date | DATE | Not Null |
| effective_date | DATE | Nullable |
| source_file | VARCHAR(500) | Not Null |
| status | VARCHAR(30) | Not Null |
| created_at | TIMESTAMPTZ | Not Null |

## 7.14 change_components

Identifies old and replacement components in a PCN.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| notification_id | UUID | Foreign key |
| old_part_id | UUID | Foreign key |
| new_part_id | UUID | Foreign key |
| change_type | VARCHAR(50) | Not Null |

## 7.15 inventory_records

Stores inventory exposure.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| inventory_id | VARCHAR(100) | Unique |
| part_id | UUID | Foreign key |
| plant_id | VARCHAR(100) | Not Null |
| available_quantity | INTEGER | Not Null |
| reserved_quantity | INTEGER | Not Null |
| unit | VARCHAR(20) | Not Null |
| last_updated | TIMESTAMPTZ | Not Null |

Quantities must be non-negative.

## 7.16 purchase_orders

Stores open purchase order lines associated with components.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| purchase_order_id | VARCHAR(100) | Not Null |
| part_id | UUID | Foreign key |
| supplier_id | UUID | Foreign key |
| ordered_quantity | INTEGER | Not Null |
| received_quantity | INTEGER | Not Null |
| expected_delivery_date | DATE | Nullable |
| status | VARCHAR(30) | Not Null |

## 7.17 manufacturing_orders

Stores synthetic manufacturing exposure.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| manufacturing_order_id | VARCHAR(100) | Unique |
| plant_id | VARCHAR(100) | Not Null |
| product_id | VARCHAR(100) | Not Null |
| part_id | UUID | Foreign key |
| planned_quantity | INTEGER | Not Null |
| completed_quantity | INTEGER | Not Null |
| status | VARCHAR(30) | Not Null |
| planned_start | DATE | Nullable |
| planned_end | DATE | Nullable |

## 7.18 compliance_documents

Stores compliance document metadata.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| document_id | VARCHAR(100) | Unique |
| document_name | VARCHAR(255) | Not Null |
| document_type | VARCHAR(100) | Not Null |
| revision | VARCHAR(50) | Not Null |
| publisher | VARCHAR(255) | Nullable |
| source_file | VARCHAR(500) | Not Null |
| licensing_status | VARCHAR(100) | Not Null |
| classification | VARCHAR(50) | Not Null |

Document content and embeddings are managed through the separate RAG ingestion pipeline.

## 7.19 evidence_references

Stores clause-level document evidence.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| evidence_id | VARCHAR(100) | Unique |
| document_id | UUID | Foreign key |
| page_number | INTEGER | Not Null |
| clause_id | VARCHAR(100) | Nullable |
| extracted_text | TEXT | Not Null |
| retrieval_method | VARCHAR(30) | Not Null |
| retrieval_score | NUMERIC(8,5) | Nullable |
| document_revision | VARCHAR(50) | Not Null |

## 7.20 agent_runs

Stores LangGraph execution metadata.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| run_id | VARCHAR(100) | Unique |
| notification_id | UUID | Foreign key |
| started_at | TIMESTAMPTZ | Not Null |
| completed_at | TIMESTAMPTZ | Nullable |
| execution_status | VARCHAR(30) | Not Null |
| current_node | VARCHAR(100) | Nullable |
| iteration_count | INTEGER | Not Null |
| unresolved_issue_count | INTEGER | Not Null |
| checkpoint_reference | VARCHAR(255) | Nullable |

Detailed LangGraph checkpoints may be stored through a compatible persistent checkpointer. The checkpoint reference links the application record to that workflow state.

## 7.21 impact_findings

Stores agent-generated engineering findings.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| finding_id | VARCHAR(100) | Unique |
| run_id | UUID | Foreign key |
| object_type | VARCHAR(50) | Not Null |
| object_id | VARCHAR(100) | Not Null |
| impact_category | VARCHAR(100) | Not Null |
| severity | VARCHAR(30) | Not Null |
| description | TEXT | Not Null |
| evidence_ids | JSONB | Nullable |
| validation_status | VARCHAR(30) | Not Null |
| confidence | NUMERIC(5,4) | Nullable |
| requires_human_review | BOOLEAN | Not Null |

The object reference is a typed logical reference. Application-level validation must verify that the referenced engineering object exists.

## 7.22 audit_events

Stores execution and tool-call history.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| audit_event_id | VARCHAR(100) | Unique |
| run_id | UUID | Foreign key |
| event_type | VARCHAR(100) | Not Null |
| node_name | VARCHAR(100) | Nullable |
| tool_name | VARCHAR(100) | Nullable |
| input_summary | JSONB | Nullable |
| output_summary | JSONB | Nullable |
| timestamp | TIMESTAMPTZ | Not Null |
| outcome | VARCHAR(30) | Not Null |

Audit records should be append-only through application policy.

## 7.23 approval_records

Stores human approval decisions.

| Column | PostgreSQL Type | Constraint |
|---|---|---|
| id | UUID | Primary key |
| approval_id | VARCHAR(100) | Unique |
| run_id | UUID | Foreign key |
| reviewer_id | VARCHAR(100) | Not Null |
| decision | VARCHAR(50) | Not Null |
| comments | TEXT | Nullable |
| decision_timestamp | TIMESTAMPTZ | Not Null |
| report_revision | VARCHAR(50) | Not Null |

Approval decisions must originate from authenticated human reviewers.

# 8. Important Indexes

The following indexes are recommended for the initial implementation.

```sql
CREATE INDEX idx_parts_part_id
ON parts(part_id);

CREATE INDEX idx_bom_parent
ON bom_links(parent_assembly_id);

CREATE INDEX idx_bom_child
ON bom_links(child_part_id);

CREATE INDEX idx_bom_revision
ON bom_links(child_revision);

CREATE INDEX idx_effectivity_variant
ON bom_effectivities(variant_id);

CREATE INDEX idx_cad_part
ON cad_metadata(part_id);

CREATE INDEX idx_requirement_part
ON requirement_part_links(part_id);

CREATE INDEX idx_test_requirement
ON test_cases(requirement_id);

CREATE INDEX idx_notification_status
ON supplier_notifications(status);

CREATE INDEX idx_agent_run_status
ON agent_runs(execution_status);

CREATE INDEX idx_findings_run
ON impact_findings(run_id);

CREATE INDEX idx_audit_run_timestamp
ON audit_events(run_id, timestamp);
```

These indexes should be introduced after the corresponding tables have been created.

# 9. SQLAlchemy Model Structure

Use SQLAlchemy declarative models to represent the PostgreSQL schema.

Example:

```python
from datetime import datetime
from uuid import UUID, uuid4

from sqlalchemy import (
    String,
    Text,
    DateTime,
)
from sqlalchemy.dialects.postgresql import UUID as PGUUID
from sqlalchemy.orm import (
    DeclarativeBase,
    Mapped,
    mapped_column,
)


class Base(DeclarativeBase):
    pass


class Part(Base):
    __tablename__ = "parts"

    id: Mapped[UUID] = mapped_column(
        PGUUID(as_uuid=True),
        primary_key=True,
        default=uuid4
    )

    part_id: Mapped[str] = mapped_column(
        String(100),
        unique=True,
        nullable=False
    )

    part_number: Mapped[str] = mapped_column(
        String(100),
        nullable=False
    )

    name: Mapped[str] = mapped_column(
        String(255),
        nullable=False
    )

    description: Mapped[str | None] = mapped_column(
        Text,
        nullable=True
    )

    current_revision: Mapped[str] = mapped_column(
        String(50),
        nullable=False
    )

    lifecycle_status: Mapped[str] = mapped_column(
        String(30),
        nullable=False
    )

    created_at: Mapped[datetime] = mapped_column(
        DateTime(timezone=True),
        default=datetime.utcnow
    )
```

The remaining models should follow the same declarative pattern, with explicit relationships and database constraints.

# 10. Example Database Queries

## 10.1 Retrieve a component

```sql
SELECT *
FROM parts
WHERE part_id = 'HV-CON-001';
```

## 10.2 Find assemblies containing a component

```sql
SELECT
    b.bom_link_id,
    a.assembly_id,
    a.name,
    b.child_revision
FROM bom_links b
JOIN assemblies a
    ON b.parent_assembly_id = a.id
JOIN parts p
    ON b.child_part_id = p.id
WHERE p.part_id = 'HV-CON-001';
```

## 10.3 Find requirements connected to a component

```sql
SELECT
    r.requirement_id,
    r.title,
    r.category,
    r.asil_level
FROM requirements r
JOIN requirement_part_links l
    ON r.id = l.requirement_id
JOIN parts p
    ON p.id = l.part_id
WHERE p.part_id = 'HV-CON-001';
```

## 10.4 Find verification cases

```sql
SELECT
    t.test_case_id,
    t.title,
    t.status
FROM test_cases t
JOIN requirements r
    ON t.requirement_id = r.id
WHERE r.requirement_id = 'REQ-HV-014';
```

## 10.5 Retrieve findings for an agent run

```sql
SELECT *
FROM impact_findings
WHERE run_id = (
    SELECT id
    FROM agent_runs
    WHERE run_id = 'RUN-000001'
);
```

# 11. Data Integrity Constraints

The following constraints must be enforced.

| Constraint | Expected behavior |
|---|---|
| Unique part identifier | Reject duplicates |
| Valid foreign keys | Reject missing references |
| Positive dimensions | Reject invalid CAD measurements |
| Valid BOM quantity | Reject non-positive quantities |
| Valid effectivity | Reject invalid date intervals |
| Valid inventory | Reject negative quantities |
| Valid test result | Allow controlled result values only |
| Valid ASIL | Allow QM and ASIL-A through ASIL-D |
| Valid revision | Require an existing revision |
| Valid approval | Require authenticated reviewer |
| Evidence provenance | Require source document reference |

Application-level validation is also required for relationships that cannot be safely enforced through ordinary foreign keys.

# 12. Database Migration Strategy

Use Alembic with SQLAlchemy for schema version control.

Recommended migration sequence:

1. Create the database.
2. Create core part and assembly records.
3. Create BOM relationships.
4. Create variant and effectivity records.
5. Create CAD metadata.
6. Create requirements and test tables.
7. Create supplier notification tables.
8. Create ERP and manufacturing tables.
9. Create compliance metadata tables.
10. Create agent execution and audit tables.
11. Create approval tables.
12. Add indexes and constraints.

Database changes must be version-controlled through migrations rather than manually modifying production schema.

# 13. Graph Integration

NetworkX will load engineering relationships from PostgreSQL.

The graph builder should:

1. Retrieve relevant assemblies.
2. Retrieve BOM links.
3. Resolve component revisions.
4. Apply variant filters.
5. Apply effectivity filters.
6. Add engineering object nodes.
7. Add dependency edges.
8. Preserve source identifiers and revision metadata.

The graph is a derived analysis structure. PostgreSQL remains the persistent source of truth.

# 14. Agent Integration

LangGraph uses database records to execute the engineering impact workflow.

The main execution sequence is:

```text
Supplier Notification
        |
        v
Create Agent Run
        |
        v
Load Engineering Records
        |
        v
Build NetworkX Graph
        |
        v
Discover Affected Components
        |
        v
Analyze CAD and Requirements
        |
        v
Run Engineering Validation
        |
        v
Store Impact Findings
        |
        v
Perform Gap Audit
        |
        v
Human Approval Gate
        |
        v
Prepare Draft ECR
```

The workflow must use persistent state and audit records.

The mandatory HITL boundary is implemented using:

```python
interrupt_before=["human_approval_gate"]
```

A missing or rejected approval must not be interpreted as authorization.

# 15. Backup and Recovery

The initial development environment should support:

- PostgreSQL volume persistence.
- Database export and restore.
- Version-controlled migrations.
- Synthetic dataset regeneration.
- Agent execution checkpoint persistence.
- Audit record preservation.

Example backup command:

```bash
pg_dump -U postgres engineering_change_db \
    > engineering_change_backup.sql
```

Example restoration:

```bash
psql -U postgres engineering_change_db \
    < engineering_change_backup.sql
```

Credentials should be supplied through the environment, not committed to source control.

# 16. Testing Strategy

Database tests should use an isolated test database.

Recommended test cases:

| Test ID | Test | Expected result |
|---|---|---|
| DB-001 | Insert valid component | Success |
| DB-002 | Duplicate component ID | Rejected |
| DB-003 | Invalid BOM foreign key | Rejected |
| DB-004 | Valid BOM hierarchy | Stored correctly |
| DB-005 | Expired effectivity | Excluded from active traversal |
| DB-006 | Revision mismatch | Detected |
| DB-007 | Requirement traceability | Correct relationship |
| DB-008 | Missing test case | Gap detected |
| DB-009 | Invalid CAD dimensions | Rejected |
| DB-010 | Missing approval | Workflow remains blocked |

# 17. Implementation Priorities

| Phase | Task | Priority |
|---|---|---|
| 1 | PostgreSQL setup | Mandatory |
| 2 | SQLAlchemy Base and configuration | Mandatory |
| 3 | Parts and assemblies | Mandatory |
| 4 | BOM and effectivity relationships | Mandatory |
| 5 | CAD metadata | Mandatory |
| 6 | Requirements and verification | Mandatory |
| 7 | Supplier notifications | Mandatory |
| 8 | ERP and manufacturing | Mandatory |
| 9 | Compliance evidence metadata | Mandatory |
| 10 | Agent and audit records | Mandatory |
| 11 | Approval records | Mandatory |
| 12 | Index optimization | Recommended |

# 18. Safety and Governance

The database supports analysis and draft engineering change preparation only.

The AI agent cannot:

- Certify engineering safety.
- Approve its own findings.
- Release production BOMs.
- Bypass engineering authorization.

All engineering decisions must remain traceable to their source data, validation evidence, and human approval.

All example part identifiers, measurements, and records are synthetic.

The project evaluation targets are illustrative and must not be represented as official Siemens customer performance statistics.

# 19. Final Design Principle

The database is the persistent foundation of the engineering digital thread.

PostgreSQL stores the engineering records and their relationships.

NetworkX discovers multi-level dependencies.

SQLAlchemy manages database interactions.

Pydantic validates incoming records.

LangGraph orchestrates the analysis.

ChromaDB manages compliance document retrieval.

The result is a structured, traceable, and independently implementable engineering change analysis platform.

---

**End of DATABASE_SCHEMA.md**