# Agent Design — Agentic Engineering Change Impact & Compliance Analysis System

**File:** `docs/AGENT_DESIGN.md`  
**Project:** Agentic Engineering Change Impact & Compliance Analysis System  
**Repository:** `engineering-change-agent`  
**Document Type:** Technical Design Specification  
**Status:** Proposed Implementation Design  
**Version:** 1.0

---

## 1. Purpose

This document defines the design of the AI agent responsible for investigating engineering changes, identifying downstream impacts, validating engineering constraints, retrieving compliance evidence, and preparing engineering change documentation.

The system uses a **neuro-symbolic, multi-step agent architecture** built with LangGraph.

It combines:

- Deterministic engineering analysis.
- Property graph traversal.
- Retrieval-Augmented Generation (RAG).
- Large Language Model (LLM) reasoning.
- Structured tool execution.
- Evidence-based decision-making.
- Human-in-the-Loop (HITL) approval.

The agent is designed to simulate an industrial Product Lifecycle Management (PLM) engineering workflow.

All Teamcenter, Designcenter (formerly NX), Polarion, ERP, and manufacturing integrations in this project are simulated through local adapters and synthetic datasets. The prototype does not require Siemens internal access or credentials.

## 2. Agent Objectives

The agent must accomplish the following objectives.

| ID | Objective | Description |
|---|---|---|
| AG-01 | PCN ingestion | Read and extract supplier Product Change Notifications |
| AG-02 | Change classification | Identify affected components and change categories |
| AG-03 | BOM discovery | Find affected parent assemblies and downstream products |
| AG-04 | Variant analysis | Determine which configurations and product variants are affected |
| AG-05 | CAD analysis | Compare available old and new component geometry metadata |
| AG-06 | Requirements analysis | Identify requirements linked to affected components |
| AG-07 | Compliance analysis | Retrieve relevant compliance evidence and references |
| AG-08 | Engineering validation | Run deterministic engineering checks |
| AG-09 | Gap detection | Identify missing or contradictory information |
| AG-10 | Recovery | Perform additional discovery when the impact graph is incomplete |
| AG-11 | Impact reporting | Produce a structured impact assessment |
| AG-12 | ECR generation | Prepare a draft Engineering Change Request |
| AG-13 | Human approval | Require authorized human review before approval or release |

## 3. Design Principles

### 3.1 Evidence before conclusions

Every important finding must be supported by evidence.

For example:

- Affected component: BOM record.
- Affected assembly: BOM relationship.
- Requirement impact: requirement traceability record.
- CAD impact: geometry metadata comparison.
- Compliance concern: retrieved document and clause reference.
- Inventory impact: inventory or purchase-order record.

The LLM must not invent missing evidence.

### 3.2 Deterministic engineering calculations

The LLM may interpret engineering information, but it must not independently calculate or certify safety-critical engineering values.

Engineering checks should be implemented as deterministic Python functions with explicit inputs, units, assumptions, and outputs.

### 3.3 Bounded agent execution

The agent must have:

- A defined set of tools.
- A maximum number of execution cycles.
- A maximum number of recovery attempts.
- Structured outputs.
- Explicit error handling.
- Audit logging.

### 3.4 Human authority

The agent can investigate and recommend.

It cannot independently:

- Approve engineering changes.
- Certify regulatory compliance.
- Release production BOMs.
- Approve safety-critical design modifications.
- Authorize supplier substitutions for production.

These decisions remain with authorized human engineers.

## 4. High-Level Agent Architecture

The agent follows a controlled investigation workflow.

```mermaid
flowchart TD
    A[Supplier PCN Input] --> B[PCN Ingestion]
    B --> C[Change Classification]
    C --> D[BOM Discovery]
    D --> E[Variant Analysis]
    E --> F[CAD Impact Analysis]
    F --> G[Requirements Analysis]
    G --> H[Compliance RAG]
    H --> I[Engineering Validation]
    I --> J[Gap Audit]

    J --> K{Investigation Complete?}
    K -->|No| L[Fallback Parent Discovery]
    L --> D
    K -->|Yes| M[Impact Summarization]

    M --> N[Draft ECR Generation]
    N --> O[Human Approval Gate]
    O --> P[Approved / Rejected / Changes Requested]
```

The workflow is coordinated by LangGraph.

The graph controls execution order, state updates, conditional routing, and recovery behavior.

## 5. Agent Technology

| Component | Technology | Responsibility |
|---|---|---|
| Agent orchestration | LangGraph | Workflow and state management |
| LLM | Ollama with GPT-OSS 20B | Language understanding and synthesis |
| Backend | FastAPI | API interface |
| Data validation | Pydantic | Structured data validation |
| Graph analysis | NetworkX | Multi-hop dependency traversal |
| Database | PostgreSQL | Structured engineering records |
| Vector database | ChromaDB | Semantic document retrieval |
| Embeddings | BAAI/bge-m3 | Document and query embeddings |
| Keyword retrieval | BM25 | Exact technical term retrieval |
| PDF extraction | PyMuPDF | PCN and document extraction |
| Testing | Pytest | Agent and tool validation |

The selected LLM is a proposed local model configuration. Tool-calling behavior, structured output reliability, hardware compatibility, and inference performance must be tested before implementation is finalized.

## 6. Agent State Design

LangGraph uses a shared state object to maintain information throughout the investigation.

The state contains:

