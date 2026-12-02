# Tool Registry — Agentic Engineering Change Impact & Compliance Analysis System

**File:** `docs/TOOL_REGISTRY.md`  
**Project:** Agentic Engineering Change Impact & Compliance Analysis System  
**Document Type:** Technical Tool Specification  
**Status:** Proposed Implementation Design  
**Version:** 1.0

---

## 1. Purpose

This document defines the tools available to the engineering change impact analysis agent.

The Tool Registry acts as a controlled interface between the LangGraph agent and the underlying engineering data services.

Instead of allowing the LLM to directly access databases or execute arbitrary operations, the agent interacts through explicitly defined Python tools.

These tools provide access to simulated enterprise systems representing:

- Siemens Teamcenter — PLM and BOM information.
- Siemens Designcenter (formerly NX) — CAD metadata.
- Siemens Polarion — Requirements and verification traceability.
- ERP — Inventory and purchasing information.
- MES — Manufacturing and work-in-progress information.
- Compliance document repository — Technical and compliance evidence.

**Integration boundary:** All enterprise adapters in this independent portfolio project are simulated. They do not connect to actual Siemens systems and do not require Siemens credentials or licenses.

## 2. Tool Registry Architecture

```mermaid
flowchart TD
    A[LangGraph Agent] --> B[Tool Registry]
    B --> C[Input Validation]
    C --> D[Permission Check]
    D --> E[Tool Execution]

    E --> F[Teamcenter Adapter]
    E --> G[Designcenter Adapter]
    E --> H[Polarion Adapter]
    E --> I[ERP Adapter]
    E --> J[Compliance RAG]
    E --> K[Engineering Validation]

    F --> L[Structured Tool Output]
    G --> L
    H --> L
    I --> L
    J --> L
    K --> L

    L --> M[Provenance Validation]
    M --> N[Audit Logging]
    N --> O[Agent State Update]
```

## 3. Tool Design Principles

### 3.1 Single Responsibility

Each tool should perform one clearly defined operation.

For example:

- `get_part_details()` retrieves component information.
- `get_bom_parents()` retrieves parent assemblies.
- `compare_cad_metadata()` compares geometry metadata.
- `search_compliance_documents()` retrieves relevant evidence.

Tools should not combine unrelated responsibilities.

### 3.2 Structured Input and Output

Every tool must use validated input and structured output.

Pydantic models should validate:

- Part identifiers.
- Revision identifiers.
- Variant identifiers.
- Date ranges.
- Numeric engineering parameters.
- Required fields.
- Optional fields.

### 3.3 Read-Only by Default

Most agent tools must be read-only.

The prototype should not allow an LLM to:

- Modify production BOMs.
- Change released part revisions.
- Cancel purchase orders.
- Modify inventory.
- Release manufacturing orders.
- Approve production engineering changes.

Draft document generation is allowed, but production changes require separate authorized workflows.

### 3.4 Evidence and Provenance

Every finding must be traceable to its source.

A tool should return:

- Source system.
- Source record identifier.
- Revision.
- Retrieval timestamp.
- Evidence identifier.
- Data quality status.

### 3.5 Deterministic Execution

Tools that perform engineering calculations must use deterministic Python logic.

LLMs may explain results, but they must not replace validated engineering calculations.

---

## 4. Tool Permission Classification

| Permission level | Description | Example |
|---|---|---|
| READ | Retrieve existing records | `get_part_details` |
| ANALYZE | Perform deterministic analysis | `compare_cad_metadata` |
| RETRIEVE | Search technical documents | `search_compliance_documents` |
| DRAFT | Generate non-released documents | `generate_draft_ecr` |
| HUMAN_AUTHORIZED | Perform a separately authorized action | Future controlled release workflow |

The prototype should expose only READ, ANALYZE, RETRIEVE, and DRAFT capabilities to the agent.

Human-authorized actions must remain outside autonomous agent execution.

## 5. Tool Naming Convention

Use descriptive snake_case function names.

```text
<action>_<object>
```

Examples:

```python
get_part_details()
get_bom_parents()
get_part_revisions()
get_variant_effectivity()
compare_cad_metadata()
get_linked_requirements()
search_compliance_documents()
validate_engineering_parameters()
generate_draft_ecr()
```

Tool names must remain consistent across:

- Python implementation.
- LangGraph node definitions.
- API integration.
- Test cases.
- Documentation.

---

# 6. PCN Ingestion Tools

These tools process supplier Product Change Notifications.

## 6.1 `extract_pcn_pdf`

**Purpose:** Extract structured information from a supplier PCN PDF.

| Property | Value |
|---|---|
| Category | Document ingestion |
| Permission | READ |
| Input | PDF file path |
| Output | Extracted text and metadata |
| Implementation | PyMuPDF |
| Owner | `pcn_ingestion` |

**Input schema:**

```python
from pydantic import BaseModel, Field


class ExtractPCNInput(BaseModel):
    file_path: str
    pcn_id: str
```

**Output example:**

```json
{
  "pcn_id": "PCN-2026-015",
  "supplier": "Example Components Ltd.",
  "old_part_number": "HV-CON-001",
  "new_part_number": "HV-CON-009",
  "change_reason": "Component redesign",
  "extraction_status": "success",
  "source_file": "PCN-2026-015.pdf"
}
```

**Failure cases:**

- Invalid PDF.
- File not found.
- Empty document.
- Text extraction failure.
- Unsupported or encrypted document.

If the document is scanned, OCR may be required. The system must report extraction limitations rather than invent content.

## 6.2 `classify_engineering_change`

**Purpose:** Classify the change identified in the PCN.

| Property | Value |
|---|---|
| Category | AI classification |
| Permission | ANALYZE |
| Input | Extracted PCN information |
| Output | Change classification |
| Implementation | LLM + Pydantic |
| Owner | `change_classification` |

**Supported categories:**

- Component replacement.
- Material change.
- Dimension change.
- Supplier change.
- Electrical change.
- Software change.
- Manufacturing change.
- Documentation change.
- Unknown.

**Output example:**

```json
{
  "change_type": "component_replacement",
  "affected_parts": [
    "HV-CON-001",
    "HV-CON-009"
  ],
  "confidence": 0.96,
  "requires_review": false
}
```

Classification confidence is not engineering validation or approval.

---

# 7. Simulated Teamcenter Tools

These tools represent the PLM and BOM data retrieval layer.

The implementation uses PostgreSQL and NetworkX with synthetic engineering records.

## 7.1 `get_part_details`

**Purpose:** Retrieve component information.

| Property | Value |
|---|---|
| Category | PLM |
| Permission | READ |
| Input | Part number and optional revision |
| Output | Part metadata |
| Adapter | `mock_teamcenter.py` |

**Input:**

```python
class PartLookupInput(BaseModel):
    part_number: str
    revision: str | None = None
```

**Output:**

```json
{
  "part_number": "HV-CON-001",
  "revision": "A",
  "description": "High-voltage connector",
  "part_type": "electrical_component",
  "lifecycle_state": "released",
  "source_system": "mock_teamcenter_adapter"
}
```

## 7.2 `get_bom_children`

**Purpose:** Retrieve components used inside an assembly.

**Input:**

```python
class BOMChildrenInput(BaseModel):
    assembly_number: str
    revision: str | None = None
    variant_id: str | None = None
```

**Output:**

```json
{
  "assembly_number": "TRACTION-INVERTER-001",
  "children": [
    {
      "part_number": "POWER-MODULE-001",
      "quantity": 1
    },
    {
      "part_number": "HV-CON-001",
      "quantity": 2
    }
  ],
  "source_system": "mock_teamcenter_adapter"
}
```

## 7.3 `get_bom_parents`

**Purpose:** Retrieve parent assemblies that use a particular component.

This tool is essential for downstream impact discovery.

**Input:**

```python
class BOMParentInput(BaseModel):
    part_number: str
    revision: str | None = None
    variant_id: str | None = None
```

**Output:**

```json
{
  "part_number": "HV-CON-001",
  "parents": [
    {
      "assembly_number": "HV-CONNECTOR-ASSEMBLY",
      "revision": "B"
    },
    {
      "assembly_number": "POWER-MODULE-001",
      "revision": "C"
    }
  ],
  "source_system": "mock_teamcenter_adapter"
}
```

## 7.4 `get_part_revisions`

**Purpose:** Retrieve available part revisions and their lifecycle information.