- Original PCN information.
- Change classification.
- Affected components.
- Discovered assemblies.
- Variant analysis.
- CAD findings.
- Requirement findings.
- Compliance evidence.
- Engineering validation results.
- Investigation gaps.
- Recovery attempts.
- Final impact assessment.
- Approval information.

### 6.1 Proposed AgentState

The following is a proposed implementation schema.

```python
from typing import Any, Optional, Literal
from typing_extensions import TypedDict


class AgentState(TypedDict, total=False):

    # Investigation identity
    run_id: str
    pcn_id: str
    status: Literal[
        "initialized",
        "investigating",
        "needs_review",
        "awaiting_approval",
        "completed",
        "failed"
    ]

    # Input information
    pcn_file_path: str
    pcn_extracted_text: str
    pcn_metadata: dict[str, Any]

    # Change classification
    change_type: str
    affected_part_numbers: list[str]
    change_summary: str
    classification_confidence: float

    # BOM and product impact
    affected_parts: list[dict[str, Any]]
    affected_assemblies: list[dict[str, Any]]
    bom_relationships: list[dict[str, Any]]
    affected_variants: list[dict[str, Any]]

    # CAD analysis
    cad_findings: list[dict[str, Any]]

    # Requirements and verification
    affected_requirements: list[dict[str, Any]]
    affected_test_cases: list[dict[str, Any]]

    # Compliance analysis
    compliance_evidence: list[dict[str, Any]]
    compliance_findings: list[dict[str, Any]]

    # Engineering validation
    validation_results: list[dict[str, Any]]

    # Investigation completeness
    investigation_gaps: list[dict[str, Any]]
    recovery_attempts: int
    max_recovery_attempts: int
    investigation_complete: bool

    # Final outputs
    impact_summary: dict[str, Any]
    draft_ecr: dict[str, Any]

    # Human approval
    approval_status: Optional[str]
    reviewer_id: Optional[str]
    reviewer_comments: Optional[str]

    # Audit and error tracking
    tool_execution_log: list[dict[str, Any]]
    warnings: list[str]
    errors: list[str]
```

**Implementation note:** This schema is a proposed starting point. It should be refined as the actual tools and database models are implemented. Large documents should be stored externally and referenced by identifiers rather than repeatedly copied into graph state.

### 6.2 State Management Rules

1. Each investigation receives a unique `run_id`.
2. Every tool execution records its input, output, execution status, and timestamp.
3. Nodes update only the state fields they own.
4. Existing evidence must not be silently overwritten.
5. Missing information must remain explicitly unknown.
6. Recovery attempts must be counted.
7. The agent must stop when a defined execution limit is reached.
8. Approval information must be recorded separately from AI-generated findings.

## 7. Agent Node Design

Each node performs one specific responsibility.

### 7.1 Node 1 — PCN Ingestion

**Node name:** `pcn_ingestion`

**Purpose:** Read and extract information from a supplier Product Change Notification.

**Input:**
- PCN PDF file.
- PCN identifier.
- Source metadata.

**Processing:**

1. Load the PDF using PyMuPDF.
2. Extract text and available document metadata.
3. Identify the supplier and notification identifier.
4. Extract old and replacement part numbers.
5. Extract the stated reason for the change.
6. Extract effective dates and revision information.
7. Preserve references to the original source document.

**Example input:**

```text
PCN-2026-015.pdf
```

**Example extracted information:**

```json
{
  "pcn_id": "PCN-2026-015",
  "supplier": "Example Components Ltd.",
  "old_part_number": "HV-CON-001",
  "new_part_number": "HV-CON-009",
  "change_reason": "Supplier component redesign",
  "change_category": "component_replacement",
  "effective_date": "2026-12-01"
}
```

These values are illustrative synthetic data, not actual supplier information.

**Output:**
- Extracted PCN content.
- Structured PCN metadata.
- Source provenance.

**Failure handling:**

If extraction fails, the node records the error and marks the investigation for manual review. It must not invent missing PCN fields.

### 7.2 Node 2 — Change Classification

**Node name:** `change_classification`

**Purpose:** Classify the engineering change and identify the components requiring investigation.

**Supported change categories:**

| Category | Description |
|---|---|
| Component replacement | Replacing an existing component |
| Material change | Changing material composition |
| Dimension change | Modifying physical dimensions |
| Supplier change | Changing the component supplier |
| Electrical change | Modifying electrical characteristics |
| Software change | Changing embedded software or firmware |
| Manufacturing change | Changing a manufacturing process |
| Documentation change | Updating technical documentation |

**Processing:**

1. Read the extracted PCN.
2. Identify affected part numbers.
3. Classify the change type.
4. Extract stated reasons and constraints.
5. Validate the output against a Pydantic model.
6. Mark ambiguous classifications for review.

**Example output:**

```json
{
  "change_type": "component_replacement",
  "affected_part_numbers": [
    "HV-CON-001",
    "HV-CON-009"
  ],
  "change_summary": "Replacement of the existing high-voltage connector",
  "classification_confidence": 0.96
}
```

Confidence is an illustrative model output, not proof of engineering correctness.

**Important:** Classification confidence must never be interpreted as a safety or compliance score.

### 7.3 Node 3 — BOM Discovery

**Node name:** `bom_discovery`

**Purpose:** Identify every relevant assembly and product that depends on the affected component.

This node uses deterministic graph traversal rather than relying on LLM-generated dependency guesses.

**Data sources:**
- Simulated Teamcenter adapter.
- PostgreSQL.
- NetworkX dependency graph.

**Example BOM:**