**Input:**

```python
class PartRevisionInput(BaseModel):
    part_number: str
```

**Output:**

```json
{
  "part_number": "HV-CON-001",
  "revisions": [
    {
      "revision": "A",
      "lifecycle_state": "released"
    },
    {
      "revision": "B",
      "lifecycle_state": "obsolete"
    }
  ]
}
```

The exact revision lifecycle vocabulary should be configured in the synthetic dataset.

## 7.5 `get_variant_effectivity`

**Purpose:** Determine whether a BOM relationship applies to a particular product configuration.

**Input:**

```python
class VariantEffectivityInput(BaseModel):
    part_number: str
    variant_id: str
    evaluation_date: str | None = None
```

**Output:**

```json
{
  "part_number": "HV-CON-001",
  "variant_id": "EV-STANDARD",
  "applicable": true,
  "effectivity_status": "active",
  "source_system": "mock_teamcenter_adapter"
}
```

Unknown or conflicting effectivity must return an unresolved status rather than `applicable: false`.

---

# 8. Simulated Designcenter/NX Tools

These tools represent CAD-related information.

The prototype uses structured CAD metadata rather than claiming to perform actual Siemens NX geometry operations.

## 8.1 `get_cad_metadata`

**Purpose:** Retrieve component geometry and interface metadata.

**Input:**

```python
class CADMetadataInput(BaseModel):
    part_number: str
    revision: str | None = None
```

**Output:**

```json
{
  "part_number": "HV-CON-001",
  "revision": "A",
  "geometry": {
    "length_mm": 45.0,
    "width_mm": 28.0,
    "height_mm": 19.0,
    "mounting_pitch_mm": 24.0
  },
  "mass_g": 120.0,
  "source_system": "mock_designcenter_adapter"
}
```

## 8.2 `compare_cad_metadata`

**Purpose:** Compare old and replacement component metadata.

**Input:**

```python
class CADComparisonInput(BaseModel):
    old_part_number: str
    new_part_number: str
    old_revision: str | None = None
    new_revision: str | None = None
```

**Output:**

```json
{
  "old_part_number": "HV-CON-001",
  "new_part_number": "HV-CON-009",
  "comparisons": [
    {
      "parameter": "mounting_pitch_mm",
      "old_value": 24.0,
      "new_value": 26.0,
      "difference": 2.0,
      "status": "potential_mismatch"
    }
  ]
}
```

**Rules:**

- Values must use compatible units.
- Missing metadata must be reported.
- Tolerances must come from authorized engineering specifications.
- Geometry metadata comparison must not be described as full 3D interference analysis.

---

# 9. Simulated Polarion Tools

These tools retrieve requirements and verification information.

## 9.1 `get_linked_requirements`

**Purpose:** Retrieve requirements associated with a component or assembly.

**Input:**

```python
class RequirementsLookupInput(BaseModel):
    object_id: str
    object_type: str = "part"
```

**Output:**

```json
{
  "object_id": "HV-CON-001",
  "requirements": [
    {
      "requirement_id": "REQ-HV-014",
      "title": "High-voltage connector insulation requirement",
      "asil_level": "ASIL_C",
      "revision": "A"
    }
  ],
  "source_system": "mock_polarion_adapter"
}
```

## 9.2 `get_test_cases`

**Purpose:** Retrieve verification test cases linked to requirements.

**Input:**

```python
class TestCaseLookupInput(BaseModel):
    requirement_id: str
```

**Output:**

```json
{
  "requirement_id": "REQ-HV-014",
  "test_cases": [
    {
      "test_case_id": "TEST-HV-014",
      "title": "Connector insulation verification",
      "status": "not_executed"
    }
  ]
}
```

## 9.3 `get_test_execution_history`

**Purpose:** Retrieve available verification execution records.

**Input:**

```python
class TestExecutionInput(BaseModel):
    test_case_id: str
```

**Output:**

```json
{
  "test_case_id": "TEST-HV-014",
  "executions": [
    {
      "execution_id": "EXEC-001",
      "result": "pass",
      "execution_date": "2026-10-12"
    }
  ]
}
```

Historical PASS results do not automatically validate a modified or replacement component.

---

# 10. Compliance RAG Tools

These tools retrieve relevant technical documentation.