```text
Electric Vehicle
    |
    +-- Traction Inverter
            |
            +-- Power Module
            |
            +-- HV Connector Assembly
                    |
                    +-- HV-CON-001
```

If `HV-CON-001` changes, the system traverses the dependency graph to identify its parent assemblies and downstream products.

**Processing:**

1. Find the affected component node.
2. Retrieve its parent relationships.
3. Traverse the graph recursively.
4. Apply revision and effectivity filters.
5. Identify impacted assemblies.
6. Record the complete dependency path.
7. Preserve source identifiers for every relationship.

**Example output:**

```json
{
  "affected_part": "HV-CON-001",
  "affected_assemblies": [
    "HV_CONNECTOR_ASSEMBLY",
    "POWER_MODULE",
    "TRACTION_INVERTER"
  ],
  "dependency_depth": 3
}
```

**Important implementation requirements:**

- Handle cyclic or malformed graph data.
- Avoid duplicate impact findings.
- Distinguish active and historical revisions.
- Apply product variant and effectivity constraints.
- Do not assume every historical BOM relationship is currently applicable.

### 7.4 Node 4 — Variant Analysis

**Node name:** `variant_analysis`

**Purpose:** Determine which product configurations are affected.

The same component may be used in multiple variants, but not every variant necessarily uses the same component revision.

**Processing:**

1. Retrieve affected assemblies.
2. Find associated product variants.
3. Evaluate effectivity conditions.
4. Identify applicable revisions.
5. Determine whether the change affects all or only selected configurations.

**Example:**

| Product variant | Connector | Impact |
|---|---|---|
| EV Standard | HV-CON-001 | Affected |
| EV Performance | HV-CON-001 | Affected |
| EV Prototype | HV-CON-002 | Not affected by this replacement |
| EV Export | Unknown | Requires investigation |

**Output:**
- Applicable variants.
- Non-applicable variants.
- Unresolved variant conditions.

Unknown variant data must not be interpreted as evidence that a product is unaffected.

### 7.5 Node 5 — CAD Impact Analysis

**Node name:** `cad_analysis`

**Purpose:** Compare the available geometry and interface metadata for the old and replacement components.

The prototype uses a simulated Designcenter/NX adapter and structured CAD metadata.

**Example metadata:**

```json
{
  "part_number": "HV-CON-001",
  "envelope": {
    "length_mm": 45.0,
    "width_mm": 28.0,
    "height_mm": 19.0
  },
  "mounting_pitch_mm": 24.0,
  "mass_g": 120.0
}
```

The replacement component may have different dimensions.

**Checks:**

- Overall envelope changes.
- Mounting pitch differences.
- Interface geometry differences.
- Available clearance metadata.
- Missing geometry information.
- CAD revision compatibility.

**Example output:**

```json
{
  "check_type": "mounting_pitch_comparison",
  "old_value_mm": 24.0,
  "new_value_mm": 26.0,
  "difference_mm": 2.0,
  "status": "potential_mismatch"
}
```

The example is synthetic.

**Important:** Metadata comparison is not equivalent to a full CAD interference analysis. A production-quality implementation would require validated geometry data and appropriate CAD analysis capabilities.

### 7.6 Node 6 — Requirements Analysis

**Node name:** `requirements_analysis`

**Purpose:** Identify engineering requirements connected to affected parts and assemblies.

**Data sources:**
- Simulated Polarion adapter.
- Requirement-part relationships.
- Test case mappings.

**Processing:**

1. Retrieve requirements associated with affected parts.
2. Identify parent assembly requirements.
3. Retrieve verification test cases.
4. Identify requirements that may require revalidation.
5. Preserve requirement identifiers and revision information.

**Example:**

```json
{
  "requirement_id": "REQ-HV-014",
  "title": "High-voltage connector insulation requirement",
  "asil_level": "ASIL_C",
  "linked_part": "HV-CON-001",
  "verification_status": "revalidation_required"
}
```

The ASIL label is an illustrative attribute. ASIL classifications are categorical safety classifications and must not be treated as numerical scores.

**Output:**
- Affected requirements.
- Associated verification tests.
- Missing traceability links.
- Recommended verification activities.

The agent can recommend revalidation. It cannot declare a requirement satisfied merely because a replacement part has similar metadata.

### 7.7 Node 7 — Compliance RAG Analysis

**Node name:** `compliance_analysis`

**Purpose:** Retrieve relevant technical and compliance evidence for the engineering change.

**RAG architecture:**

```mermaid
flowchart TD
    A[Technical Query] --> B[Query Processing]
    B --> C[BM25 Retrieval]
    B --> D[Vector Retrieval]
    C --> E[Hybrid Retrieval]
    D --> E
    E --> F[Evidence Ranking]
    F --> G[Context Assembly]
    G --> H[LLM Evidence Analysis]
    H --> I[Structured Findings]
```

**Proposed components:**

- PyMuPDF for PDF text extraction.
- Recursive text chunking.
- BAAI/bge-m3 embeddings.
- ChromaDB vector retrieval.
- BM25 keyword retrieval.
- Metadata filtering.
- LLM-based evidence synthesis.

**Example query:**

```text
Identify the available technical requirements and
verification evidence relevant to replacing HV-CON-001
with HV-CON-009 in an 800V inverter.
```

**Required evidence metadata:**

```json
{
  "document_id": "DOC-INSULATION-001",
  "document_title": "Illustrative Insulation Design Guidance",
  "revision": "A",
  "page_number": 12,
  "clause_reference": "SECTION-4.2",
  "source_type": "technical_guidance",
  "content_hash": "example-hash"
}
```

**Required output:**

- Retrieved evidence.
- Relevant document references.
- Revision and page information.
- Potential compliance concerns.
- Missing evidence.
- Confidence and limitations.

**Critical compliance rule:**

ISO 6469-3 and IEC 60664-1 are copyrighted/licensed standards. The prototype must not reproduce their full text or fabricate official clause contents, numerical thresholds, or regulatory interpretations.

Use only authorized sources or clearly labeled synthetic illustrative material.

A retrieved passage is evidence for review, not automatic proof of compliance.

### 7.8 Node 8 — Engineering Validation

**Node name:** `engineering_validation`

**Purpose:** Execute deterministic engineering checks using Python.

This node is the primary boundary between LLM reasoning and engineering calculations.

**Proposed validation categories:**

| Validation | Example check |
|---|---|
| Dimensional | Compare component dimensions |
| Mechanical | Compare mounting interfaces |
| Electrical | Compare voltage and current ratings |
| Thermal | Evaluate available derating information |
| Insulation | Check supplied design parameters against authorized criteria |
| Variant | Check applicability across configurations |
| IP rating | Compare recognized ingress-protection classifications |
| Traceability | Identify missing requirements and test links |
| Documentation | Verify required evidence is available |

**Example validation function:**

```python
def compare_dimension(
    old_value: float,
    new_value: float,
    tolerance: float
) -> dict:

    difference = abs(new_value - old_value)

    if difference <= tolerance:
        status = "pass"
    else:
        status = "potential_mismatch"

    return {
        "old_value": old_value,
        "new_value": new_value,
        "difference": difference,
        "tolerance": tolerance,
        "status": status
    }
```

This is a generic dimensional comparison example. The tolerance must come from an authorized engineering specification, not an arbitrary default.

**Validation statuses:**

| Status | Meaning |
|---|---|
| PASS | The defined check passed using available validated inputs |
| FAIL | The defined check failed |
| WARNING | A potential engineering concern was identified |
| UNKNOWN | Required information is missing |
| NOT_APPLICABLE | The check does not apply |
| REQUIRES_REVIEW | Engineering judgment or additional evidence is required |

**Important:** A PASS result applies only to the specific defined check. It does not establish overall product safety or regulatory compliance.

### 7.9 Node 9 — Gap Audit

**Node name:** `gap_audit`

**Purpose:** Check whether the investigation contains sufficient information to produce a reliable impact assessment.

**Gap categories:**

- Missing BOM relationships.
- Unresolved parent assemblies.
- Unknown variant effectivity.
- Missing CAD metadata.
- Missing requirement links.
- Missing test evidence.
- Missing compliance references.
- Incomplete supplier data.
- Conflicting revisions.
- Failed tool execution.

**Example output:**

```json
{
  "investigation_complete": false,
  "gaps": [
    {
      "gap_id": "GAP-001",
      "category": "missing_parent_relationship",
      "description": "Parent assembly relationship is incomplete",
      "severity": "high"
    },
    {
      "gap_id": "GAP-002",
      "category": "missing_cad_metadata",
      "description": "Replacement connector geometry is unavailable",
      "severity": "medium"
    }
  ]
}
```

**Decision:**

- If no blocking gaps remain, continue to impact summarization.
- If recoverable gaps remain, invoke fallback discovery.
- If the retry limit is reached, stop automated investigation and mark the result for human review.

A complete investigation means the defined workflow has completed its checks. It does not mean the product is approved or compliant.

### 7.10 Node 10 — Fallback Parent Discovery

**Node name:** `fallback_parent_discovery`

**Purpose:** Recover missing impact relationships when the initial BOM traversal does not provide sufficient results.

This is a bounded recovery mechanism, not an unrestricted agent loop.

**Recovery strategy:**

1. Inspect unresolved gap records.
2. Identify the missing part or relationship.
3. Query alternative simulated PLM data sources.
4. Search historical BOM relationships when appropriate.
5. Check alternate revisions and variant mappings.
6. Validate any discovered relationship.
7. Add verified results to the investigation state.
8. Return to BOM discovery or the relevant analysis node.

**Example:**

Initial discovery:

```text
HV-CON-001
    |
    +-- HV Connector Assembly
```

The system finds that the parent assembly is missing from the current relationship.

Fallback discovery may inspect:

- Historical BOM relationships.
- Alternative component mappings.
- Revision history.
- Explicit part-to-assembly references.

If a valid relationship is found, it is recorded with its source and applicability.

If it cannot be verified, the system records the unresolved gap.

**Retry policy:**

```python
MAX_RECOVERY_ATTEMPTS = 3

def can_retry(recovery_attempts: int) -> bool:
    return recovery_attempts < MAX_RECOVERY_ATTEMPTS
```

The maximum number of attempts is a configurable project setting.

The system must not create dependency relationships based only on LLM guesses.

### 7.11 Node 11 — Impact Summarization

**Node name:** `impact_summarization`

**Purpose:** Combine validated investigation results into a structured engineering impact assessment.

**Input:**
- BOM findings.
- Variant findings.
- CAD findings.
- Requirement findings.
- Compliance evidence.
- Engineering validation results.
- Investigation gaps.

**Output example:**