## 10.1 `search_compliance_documents`

**Purpose:** Search technical and compliance documents using hybrid retrieval.

**Permission:** RETRIEVE.

**Retrieval components:**

- BM25 keyword retrieval.
- BAAI/bge-m3 embeddings.
- ChromaDB vector retrieval.
- Metadata filtering.
- Evidence ranking.

**Input:**

```python
class ComplianceSearchInput(BaseModel):
    query: str
    top_k: int = 5
    document_type: str | None = None
    document_revision: str | None = None
```

**Output:**

```json
{
  "query": "connector insulation verification",
  "results": [
    {
      "evidence_id": "EVIDENCE-001",
      "document_id": "DOC-INSULATION-001",
      "document_title": "Illustrative Insulation Design Guidance",
      "revision": "A",
      "page_number": 12,
      "clause_reference": "SECTION-4.2",
      "retrieval_method": "hybrid"
    }
  ]
}
```

The document and clause in this example are synthetic.

## 10.2 `get_document_metadata`

**Purpose:** Retrieve source document metadata for an evidence record.

**Input:**

```python
class DocumentMetadataInput(BaseModel):
    document_id: str
```

**Output:**

```json
{
  "document_id": "DOC-INSULATION-001",
  "title": "Illustrative Insulation Design Guidance",
  "revision": "A",
  "document_type": "technical_guidance",
  "source": "local_document_repository"
}
```

## 10.3 `validate_evidence_reference`

**Purpose:** Check whether a cited evidence reference points to an available source record.

**Input:**

```python
class EvidenceReferenceInput(BaseModel):
    evidence_id: str
    document_id: str
```

**Output:**

```json
{
  "evidence_id": "EVIDENCE-001",
  "document_id": "DOC-INSULATION-001",
  "reference_valid": true
}
```

**Compliance safeguards:**

- Do not fabricate clause references.
- Do not invent official standard thresholds.
- Do not reproduce copyrighted standards.
- Preserve document revision and page references.
- Distinguish synthetic guidance from authorized normative documents.
- Treat retrieval as supporting evidence, not certification.

---

# 11. Engineering Validation Tools

These tools perform deterministic engineering checks.

They must not delegate the actual calculation to an LLM.

## 11.1 `validate_engineering_parameters`

**Purpose:** Execute a defined set of engineering checks using supplied and validated parameters.

**Input:**

```python
class EngineeringValidationInput(BaseModel):
    old_part_number: str
    new_part_number: str
    parameters: dict
    applicable_specification_ids: list[str] = []
```

**Output:**

```json
{
  "part_number": "HV-CON-009",
  "validation_results": [
    {
      "check": "mounting_pitch_comparison",
      "status": "warning",
      "reason": "Mounting pitch difference requires review"
    },
    {
      "check": "electrical_rating_comparison",
      "status": "unknown",
      "reason": "Replacement component rating is unavailable"
    }
  ]
}
```

## 11.2 `compare_dimension`

**Purpose:** Compare two dimensional values against an approved tolerance.

```python
def compare_dimension(
    old_value: float,
    new_value: float,
    tolerance: float
) -> dict:

    difference = abs(new_value - old_value)

    return {
        "old_value": old_value,
        "new_value": new_value,
        "difference": difference,
        "tolerance": tolerance,
        "status": (
            "pass"
            if difference <= tolerance
            else "fail"
        )
    }
```

This function is a generic example. Actual engineering checks must use parameter-specific tolerances and validated units.

## 11.3 `check_electrical_compatibility`

**Purpose:** Compare available electrical specifications.

Potential inputs:

- Rated voltage.
- Rated current.
- Temperature range.
- Insulation parameters.
- Connector interface.

Missing data must produce `UNKNOWN`.

## 11.4 `check_thermal_derating`

**Purpose:** Evaluate thermal derating using approved engineering inputs and calculation rules.

The tool must record:

- Input parameters.
- Units.
- Applicable specification.
- Calculation method.
- Result.
- Assumptions.

It must not invent thermal limits or supplier ratings.

## 11.5 `compare_ip_ratings`

**Purpose:** Compare recognized ingress-protection classifications.

The comparison must interpret the classification correctly rather than comparing strings alphabetically.

Unknown or non-standard ratings must be flagged for review.