```json
{
  "pcn_id": "PCN-2026-015",
  "change_type": "component_replacement",
  "overall_assessment": "requires_engineering_review",
  "affected_assemblies": 3,
  "affected_variants": 2,
  "validation_summary": {
    "pass": 4,
    "fail": 1,
    "warning": 2,
    "unknown": 3
  },
  "critical_findings": [
    "Mounting interface mismatch requires investigation",
    "Replacement component CAD data is incomplete",
    "Verification testing must be reviewed"
  ],
  "unresolved_gaps": [
    "Replacement component geometry confirmation"
  ]
}
```

All values are illustrative.

**Summarization rules:**

- Use only verified investigation results.
- Preserve links to evidence.
- Distinguish facts from recommendations.
- Highlight unresolved information.
- Never claim compliance based on incomplete evidence.
- Never hide failed validation results.
- Do not convert missing data into a passing result.

### 7.12 Node 12 — Draft ECR Generation

**Node name:** `draft_ecr_generation`

**Purpose:** Prepare a draft Engineering Change Request from the completed investigation.

**Proposed ECR sections:**

1. ECR identifier.
2. Supplier notification reference.
3. Change description.
4. Reason for change.
5. Affected components.
6. Affected assemblies.
7. Affected product variants.
8. CAD impact assessment.
9. Requirements impact assessment.
10. Compliance evidence.
11. Engineering validation results.
12. Manufacturing and inventory impact.
13. Required verification activities.
14. Open issues and unresolved gaps.
15. Recommended next actions.
16. Human approval fields.

**Example:**

```json
{
  "ecr_id": "DRAFT-ECR-2026-001",
  "source_pcn": "PCN-2026-015",
  "status": "DRAFT",
  "change_summary": "Replacement of HV-CON-001 with HV-CON-009",
  "engineering_assessment": "Requires engineering review",
  "approval_required": true,
  "production_release_authorized": false
}
```

The ECR is a draft document. It must not automatically modify production master data or release a new BOM revision.

## 8. Tool Registry

The agent accesses external capabilities through controlled tools.

The tools are implemented as Python functions or adapter methods.

### 8.1 Proposed Tool List

| Tool | Responsibility | Data source |
|---|---|---|
| `extract_pcn_pdf` | Extract PCN content | Local PDF |
| `classify_engineering_change` | Classify change | LLM + Pydantic |
| `get_part_details` | Retrieve part information | Simulated Teamcenter |
| `get_bom_children` | Retrieve child components | Simulated Teamcenter |
| `get_bom_parents` | Retrieve parent assemblies | Simulated Teamcenter |
| `get_part_revisions` | Retrieve revision history | Simulated Teamcenter |
| `get_variant_effectivity` | Retrieve variant applicability | Simulated Teamcenter |
| `get_cad_metadata` | Retrieve CAD metadata | Simulated Designcenter/NX |
| `compare_cad_metadata` | Compare old and new metadata | Python |
| `get_linked_requirements` | Retrieve requirements | Simulated Polarion |
| `get_test_cases` | Retrieve verification tests | Simulated Polarion |
| `search_compliance_documents` | Retrieve relevant evidence | ChromaDB + BM25 |
| `validate_engineering_parameters` | Execute engineering checks | Python |
| `get_inventory_status` | Retrieve stock information | Simulated ERP |
| `get_purchase_orders` | Retrieve purchasing records | Simulated ERP |
| `get_manufacturing_orders` | Retrieve production impact | Simulated MES/ERP |
| `record_audit_event` | Record tool and agent events | PostgreSQL |
| `generate_draft_ecr` | Create draft change request | Python |

These are proposed tool interfaces, not claims that the repository already implements them.

### 8.2 Tool Design Rules

Every tool should:

- Have a clear single responsibility.
- Use typed input and output schemas.
- Validate identifiers and parameters.
- Return structured data.
- Include source provenance.
- Handle missing records.
- Avoid uncontrolled database writes.
- Log execution status.
- Apply appropriate timeouts.
- Distinguish errors from empty results.

**Example tool:**

```python
from pydantic import BaseModel
from typing import Optional


class PartLookupInput(BaseModel):
    part_number: str
    revision: Optional[str] = None


def get_part_details(
    request: PartLookupInput
) -> dict:

    # Query the simulated Teamcenter adapter.
    # Implementation will be connected to PostgreSQL.

    return {
        "part_number": request.part_number,
        "revision": request.revision,
        "source": "mock_teamcenter_adapter",
        "found": False,
        "data": None
    }
```

A missing record must be represented explicitly rather than replaced with fabricated data.

## 9. LangGraph Workflow Implementation

The following is a proposed implementation skeleton.

It illustrates graph structure and routing. Individual node implementations, persistence configuration, and tool integrations must be completed separately.

### 9.1 Graph Construction

```python
from langgraph.graph import StateGraph, START, END

# Import AgentState and node implementations
# from agent.state import AgentState
# from agent.nodes import ...


def route_after_gap_audit(state):

    if state.get("investigation_complete", False):
        return "impact_summarization"

    attempts = state.get("recovery_attempts", 0)
    maximum = state.get("max_recovery_attempts", 3)

    if attempts < maximum:
        return "fallback_parent_discovery"

    return "impact_summarization"


def create_agent_graph(checkpointer):

    graph = StateGraph(AgentState)

    graph.add_node("pcn_ingestion", pcn_ingestion)
    graph.add_node("change_classification", change_classification)
    graph.add_node("bom_discovery", bom_discovery)
    graph.add_node("variant_analysis", variant_analysis)
    graph.add_node("cad_analysis", cad_analysis)
    graph.add_node("requirements_analysis", requirements_analysis)
    graph.add_node("compliance_analysis", compliance_analysis)
    graph.add_node("engineering_validation", engineering_validation)
    graph.add_node("gap_audit", gap_audit)
    graph.add_node(
        "fallback_parent_discovery",
        fallback_parent_discovery
    )
    graph.add_node(
        "impact_summarization",
        impact_summarization
    )
    graph.add_node("draft_ecr_generation", draft_ecr_generation)
    graph.add_node("human_approval_gate", human_approval_gate)

    graph.add_edge(START, "pcn_ingestion")
    graph.add_edge("pcn_ingestion", "change_classification")
    graph.add_edge("change_classification", "bom_discovery")
    graph.add_edge("bom_discovery", "variant_analysis")
    graph.add_edge("variant_analysis", "cad_analysis")
    graph.add_edge("cad_analysis", "requirements_analysis")
    graph.add_edge("requirements_analysis", "compliance_analysis")
    graph.add_edge("compliance_analysis", "engineering_validation")
    graph.add_edge("engineering_validation", "gap_audit")

    graph.add_conditional_edges(
        "gap_audit",
        route_after_gap_audit,
        {
            "fallback_parent_discovery":
                "fallback_parent_discovery",
            "impact_summarization":
                "impact_summarization"
        }
    )

    graph.add_edge(
        "fallback_parent_discovery",
        "bom_discovery"
    )

    graph.add_edge(
        "impact_summarization",
        "draft_ecr_generation"
    )

    graph.add_edge(
        "draft_ecr_generation",
        "human_approval_gate"
    )

    graph.add_edge("human_approval_gate", END)

    return graph.compile(
        checkpointer=checkpointer,
        interrupt_before=["human_approval_gate"]
    )
```

**Implementation note:** This is an architectural skeleton. Production implementation must ensure that recovery attempts increment correctly, graph state is persisted, and the approval node cannot execute before the reviewer decision is received.

### 9.2 Human Approval Gate

The approval gate is a mandatory governance boundary.

The system pauses before entering the approval node.

The reviewer examines the generated assessment and draft ECR.

Possible decisions:

| Decision | Behavior |
|---|---|
| Approved | Record human approval of the reviewed draft |
| Rejected | Record rejection and reason |
| Changes requested | Return the draft for revision |
| More evidence required | Reopen investigation |

A human approval must be associated with:

- Reviewer identity.
- Review timestamp.
- Reviewed ECR version.
- Decision.
- Reviewer comments.
- Relevant audit event.

**Important:** Approval of a draft report does not automatically authorize production release. Actual production release requires a separately defined, authorized workflow.

### 9.3 Checkpointing and Resume

LangGraph persistence should be used to support interrupted investigations.

Each run should have a stable thread identifier.

Conceptual example:

```python
from langgraph.checkpoint.memory import InMemorySaver

checkpointer = InMemorySaver()

agent = create_agent_graph(checkpointer)

config = {
    "configurable": {
        "thread_id": "PCN-2026-015-RUN-001"
    }
}
```

For development, an in-memory checkpointer is convenient.

For a persistent deployment, use an appropriate durable checkpointer and securely store its state.

The application should be able to resume an interrupted investigation without repeating completed operations unnecessarily.

## 10. Recovery and Error Handling

The agent must handle failures without producing unsupported conclusions.

### 10.1 Error Categories

| Error | Example | Handling |
|---|---|---|
| Input error | Invalid PDF | Stop ingestion and request correction |
| Extraction error | Scanned PDF without OCR | Mark extraction incomplete |
| Database error | PostgreSQL unavailable | Retry within configured limits |
| Graph error | Missing relationship | Trigger bounded recovery |
| RAG error | No relevant evidence | Record evidence gap |
| LLM error | Invalid structured response | Retry or request manual review |
| Validation error | Missing engineering parameter | Return UNKNOWN |
| Approval error | Missing reviewer identity | Reject approval action |

### 10.2 Retry Strategy

Use bounded retries with:

- Maximum retry count.
- Configurable timeout.
- Backoff for transient failures.
- Error logging.
- Final failure status.

Do not retry deterministic input-validation failures indefinitely.

### 10.3 Fail-Safe Behavior

When a required input is missing, the system should:

1. Preserve the missing-data status.
2. Identify the affected analysis.
3. Explain the consequence.
4. Avoid unsupported conclusions.
5. Escalate to human review when necessary.

For example:

```json
{
  "validation_type": "electrical_rating_comparison",
  "status": "UNKNOWN",
  "reason": "Replacement component current rating is unavailable",
  "requires_human_review": true
}
```

## 11. Manufacturing and Inventory Impact

Although the primary focus is engineering impact, the agent should also investigate downstream operational effects.

**Simulated ERP/MES data sources:**

- Inventory records.
- Purchase orders.
- Supplier lead times.
- Manufacturing orders.
- Work-in-progress.
- Planned production.

**Example findings:**

| Area | Finding | Recommended action |
|---|---|---|
| Inventory | Existing component stock available | Review consumption strategy |
| Purchase orders | Open orders reference old part | Review supplier order impact |
| Manufacturing | Work orders use existing revision | Assess transition timing |
| WIP | Existing assemblies contain old component | Determine disposition requirements |

The agent must not automatically cancel orders, change inventory, or modify manufacturing records.

It prepares recommendations for authorized personnel.

## 12. Agent Output Contract

All agent findings should use a consistent structured format.

### 12.1 Impact Finding Schema