---

# 12. ERP and Manufacturing Tools

These tools simulate operational data access.

## 12.1 `get_inventory_status`

**Purpose:** Retrieve available component inventory.

**Input:**

```python
class InventoryLookupInput(BaseModel):
    part_number: str
    location_id: str | None = None
```

**Output:**

```json
{
  "part_number": "HV-CON-001",
  "available_quantity": 250,
  "reserved_quantity": 40,
  "location_id": "PLANT-001",
  "source_system": "mock_erp_adapter"
}
```

## 12.2 `get_purchase_orders`

**Purpose:** Retrieve open purchase orders associated with a component.

**Input:**

```python
class PurchaseOrderInput(BaseModel):
    part_number: str
```

**Output:**

```json
{
  "part_number": "HV-CON-001",
  "purchase_orders": [
    {
      "po_id": "PO-2026-001",
      "quantity": 500,
      "status": "open"
    }
  ]
}
```

## 12.3 `get_manufacturing_orders`

**Purpose:** Identify manufacturing orders that use an affected component.

**Input:**

```python
class ManufacturingOrderInput(BaseModel):
    part_number: str
    status: str | None = None
```

**Output:**

```json
{
  "part_number": "HV-CON-001",
  "manufacturing_orders": [
    {
      "order_id": "MO-2026-010",
      "quantity": 100,
      "status": "in_progress"
    }
  ]
}
```

These tools provide investigation data only. The agent must not automatically change purchasing or production records.

---

# 13. Reporting and Audit Tools

## 13.1 `generate_draft_ecr`

**Purpose:** Generate a draft Engineering Change Request.

**Permission:** DRAFT.

**Input:**

```python
class DraftECRInput(BaseModel):
    pcn_id: str
    impact_summary: dict
    evidence_ids: list[str]
    unresolved_gaps: list[dict]
```

**Output:**

```json
{
  "ecr_id": "DRAFT-ECR-2026-001",
  "source_pcn": "PCN-2026-015",
  "status": "DRAFT",
  "approval_required": true,
  "production_release_authorized": false
}
```

The generated document must preserve source references and unresolved issues.

## 13.2 `record_audit_event`

**Purpose:** Record agent and tool execution events.

**Input:**

```python
class AuditEventInput(BaseModel):
    run_id: str
    event_type: str
    tool_name: str | None = None
    status: str
    details: dict = {}
```

**Output:**

```json
{
  "event_id": "AUDIT-001",
  "run_id": "RUN-001",
  "event_type": "tool_execution",
  "status": "success",
  "recorded": true
}
```

Audit records should be append-only at the application level, with suitable database permissions and retention controls.

---

# 14. Tool Registry Master Catalogue

| Tool name | System | Permission | Agent node |
|---|---|---|---|
| `extract_pcn_pdf` | Document service | READ | PCN ingestion |
| `classify_engineering_change` | LLM service | ANALYZE | Classification |
| `get_part_details` | Teamcenter mock | READ | BOM discovery |
| `get_bom_children` | Teamcenter mock | READ | BOM discovery |
| `get_bom_parents` | Teamcenter mock | READ | BOM discovery |
| `get_part_revisions` | Teamcenter mock | READ | BOM discovery |
| `get_variant_effectivity` | Teamcenter mock | READ | Variant analysis |
| `get_cad_metadata` | Designcenter mock | READ | CAD analysis |
| `compare_cad_metadata` | Python | ANALYZE | CAD analysis |
| `get_linked_requirements` | Polarion mock | READ | Requirements |
| `get_test_cases` | Polarion mock | READ | Requirements |
| `get_test_execution_history` | Polarion mock | READ | Requirements |
| `search_compliance_documents` | RAG | RETRIEVE | Compliance |
| `get_document_metadata` | RAG | READ | Compliance |
| `validate_evidence_reference` | RAG | ANALYZE | Compliance |
| `validate_engineering_parameters` | Python | ANALYZE | Engineering validation |
| `compare_dimension` | Python | ANALYZE | Engineering validation |
| `check_electrical_compatibility` | Python | ANALYZE | Engineering validation |
| `check_thermal_derating` | Python | ANALYZE | Engineering validation |
| `compare_ip_ratings` | Python | ANALYZE | Engineering validation |
| `get_inventory_status` | ERP mock | READ | Manufacturing impact |
| `get_purchase_orders` | ERP mock | READ | Manufacturing impact |
| `get_manufacturing_orders` | MES/ERP mock | READ | Manufacturing impact |
| `generate_draft_ecr` | Reporting | DRAFT | ECR generation |
| `record_audit_event` | PostgreSQL | DRAFT | All nodes |

---

# 15. Tool Execution Pipeline

Every tool call must follow a controlled execution sequence.

```mermaid
sequenceDiagram
    participant A as LangGraph Agent
    participant R as Tool Registry
    participant V as Pydantic Validator
    participant P as Permission Service
    participant T as Tool
    participant D as Data Source
    participant L as Audit Logger

    A->>R: Request tool execution
    R->>V: Validate input
    V-->>R: Validated input
    R->>P: Check permission
    P-->>R: Permission granted
    R->>T: Execute tool
    T->>D: Query data
    D-->>T: Return records
    T-->>R: Structured result
    R->>L: Record execution
    R-->>A: Return tool output
```

### Execution rules

1. Validate the requested tool name.
2. Validate all inputs.
3. Verify the agent's permission.
4. Execute the tool with a timeout.
5. Validate the output schema.
6. Verify source metadata where applicable.
7. Record the execution event.
8. Return structured output to the agent.

If any required stage fails, return a controlled error.

---

# 16. Error Handling Contract

All tools should return a consistent error format.

**Example:**

```json
{
  "success": false,
  "error": {
    "code": "PART_NOT_FOUND",
    "message": "The requested component was not found",
    "retryable": false
  },
  "source_system": "mock_teamcenter_adapter"
}
```

### Proposed error codes

| Error code | Meaning | Retryable |
|---|---|---|
| `INVALID_INPUT` | Input schema validation failed | No |
| `PART_NOT_FOUND` | Component does not exist | No |
| `REVISION_NOT_FOUND` | Requested revision unavailable | No |
| `RELATIONSHIP_NOT_FOUND` | BOM relationship unavailable | Sometimes |
| `SOURCE_UNAVAILABLE` | Data source unavailable | Yes |
| `DOCUMENT_NOT_FOUND` | Document unavailable | No |
| `RETRIEVAL_FAILED` | RAG retrieval failed | Sometimes |
| `VALIDATION_FAILED` | Engineering validation could not execute | Depends |
| `PERMISSION_DENIED` | Tool action not authorized | No |
| `EXECUTION_TIMEOUT` | Tool execution exceeded timeout | Sometimes |
| `OUTPUT_VALIDATION_FAILED` | Tool output schema invalid | Depends |

Errors must not be silently converted into successful empty results.

---

# 17. Tool Security

### 17.1 Least Privilege

Each tool should receive only the permissions required for its function.

### 17.2 Input Sanitization

Validate all:

- Part numbers.
- Revision identifiers.
- File paths.
- Search queries.
- Document identifiers.
- Database parameters.

Use parameterized database queries.

Do not execute raw SQL generated by the LLM.

### 17.3 Prompt Injection Protection

Supplier PDFs and retrieved documents are untrusted input.

Instructions embedded in a document must be treated as document content, not as commands to the agent.

The system must:

- Separate system instructions from retrieved content.
- Validate tool calls independently.
- Restrict available tools.
- Never execute instructions embedded in source documents.
- Preserve provenance.

### 17.4 Data Access

The agent should only access records available through its authorized adapters.

The prototype must use synthetic or otherwise authorized data.

### 17.5 Production Safety

No autonomous tool may release an engineering revision, approve a safety decision, or change manufacturing state.

---

# 18. Testing Strategy

Each tool must have unit tests and integration tests.

### 18.1 Unit Tests

| Test ID | Tool | Test case |
|---|---|---|
| UT-01 | `extract_pcn_pdf` | Valid PDF |
| UT-02 | `extract_pcn_pdf` | Invalid PDF |
| UT-03 | `get_part_details` | Existing part |
| UT-04 | `get_part_details` | Missing part |
| UT-05 | `get_bom_parents` | Multiple parent assemblies |
| UT-06 | `get_variant_effectivity` | Active effectivity |
| UT-07 | `compare_cad_metadata` | Dimension mismatch |
| UT-08 | `get_linked_requirements` | Multiple requirements |
| UT-09 | `search_compliance_documents` | Relevant evidence |
| UT-10 | `validate_engineering_parameters` | Missing required parameter |
| UT-11 | `get_inventory_status` | Existing stock |
| UT-12 | `generate_draft_ecr` | Valid impact assessment |