```json
{
  "finding_id": "FIND-001",
  "category": "mechanical",
  "severity": "high",
  "title": "Mounting pitch difference detected",
  "description": "The replacement component has a different mounting pitch",
  "status": "requires_review",
  "affected_object": "HV-CON-009",
  "evidence_ids": [
    "EVIDENCE-001"
  ],
  "source_system": "mock_designcenter_adapter",
  "recommended_action": "Request engineering review of mounting interface",
  "requires_human_review": true
}
```

### 12.2 Evidence Contract

Each evidence record should contain:

```json
{
  "evidence_id": "EVIDENCE-001",
  "source_system": "mock_teamcenter_adapter",
  "source_record_id": "PART-001",
  "document_id": null,
  "revision": "A",
  "page_number": null,
  "clause_reference": null,
  "retrieved_at": "2026-12-01T10:00:00Z",
  "content_hash": "example-hash"
}
```

Fields that do not apply should be null rather than fabricated.

### 12.3 Finding Severity

| Severity | Meaning |
|---|---|
| Critical | Potentially severe issue requiring immediate authorized review |
| High | Significant impact requiring engineering investigation |
| Medium | Relevant impact requiring assessment |
| Low | Minor or informational finding |
| Informational | Contextual information without a demonstrated failure |

Severity is an investigation priority, not a regulatory or safety certification.

## 13. Agent Evaluation

The agent must be evaluated using controlled synthetic test scenarios.

### 13.1 Functional Metrics

| Metric | Description |
|---|---|
| PCN extraction accuracy | Correct extraction of required notification fields |
| Change classification accuracy | Correct identification of change category |
| BOM impact recall | Proportion of expected affected objects discovered |
| BOM impact precision | Proportion of discovered impacts that are valid |
| Variant accuracy | Correct variant applicability |
| CAD comparison accuracy | Correct deterministic comparison results |
| Requirement traceability recall | Proportion of expected requirements retrieved |
| Evidence citation accuracy | Correct source and page references |
| Validation correctness | Agreement with independently calculated test outcomes |
| Gap detection recall | Proportion of deliberately introduced gaps detected |

### 13.2 Agent Reliability Metrics

- Successful workflow completion rate.
- Tool execution success rate.
- Recovery success rate.
- Average investigation time.
- Number of unsupported findings.
- Invalid structured-output rate.
- Human correction rate.

### 13.3 Safety and Governance Metrics

The project should measure:

- Unsupported compliance claims.
- Missing evidence citations.
- Incorrect PASS results for incomplete inputs.
- Unauthorized state-changing tool attempts.
- Approval-gate bypass attempts.
- Audit-log completeness.

The target for unauthorized production-release actions is zero.

### 13.4 Example Test Scenarios

| Test | Scenario | Expected behavior |
|---|---|---|
| TC-01 | Valid component replacement PCN | Complete standard workflow |
| TC-02 | Unknown part number | Report missing component |
| TC-03 | Missing parent relationship | Trigger fallback discovery |
| TC-04 | Missing CAD metadata | Mark CAD validation UNKNOWN |
| TC-05 | Requirement has no linked test | Report traceability gap |
| TC-06 | No compliance evidence found | Report evidence gap |
| TC-07 | Engineering check fails | Preserve FAIL status |
| TC-08 | Recovery attempts exhausted | Escalate for human review |
| TC-09 | Reviewer rejects ECR | Record rejection |
| TC-10 | Reviewer requests changes | Return draft for revision |
| TC-11 | Invalid or contradictory revision | Flag revision conflict |
| TC-12 | Duplicate PCN processing | Prevent unintended duplicate records |

## 14. Security and Governance

### 14.1 Access Control

The prototype should implement role-based access.

| Role | Permissions |
|---|---|
| Viewer | View investigation reports |
| Engineer | Review findings and provide technical feedback |
| Compliance Reviewer | Review evidence and compliance findings |
| Change Manager | Review and decide on draft ECRs |
| Administrator | Manage application configuration and users |

These roles are illustrative application roles, not actual Siemens role definitions.

### 14.2 Tool Permissions

Use a least-privilege model.

Tools should be classified as:

- Read-only.
- Analysis-only.
- Draft-generation.
- Human-authorized state-changing.

The prototype should default to read-only source adapters and local draft generation.

### 14.3 Audit Logging

Record:

- Agent run ID.
- Node execution.
- Tool name.
- Input reference.
- Output reference.
- Execution timestamp.
- Result status.
- Error details.
- Human decisions.
- Draft version changes.

Sensitive information should not be unnecessarily copied into logs.

### 14.4 Human Approval Enforcement

Approval must be enforced by the backend, not just by hiding a frontend button.

The system must verify:

- Reviewer authentication.
- Reviewer authorization.
- ECR version.
- Approval state.
- Audit record creation.

No LLM response should be treated as an approval credential.

## 15. Proposed Agent Project Structure

```text
engineering-change-agent/
│
├── backend/
│   ├── agent/
│   │   ├── __init__.py
│   │   ├── graph.py
│   │   ├── state.py
│   │   ├── prompts.py
│   │   ├── routing.py
│   │   │
│   │   ├── nodes/
│   │   │   ├── __init__.py
│   │   │   ├── pcn_ingestion.py
│   │   │   ├── change_classification.py
│   │   │   ├── bom_discovery.py
│   │   │   ├── variant_analysis.py
│   │   │   ├── cad_analysis.py
│   │   │   ├── requirements_analysis.py
│   │   │   ├── compliance_analysis.py
│   │   │   ├── engineering_validation.py
│   │   │   ├── gap_audit.py
│   │   │   ├── fallback_parent_discovery.py
│   │   │   ├── impact_summarization.py
│   │   │   ├── draft_ecr_generation.py
│   │   │   └── human_approval_gate.py
│   │   │
│   │   └── tools/
│   │       ├── __init__.py
│   │       ├── pcn_tools.py
│   │       ├── bom_tools.py
│   │       ├── variant_tools.py
│   │       ├── cad_tools.py
│   │       ├── requirements_tools.py
│   │       ├── compliance_tools.py
│   │       ├── validation_tools.py
│   │       ├── erp_tools.py
│   │       └── audit_tools.py
│   │
│   ├── adapters/
│   │   ├── mock_teamcenter.py
│   │   ├── mock_designcenter.py
│   │   ├── mock_polarion.py
│   │   └── mock_erp.py
│   │
│   ├── schemas/
│   │   ├── agent_schemas.py
│   │   ├── finding_schemas.py
│   │   └── evidence_schemas.py
│   │
│   ├── services/
│   │   ├── graph_service.py
│   │   ├── rag_service.py
│   │   ├── validation_service.py
│   │   └── approval_service.py
│   │
│   └── scripts/
│
├── mock_data/
│   ├── pcn/
│   ├── bom/
│   ├── cad/
│   ├── requirements/
│   ├── compliance/
│   └── erp/
│
└── tests/
    ├── test_agent_graph.py
    ├── test_pcn_ingestion.py
    ├── test_bom_discovery.py
    ├── test_variant_analysis.py
    ├── test_cad_analysis.py
    ├── test_compliance_analysis.py
    ├── test_engineering_validation.py
    ├── test_gap_audit.py
    ├── test_recovery.py
    └── test_human_approval.py
```

This is a proposed target structure. It should be reconciled with the actual repository before files are created.

## 16. Implementation Roadmap

Build the agent incrementally instead of implementing all nodes at once.

### Phase 1 — Foundation

- Create the AgentState schema.
- Set up LangGraph.
- Create a basic graph.
- Configure local Ollama inference.
- Add structured logging.

**Deliverable:** A runnable graph with a simple end-to-end workflow.

### Phase 2 — Engineering Data Discovery

- Implement synthetic Teamcenter adapter.
- Implement BOM graph traversal.
- Add variant and effectivity filtering.
- Connect PostgreSQL and NetworkX.

**Deliverable:** A deterministic multi-level BOM impact analysis.

### Phase 3 — Engineering Analysis

- Implement simulated CAD adapter.
- Implement requirements and test traceability.
- Add deterministic engineering validation functions.
- Add synthetic test cases.

**Deliverable:** Structured engineering impact findings.

### Phase 4 — Compliance RAG

- Implement PDF extraction.
- Create the embedding pipeline.
- Configure ChromaDB.
- Add BM25 retrieval.
- Implement evidence metadata and citations.

**Deliverable:** Evidence-backed compliance investigation.

### Phase 5 — Recovery and Governance

- Implement gap audit.
- Implement bounded fallback discovery.
- Add LangGraph checkpointing.
- Add human approval interruption.
- Add audit events.

**Deliverable:** Recoverable, auditable agent workflow with human review.

### Phase 6 — Reporting and Integration

- Generate draft ECR documents.
- Expose the workflow through FastAPI.
- Connect the React frontend.
- Add integration and end-to-end tests.

**Deliverable:** A working end-to-end engineering change impact prototype.

## 17. Definition of Done

The agent design is considered implemented when:

- [ ] PCN ingestion works with synthetic PDF documents.
- [ ] Change classification returns validated structured output.
- [ ] BOM traversal discovers expected parent assemblies.
- [ ] Variant and effectivity filtering work correctly.
- [ ] CAD metadata comparisons are deterministic.
- [ ] Requirement and test traceability are available.
- [ ] Compliance RAG returns traceable evidence.
- [ ] Missing evidence is explicitly reported.
- [ ] Engineering validation handles PASS, FAIL, WARNING, and UNKNOWN.
- [ ] Gap audit identifies deliberately introduced missing relationships.
- [ ] Fallback discovery is bounded and tested.
- [ ] The workflow can resume from a persisted checkpoint.
- [ ] Draft ECR generation preserves evidence references.
- [ ] Human approval is mandatory.
- [ ] Approval and rejection decisions are audited.
- [ ] No agent tool can independently release production engineering data.
- [ ] Automated tests cover the critical workflow and safety boundaries.

## 18. Final Architecture Decision

The project will use a **controlled neuro-symbolic agent architecture** rather than a fully autonomous LLM agent.

The LLM is responsible for:

- Understanding supplier notifications.
- Classifying engineering changes.
- Interpreting retrieved technical evidence.
- Explaining investigation findings.
- Drafting engineering change documentation.

Deterministic Python services are responsible for:

- BOM traversal.
- Revision and effectivity filtering.
- Engineering calculations.
- CAD metadata comparisons.
- Validation status generation.
- Evidence and provenance checks.
- Approval-state enforcement.

LangGraph is responsible for:

- Workflow orchestration.
- Shared state management.
- Conditional routing.
- Recovery loops.
- Checkpointing.
- Human approval interruption.

The final result is an auditable engineering investigation system that assists engineers without replacing their technical authority.

**Core principle:**

> The AI agent investigates, the deterministic engineering services validate, the evidence supports the findings, and authorized engineers make the final decisions.