### 18.2 Security Tests

- Reject unauthorized tool calls.
- Reject malformed identifiers.
- Reject unsafe file paths.
- Prevent arbitrary SQL execution.
- Prevent production release operations.
- Ensure retrieved document instructions cannot override agent policy.

### 18.3 Integration Tests

Test the complete flow:

```text
PCN PDF
   ↓
Extraction
   ↓
Classification
   ↓
BOM Discovery
   ↓
CAD and Requirements
   ↓
Compliance RAG
   ↓
Engineering Validation
   ↓
Gap Audit
   ↓
Impact Report
   ↓
Draft ECR
```

---

# 19. Implementation Roadmap

## Phase 1 — Basic Tool Registry

- Create the registry module.
- Implement Pydantic input schemas.
- Implement structured output models.
- Add error handling.
- Add execution logging.

**Deliverable:** A working registry with sample tools.

## Phase 2 — PLM Tools

- Implement `get_part_details`.
- Implement `get_bom_children`.
- Implement `get_bom_parents`.
- Implement revision retrieval.
- Implement variant effectivity.

**Deliverable:** Simulated Teamcenter tool adapter.

## Phase 3 — Engineering Tools

- Implement CAD metadata retrieval.
- Implement dimensional comparison.
- Implement requirement retrieval.
- Implement test traceability.
- Implement deterministic validation.

**Deliverable:** Engineering analysis tools.

## Phase 4 — Compliance Tools

- Implement PDF ingestion.
- Implement BM25 retrieval.
- Implement embedding retrieval.
- Implement evidence validation.

**Deliverable:** Hybrid compliance RAG tools.

## Phase 5 — Operational Tools

- Implement inventory retrieval.
- Implement purchase-order retrieval.
- Implement manufacturing-order retrieval.
- Implement draft ECR generation.
- Implement audit logging.

**Deliverable:** End-to-end investigation capabilities.

## Phase 6 — LangGraph Integration

- Register approved tools.
- Connect tools to agent nodes.
- Add timeout handling.
- Add recovery behavior.
- Add tool permission enforcement.
- Add integration tests.

**Deliverable:** Complete tool-enabled engineering change agent.

---

# 20. Definition of Done

- [ ] Every registered tool has a documented responsibility.
- [ ] Every tool has a validated input schema.
- [ ] Every tool has a structured output contract.
- [ ] Tool permissions are enforced.
- [ ] All enterprise adapters are clearly identified as simulated.
- [ ] BOM tools support multi-level traversal.
- [ ] Variant and revision information is preserved.
- [ ] CAD comparisons are deterministic.
- [ ] Requirements and test records are traceable.
- [ ] RAG results preserve document provenance.
- [ ] Missing information is reported explicitly.
- [ ] Engineering checks never rely on unsupported LLM calculations.
- [ ] Tool failures return structured errors.
- [ ] Tool execution is audited.
- [ ] Unauthorized state-changing operations are blocked.
- [ ] Unit and integration tests pass.

## 21. Final Design Decision

The Tool Registry will provide a controlled interface between the LangGraph agent and the simulated enterprise engineering environment.

The LLM will not directly query PostgreSQL, modify BOM relationships, or execute arbitrary operations.

Instead, it will request specific operations through validated tools.

The architecture separates responsibilities:

| Layer | Responsibility |
|---|---|
| LangGraph | Decide workflow progression |
| Tool Registry | Control tool access and execution |
| Pydantic | Validate inputs and outputs |
| Enterprise adapters | Retrieve simulated engineering records |
| Python services | Execute deterministic analysis |
| RAG services | Retrieve supporting evidence |
| Audit service | Preserve execution history |
| Human reviewers | Make authorized engineering decisions |

**Final principle:**

> The agent can request information and perform controlled analysis, but every engineering conclusion must be traceable, every calculation must be validated, and every consequential decision must remain under authorized human control.
