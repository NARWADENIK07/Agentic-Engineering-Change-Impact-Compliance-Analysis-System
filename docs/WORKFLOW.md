# Workflow — Agentic Engineering Change Impact & Compliance Analysis System

**File:** `docs/WORKFLOW.md`  
**Project:** Agentic Engineering Change Impact & Compliance Analysis System  
**Document Type:** Business and Technical Workflow Specification  
**Status:** Proposed Implementation Design  
**Version:** 1.0

---

## 1. Purpose

This document defines the complete end-to-end workflow of the Agentic Engineering Change Impact & Compliance Analysis System.

The system automates the investigation of engineering changes across interconnected product lifecycle, design, requirements, compliance, inventory, and manufacturing information.

The workflow starts when a supplier submits a Product Change Notification (PCN) and ends when authorized personnel review the resulting engineering impact assessment and draft Engineering Change Request (ECR).

The system uses:

- LangGraph for agent orchestration.
- FastAPI for backend APIs.
- PostgreSQL for structured engineering data.
- NetworkX for BOM dependency analysis.
- ChromaDB and BM25 for document retrieval.
- BAAI/bge-m3 for semantic embeddings.
- Ollama for local LLM inference.
- React for the user interface.

All enterprise integrations are simulated using synthetic data. This project does not require access to actual Siemens Teamcenter, Designcenter, Polarion, ERP, or MES environments.

## 2. Workflow Objectives

| ID | Objective | Description |
|---|---|---|
| WF-01 | PCN submission | Accept a supplier change notification |
| WF-02 | Document processing | Extract structured PCN information |
| WF-03 | Change classification | Identify the engineering change category |
| WF-04 | Impact discovery | Find affected parts and assemblies |
| WF-05 | Variant analysis | Identify affected product configurations |
| WF-06 | CAD investigation | Evaluate available geometry metadata |
| WF-07 | Requirements investigation | Identify affected requirements and tests |
| WF-08 | Compliance investigation | Retrieve supporting technical evidence |
| WF-09 | Engineering validation | Execute deterministic engineering checks |
| WF-10 | Gap detection | Identify missing information |
| WF-11 | Recovery | Perform bounded additional discovery |
| WF-12 | Impact assessment | Generate structured findings |
| WF-13 | ECR preparation | Generate a draft change request |
| WF-14 | Human review | Support authorized engineering decisions |
| WF-15 | Auditability | Preserve investigation and decision history |

## 3. Business Scenario

The system uses the following synthetic engineering scenario.

A supplier submits a notification proposing replacement of an existing high-voltage connector in an 800V electric vehicle traction inverter.

<box>
  <row align="center" gap={3}>
    <AsyncImage query="industrial high voltage automotive electrical connector close up technical product photograph" aspectRatio="1:1" maxWidth="108px"/>
    <box flex="1" gap={1}>
      **Existing component**

      `HV-CON-001`

      <text color="secondary" size="xs">Current connector in the synthetic BOM</text>
    </box>
  </row>
  <divider color="subtle"/>
  <row align="center" gap={3}>
    <AsyncImage query="automotive orange high voltage electrical connector component industrial product photography" aspectRatio="1:1" maxWidth="108px"/>
    <box flex="1" gap={1}>
      **Replacement component**

      `HV-CON-009`

      <text color="secondary" size="xs">Proposed replacement in the synthetic PCN</text>
    </box>
  </row>
</box>

**Example notification:** `PCN-2026-015`

The agent must investigate:

- Which assemblies use the existing connector?
- Which product variants are affected?
- Are the mounting interfaces compatible?
- Which requirements are linked to the component?
- Which verification tests may need to be repeated?
- Is sufficient compliance evidence available?
- Are existing inventory and manufacturing orders affected?
- What engineering actions should be reviewed?

All part numbers and scenario details are illustrative. They are not real supplier specifications.

## 4. End-to-End Workflow Overview

```mermaid
flowchart TD
    A[Supplier submits PCN] --> B[PCN ingestion]
    B --> C[Extract and validate information]
    C --> D[Classify engineering change]
    D --> E[BOM impact discovery]
    E --> F[Variant and effectivity analysis]
    F --> G[CAD impact analysis]
    G --> H[Requirements and test analysis]
    H --> I[Compliance RAG investigation]
    I --> J[Deterministic engineering validation]
    J --> K[Gap audit]

    K --> L{Investigation complete?}

    L -->|No| M[Fallback parent discovery]
    M --> E

    L -->|Yes| N[Impact assessment]
    N --> O[Manufacturing and inventory assessment]
    O --> P[Draft ECR generation]
    P --> Q[Human engineering review]

    Q --> R{Reviewer decision}

    R -->|Approved| S[Record reviewed decision]
    R -->|Rejected| T[Record rejection]
    R -->|Changes requested| U[Revise draft]
    R -->|More evidence required| V[Reopen investigation]

    U --> Q
    V --> E
```

## 5. Workflow Participants

| Participant | Responsibility |
|---|---|
| Supplier | Submits PCN information |
| Change Manager | Initiates and tracks the investigation |
| AI Agent | Coordinates the investigation |
| PLM Data Adapter | Provides simulated BOM and revision data |
| CAD Data Adapter | Provides simulated geometry metadata |
| Requirements Adapter | Provides requirements and verification records |
| Compliance RAG | Retrieves supporting technical evidence |
| ERP/MES Adapter | Provides inventory and manufacturing data |
| Design Engineer | Reviews technical impact |
| Compliance Reviewer | Reviews supporting compliance evidence |
| Authorized Approver | Makes the authorized change decision |

The roles are proposed application roles, not actual Siemens organizational role definitions.

---

## 6. Workflow Stage 1 — Supplier PCN Submission

**Stage ID:** WF-01

**Responsible:** Supplier / Change Manager

**Purpose:** Receive the supplier's proposed component change.

### Input

- Supplier PCN PDF.
- Supplier name.
- Notification ID.
- Affected part number.
- Replacement part number, if known.
- Effective date, if provided.

### Example input

```json
{
  "pcn_id": "PCN-2026-015",
  "supplier": "Example Components Ltd.",
  "old_part_number": "HV-CON-001",
  "new_part_number": "HV-CON-009",
  "document": "PCN-2026-015.pdf"
}
```

### Processing

1. User uploads the PCN.
2. Backend validates the file.
3. System assigns an investigation identifier.
4. File is stored in the document repository.
5. Document hash is calculated.
6. Initial audit event is recorded.

### Output

```json
{
  "run_id": "RUN-2026-001",
  "pcn_id": "PCN-2026-015",
  "status": "received"
}
```

### Failure conditions

- Invalid document.
- Duplicate notification.
- Missing required information.
- Unauthorized file submission.

A duplicate notification should be flagged and linked to the existing record rather than automatically creating duplicate investigations.

---

## 7. Workflow Stage 2 — PCN Ingestion and Extraction

**Stage ID:** WF-02

**LangGraph node:** `pcn_ingestion`

**Responsible:** Document Processing Service

**Purpose:** Extract structured information from the PCN.

### Processing

1. Load the PDF using PyMuPDF.
2. Extract text and document metadata.
3. Detect whether OCR is required.
4. Identify supplier information.
5. Extract old and replacement component identifiers.
6. Extract the stated change reason.
7. Extract dates and revision information.
8. Preserve page-level source references.

### Example extraction

```json
{
  "pcn_id": "PCN-2026-015",
  "supplier": "Example Components Ltd.",
  "old_part_number": "HV-CON-001",
  "new_part_number": "HV-CON-009",
  "change_reason": "Supplier component redesign",
  "change_category": "component_replacement",
  "effective_date": "2026-12-01",
  "extraction_status": "success"
}
```

### Output

Validated PCN metadata and extracted text.

### Business rule

If the old or replacement component identifier is missing or ambiguous, the workflow must request clarification or mark the field unresolved.

The LLM must not guess a part number.

---

## 8. Workflow Stage 3 — Change Classification

**Stage ID:** WF-03

**LangGraph node:** `change_classification`

**Purpose:** Identify the type and scope of the engineering change.

### Supported categories

| Category | Example |
|---|---|
| Component replacement | Replacing a connector |
| Material change | Changing component material |
| Dimension change | Changing mounting dimensions |
| Electrical change | Changing rated current |
| Supplier change | Moving to another supplier |
| Manufacturing change | Changing production process |
| Software change | Modifying embedded software |
| Documentation change | Updating technical documentation |

### Processing

1. Read the extracted PCN.
2. Identify affected component identifiers.
3. Classify the change.
4. Identify the stated reason.
5. Validate the structured result.
6. Flag uncertain classifications.

### Output

```json
{
  "change_type": "component_replacement",
  "affected_parts": [
    "HV-CON-001",
    "HV-CON-009"
  ],
  "change_summary": "Replacement of existing connector",
  "classification_confidence": 0.96
}
```

Confidence is an illustrative model output and does not establish engineering correctness.

---

## 9. Workflow Stage 4 — BOM Impact Discovery

**Stage ID:** WF-04

**LangGraph node:** `bom_discovery`

**Purpose:** Discover assemblies and products that depend on the affected component.

### Simulated data source

Teamcenter adapter.

### Technology

- PostgreSQL.
- NetworkX.
- Graph traversal.
- Revision filtering.
- Effectivity filtering.

### Example product hierarchy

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

### Processing

1. Retrieve the affected component.
2. Find parent assemblies.
3. Traverse upstream relationships.
4. Retrieve relevant revisions.
5. Evaluate active BOM relationships.
6. Record dependency paths.
7. Identify unresolved relationships.

### Example output

```json
{
  "affected_part": "HV-CON-001",
  "affected_assemblies": [
    "HV-CONNECTOR-ASSEMBLY",
    "POWER-MODULE-001",
    "TRACTION-INVERTER-001"
  ],
  "dependency_depth": 3
}
```

### Business rule

Only applicable BOM relationships should be considered in the current impact assessment.

Historical and obsolete relationships must be retained as historical evidence, not silently treated as active.

---

## 10. Workflow Stage 5 — Product Variant and Effectivity Analysis

**Stage ID:** WF-05

**LangGraph node:** `variant_analysis`

**Purpose:** Determine which product configurations are affected.

### Processing

1. Retrieve impacted assemblies.
2. Find their product variants.
3. Check component applicability.
4. Evaluate revision and effectivity conditions.
5. Identify affected and unaffected configurations.
6. Report unresolved variant data.

### Example

| Variant | Component | Assessment |
|---|---|---|
| EV Standard | HV-CON-001 | Affected |
| EV Performance | HV-CON-001 | Affected |
| EV Prototype | HV-CON-002 | Not affected by this replacement |
| EV Export | Unknown | Requires investigation |

### Output

```json
{
  "affected_variants": [
    "EV-STANDARD",
    "EV-PERFORMANCE"
  ],
  "unresolved_variants": [
    "EV-EXPORT"
  ]
}
```

### Business rule

Unknown variant data must never be interpreted as evidence that the variant is unaffected.

---

## 11. Workflow Stage 6 — CAD Impact Analysis

**Stage ID:** WF-06

**LangGraph node:** `cad_analysis`

**Purpose:** Evaluate the available geometry and interface differences between old and replacement components.

### Simulated data source

Designcenter/NX adapter.

### Data evaluated

- Length.
- Width.
- Height.
- Mounting pitch.
- Connector interface metadata.
- Mass.
- Available clearance metadata.

### Processing

1. Retrieve old component metadata.
2. Retrieve replacement component metadata.
3. Normalize units.
4. Compare dimensional parameters.
5. Identify differences.
6. Check whether applicable engineering tolerances are available.
7. Report potential mismatches.

### Example

| Parameter | Old part | New part | Result |
|---|---:|---:|---|
| Length | 45 mm | 47 mm | Review |
| Width | 28 mm | 28 mm | No difference detected |
| Height | 19 mm | 20 mm | Review |
| Mounting pitch | 24 mm | 26 mm | Potential mismatch |

Values are synthetic.

### Output

```json
{
  "cad_assessment": "requires_review",
  "findings": [
    {
      "parameter": "mounting_pitch_mm",
      "difference": 2.0,
      "status": "potential_mismatch"
    }
  ]
}
```

### Business rule

A metadata comparison does not establish that two 3D models are geometrically compatible. Full interference analysis requires validated geometry and suitable CAD capabilities.

---

## 12. Workflow Stage 7 — Requirements and Verification Analysis

**Stage ID:** WF-07

**LangGraph node:** `requirements_analysis`

**Purpose:** Identify engineering requirements and verification tests potentially affected by the change.

### Simulated data source

Polarion adapter.

### Processing

1. Retrieve requirements linked to affected parts.
2. Retrieve requirements linked to parent assemblies.
3. Identify safety-related requirements.
4. Retrieve associated verification tests.
5. Check existing execution records.
6. Identify missing traceability links.
7. Recommend revalidation activities.

### Example

```json
{
  "affected_requirement": {
    "requirement_id": "REQ-HV-014",
    "title": "High-voltage connector insulation requirement",
    "asil_level": "ASIL_C"
  },
  "verification": {
    "test_case_id": "TEST-HV-014",
    "status": "not_executed"
  },
  "recommended_action": "Review verification requirements"
}
```

### Output

- Affected requirements.
- Associated test cases.
- Historical test results.
- Missing traceability.
- Recommended verification actions.

### Business rule

A historical test result must not automatically be treated as valid for a replacement component.

ASIL is categorical information, not a numerical risk score.

---

## 13. Workflow Stage 8 — Compliance Evidence Investigation

**Stage ID:** WF-08

**LangGraph node:** `compliance_analysis`

**Purpose:** Retrieve relevant technical and compliance evidence.

### Data sources

- Local document repository.
- Authorized engineering references.
- Synthetic guidance documents.
- Supplier documentation.
- Verification reports.

### RAG pipeline

```mermaid
flowchart TD
    A[Engineering Investigation] --> B[Query Generation]
    B --> C[BM25 Retrieval]
    B --> D[Vector Retrieval]
    C --> E[Hybrid Retrieval]
    D --> E
    E --> F[Evidence Ranking]
    F --> G[Metadata Filtering]
    G --> H[Context Assembly]
    H --> I[LLM Evidence Analysis]
    I --> J[Citation Validation]
    J --> K[Compliance Findings]
```

### Example queries

```text
1. HV-CON-001 electrical specifications

2. HV-CON-009 electrical specifications

3. Connector insulation requirements

4. Mounting interface design requirements

5. Replacement connector verification evidence
```

### Processing

1. Generate focused retrieval queries.
2. Search ChromaDB.
3. Search BM25 index.
4. Combine retrieval results.
5. Rank relevant evidence.
6. Apply document revision filters.
7. Assemble context.
8. Generate structured findings.
9. Validate citations.

### Output

```json
{
  "compliance_assessment": "requires_review",
  "evidence": [
    {
      "evidence_id": "EVIDENCE-001",
      "document_id": "DOC-INSULATION-001",
      "revision": "A",
      "page_number": 12
    }
  ],
  "missing_information": [
    "Approved verification evidence for replacement connector"
  ]
}
```

### Business rule

Retrieved evidence does not automatically establish regulatory compliance.

ISO 6469-3 and IEC 60664-1 are copyrighted/licensed standards. The project must use authorized material or synthetic educational references and must not reproduce their full text or invent official thresholds.

---

## 14. Workflow Stage 9 — Engineering Validation

**Stage ID:** WF-09

**LangGraph node:** `engineering_validation`

**Purpose:** Run deterministic engineering checks.

### Validation categories

| Category | Validation |
|---|---|
| Dimensional | Compare component dimensions |
| Mechanical | Compare mounting interfaces |
| Electrical | Compare supplied electrical ratings |
| Thermal | Evaluate supplied derating parameters |
| Insulation | Evaluate parameters using authorized criteria |
| Variant | Validate applicability |
| IP rating | Compare recognized protection classifications |
| Traceability | Check requirement and test links |
| Documentation | Check required evidence availability |

### Processing

1. Collect validated engineering inputs.
2. Check units.
3. Identify applicable specifications.
4. Execute deterministic Python functions.
5. Record calculation inputs.
6. Record results and assumptions.
7. Identify missing parameters.

### Validation statuses

| Status | Meaning |
|---|---|
| PASS | The defined check passed |
| FAIL | The defined check failed |
| WARNING | A potential issue exists |
| UNKNOWN | Required data is missing |
| NOT_APPLICABLE | The check does not apply |
| REQUIRES_REVIEW | Engineering judgment is needed |

### Example output

```json
{
  "validation_results": [
    {
      "check": "mounting_pitch_comparison",
      "status": "warning"
    },
    {
      "check": "electrical_rating_comparison",
      "status": "unknown"
    },
    {
      "check": "requirement_traceability",
      "status": "pass"
    }
  ]
}
```

### Business rule

A PASS applies only to the specific check performed. It is not an overall safety or compliance certification.

---

## 15. Workflow Stage 10 — Manufacturing and Inventory Assessment

**Stage ID:** WF-10

**Purpose:** Determine operational consequences of the proposed component replacement.

### Simulated data sources

- ERP adapter.
- Manufacturing adapter.
- Inventory records.
- Purchase orders.
- Manufacturing orders.
- Work-in-progress records.

### Processing

1. Retrieve available stock.
2. Identify reserved inventory.
3. Retrieve open purchase orders.
4. Identify manufacturing orders using the old component.
5. Review WIP records.
6. Identify potential transition issues.
7. Prepare recommendations.

### Example findings

| Area | Finding | Suggested action |
|---|---|---|
| Inventory | Existing stock is available | Review consumption strategy |
| Purchasing | Open order references old component | Review supplier order |
| Manufacturing | Work order uses old component | Review transition plan |
| WIP | Existing assemblies contain old component | Assess disposition |

### Output

```json
{
  "manufacturing_assessment": "requires_review",
  "findings": [
    {
      "category": "purchase_order",
      "reference": "PO-2026-001",
      "status": "open",
      "recommended_action": "Review order impact"
    }
  ]
}
```

### Business rule

The agent may recommend changes but must not automatically modify inventory, cancel orders, or alter production records.

---

## 16. Workflow Stage 11 — Gap Audit and Recovery

**Stage ID:** WF-11

**LangGraph nodes:**

- `gap_audit`
- `fallback_parent_discovery`

**Purpose:** Identify missing information and recover additional evidence where possible.

### Gap categories

- Missing BOM parent.
- Missing revision.
- Unknown variant effectivity.
- Missing CAD metadata.
- Missing requirement.
- Missing verification test.
- Missing compliance evidence.
- Incomplete supplier notification.
- Conflicting records.
- Failed data source.

### Example gap report

```json
{
  "investigation_complete": false,
  "gaps": [
    {
      "gap_id": "GAP-001",
      "category": "missing_cad_metadata",
      "description": "Replacement component geometry is unavailable",
      "severity": "high"
    },
    {
      "gap_id": "GAP-002",
      "category": "missing_test_evidence",
      "description": "Replacement connector test result is unavailable",
      "severity": "high"
    }
  ]
}
```

### Recovery workflow

```mermaid
flowchart TD
    A[Gap Audit] --> B{Recoverable Gap?}
    B -->|Yes| C[Identify Missing Relationship]
    C --> D[Alternative Data Discovery]
    D --> E{Evidence Found?}
    E -->|Yes| F[Validate Evidence]
    F --> G[Update Agent State]
    G --> H[Repeat Relevant Analysis]
    E -->|No| I[Record Unresolved Gap]
    B -->|No| J[Continue to Assessment]
    I --> K{Retry Limit Reached?}
    K -->|No| D
    K -->|Yes| L[Require Human Review]
```

### Recovery limits

- Maximum recovery attempts: 3, configurable.
- No unrestricted loops.
- No guessed BOM relationships.
- No fabricated evidence.
- Every recovery attempt must be audited.

### Completion criteria

The system may continue to summarization when:

- All defined checks have executed or been explicitly marked unavailable.
- Recoverable gaps have been investigated.
- Remaining gaps are recorded.
- Source provenance is preserved.

Investigation completion does not mean engineering approval.

---

## 17. Workflow Stage 12 — Impact Assessment

**Stage ID:** WF-12

**LangGraph node:** `impact_summarization`

**Purpose:** Combine all investigation results into one structured impact assessment.

### Input

- PCN metadata.
- BOM impact results.
- Variant analysis.
- CAD findings.
- Requirements and test findings.
- Compliance evidence.
- Engineering validation.
- Manufacturing impact.
- Investigation gaps.

### Impact categories

| Category | Description |
|---|---|
| Mechanical | Geometry and mounting changes |
| Electrical | Electrical parameter changes |
| Thermal | Thermal behavior and derating |
| Compliance | Compliance evidence and requirements |
| Verification | Test and validation impact |
| Manufacturing | Production and assembly impact |
| Procurement | Inventory and purchasing impact |
| Documentation | Engineering document changes |

### Example assessment

```json
{
  "pcn_id": "PCN-2026-015",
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
    "Mounting interface requires engineering review",
    "Replacement component verification evidence is incomplete"
  ],
  "unresolved_gaps": [
    "Replacement component CAD metadata"
  ]
}
```

All values are illustrative.

### Assessment rules

- Preserve all failed validation results.
- Distinguish findings from recommendations.
- Include supporting evidence references.
- Highlight unresolved gaps.
- Avoid unsupported safety claims.
- Avoid interpreting missing data as a PASS result.

---

## 18. Workflow Stage 13 — Draft ECR Generation

**Stage ID:** WF-13

**LangGraph node:** `draft_ecr_generation`

**Purpose:** Prepare a draft Engineering Change Request using the impact assessment.

### Proposed ECR structure

| Section | Content |
|---|---|
| ECR identifier | Draft ECR number |
| Source notification | Supplier PCN |
| Change description | Proposed component change |
| Reason for change | Supplier's stated reason |
| Affected components | Old and replacement parts |
| Affected assemblies | Downstream assemblies |
| Product variants | Affected configurations |
| CAD impact | Geometry findings |
| Requirements impact | Affected requirements |
| Compliance impact | Evidence and open concerns |
| Validation results | PASS, FAIL, WARNING, UNKNOWN |
| Manufacturing impact | Inventory and production findings |
| Verification plan | Recommended test activities |
| Open issues | Unresolved gaps |
| Recommendation | Proposed engineering actions |
| Approval | Human review fields |

### Example ECR

```json
{
  "ecr_id": "DRAFT-ECR-2026-001",
  "source_pcn": "PCN-2026-015",
  "status": "DRAFT",
  "change_description": "Replacement of HV-CON-001 with HV-CON-009",
  "engineering_assessment": "Requires engineering review",
  "approval_required": true,
  "production_release_authorized": false
}
```

### Business rules

- ECR is generated as a draft.
- Evidence references must be preserved.
- Open issues must be visible.
- The draft must identify its source investigation.
- Production data must not be modified automatically.

---

## 19. Workflow Stage 14 — Human Engineering Review

**Stage ID:** WF-14

**LangGraph node:** `human_approval_gate`

**Purpose:** Ensure authorized engineers review the investigation before a formal decision.

The agent pauses before entering the human approval node using LangGraph interruption.

### Reviewer responsibilities

- Review the supplier notification.
- Check the affected product structure.
- Review CAD findings.
- Review requirements and test impacts.
- Review compliance evidence.
- Examine unresolved gaps.
- Review the draft ECR.
- Record the decision.

### Review outcomes

| Decision | System behavior |
|---|---|
| Approved | Record the authorized decision |
| Rejected | Record rejection and reason |
| Changes requested | Return draft for revision |
| More evidence required | Reopen investigation |

### Approval information

```json
{
  "ecr_id": "DRAFT-ECR-2026-001",
  "reviewer_id": "ENGINEER-001",
  "decision": "changes_requested",
  "comments": "Additional verification evidence is required",
  "review_timestamp": "2026-12-02T10:00:00Z"
}
```

This is illustrative approval data.

### Approval enforcement

The backend must verify:

- Reviewer authentication.
- Reviewer authorization.
- ECR version.
- Investigation status.
- Valid decision.
- Audit event creation.

The frontend alone must never enforce approval security.

### Important distinction

Approval of an ECR draft is not automatically equivalent to production release.

Production release remains a separately controlled workflow requiring the appropriate authorized processes.

---

## 20. Workflow Stage 15 — Audit and Final Status

**Stage ID:** WF-15

**Purpose:** Preserve the complete history of the investigation.

### Audit events

The system should record:

- PCN received.
- Document extracted.
- Change classified.
- BOM traversal completed.
- CAD analysis completed.
- Requirements retrieved.
- Compliance evidence retrieved.
- Engineering validation executed.
- Gap detected.
- Recovery attempted.
- Impact report generated.
- Draft ECR created.
- Human review started.
- Decision recorded.

### Example audit event

```json
{
  "event_id": "AUDIT-001",
  "run_id": "RUN-2026-001",
  "event_type": "engineering_validation",
  "status": "completed",
  "timestamp": "2026-12-02T10:15:00Z"
}
```

### Proposed final statuses

| Status | Meaning |
|---|---|
| RECEIVED | PCN submitted |
| PROCESSING | Document processing underway |
| INVESTIGATING | Agent analysis underway |
| NEEDS_INFORMATION | Required information missing |
| NEEDS_REVIEW | Investigation requires human attention |
| AWAITING_APPROVAL | Draft is awaiting authorized decision |
| APPROVED | Authorized reviewer approved the reviewed item |
| REJECTED | Authorized reviewer rejected the item |
| CHANGES_REQUESTED | Reviewer requested revisions |
| COMPLETED | Workflow finished |
| FAILED | Workflow could not complete |

A status should accurately reflect the actual workflow state. For example, `COMPLETED` must not be interpreted as product compliance approval.

---

## 21. Complete LangGraph Workflow

The following diagram maps business stages to the proposed agent graph.

```mermaid
flowchart TD
    START([Start]) --> A[pcn_ingestion]
    A --> B[change_classification]
    B --> C[bom_discovery]
    C --> D[variant_analysis]
    D --> E[cad_analysis]
    E --> F[requirements_analysis]
    F --> G[compliance_analysis]
    G --> H[engineering_validation]
    H --> I[manufacturing_impact]
    I --> J[gap_audit]

    J --> K{Complete?}
    K -->|No| L[fallback_parent_discovery]
    L --> C

    K -->|Yes| M[impact_summarization]
    M --> N[draft_ecr_generation]
    N --> O[Human Approval Interrupt]
    O --> P[human_approval_gate]
    P --> Q([End])
```

The `manufacturing_impact` node is an additional proposed node and should be added to the Agent Design and implementation when operational impact is included in the executable graph.

---

## 22. User Interface Workflow

The React application should make each investigation stage understandable to users.

### 22.1 Dashboard

The dashboard displays:

- Total investigations.
- Active investigations.
- Investigations awaiting review.
- Approved drafts.
- Rejected drafts.
- Recent activity.

### 22.2 New Investigation

The user submits:

- PCN document.
- Supplier name.
- Notification ID.
- Optional investigation description.

The application creates a new investigation record.

### 22.3 Investigation Progress

Display the progress of the agent workflow.

| Stage | Example status |
|---|---|
| PCN ingestion | Completed |
| Change classification | Completed |
| BOM discovery | Completed |
| Variant analysis | Completed |
| CAD analysis | Completed |
| Requirements analysis | In progress |
| Compliance analysis | Pending |
| Engineering validation | Pending |
| Gap audit | Pending |
| Draft ECR | Pending |

Progress should be driven by backend execution events rather than estimated frontend timers.

### 22.4 Impact Dashboard

Show:

- Affected component.
- Affected assemblies.
- Product variants.
- CAD differences.
- Requirement impacts.
- Compliance findings.
- Manufacturing findings.
- Validation statuses.
- Unresolved gaps.

### 22.5 Evidence Viewer

The evidence viewer should display:

- Document title.
- Revision.
- Page number.
- Relevant text.
- Evidence identifier.
- Retrieval source.

### 22.6 ECR Review Screen

Display the draft ECR and allow authorized reviewers to:

- Review findings.
- Inspect evidence.
- Add comments.
- Request changes.
- Approve or reject the draft.

---

## 23. Proposed API Workflow

The backend exposes the workflow through FastAPI.

The following endpoints are proposed API contracts, not existing implemented endpoints.

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/pcn/upload` | Upload a supplier PCN |
| POST | `/api/investigations` | Create investigation |
| GET | `/api/investigations` | List investigations |
| GET | `/api/investigations/{run_id}` | Retrieve investigation status |
| POST | `/api/investigations/{run_id}/start` | Start agent workflow |
| GET | `/api/investigations/{run_id}/impacts` | Retrieve impact findings |
| GET | `/api/investigations/{run_id}/evidence` | Retrieve supporting evidence |
| GET | `/api/investigations/{run_id}/ecr` | Retrieve draft ECR |
| POST | `/api/ecr/{ecr_id}/review` | Submit authorized reviewer decision |

### API execution sequence

```mermaid
sequenceDiagram
    participant U as User
    participant F as React Frontend
    participant A as FastAPI
    participant G as LangGraph
    participant D as PostgreSQL
    participant R as RAG Service

    U->>F: Upload PCN
    F->>A: POST /api/pcn/upload
    A->>D: Store investigation metadata
    A-->>F: Return run_id

    F->>A: Start investigation
    A->>G: Invoke graph
    G->>D: Retrieve engineering data
    G->>R: Retrieve compliance evidence
    G->>D: Store findings
    G-->>A: Return workflow status
    A-->>F: Return progress

    F->>A: Request impact report
    A->>D: Retrieve findings
    A-->>F: Return report
```

---

## 24. Workflow Data Flow

The investigation depends on multiple independent data sources.

| Data | Source | Used by |
|---|---|---|
| Supplier PCN | Document repository | Ingestion |
| Part metadata | Simulated Teamcenter | BOM discovery |
| BOM relationships | PostgreSQL/NetworkX | Impact discovery |
| Revisions | Simulated Teamcenter | Revision analysis |
| Variant effectivity | Simulated Teamcenter | Variant analysis |
| Geometry metadata | Simulated Designcenter | CAD analysis |
| Requirements | Simulated Polarion | Requirements analysis |
| Verification tests | Simulated Polarion | Test analysis |
| Technical documents | RAG repository | Compliance analysis |
| Inventory | Simulated ERP | Manufacturing impact |
| Purchase orders | Simulated ERP | Manufacturing impact |
| Manufacturing orders | Simulated MES/ERP | Manufacturing impact |
| Findings | PostgreSQL | Impact assessment |
| Decisions | PostgreSQL | Approval and audit |

---

## 25. Exception and Recovery Workflow

The system must not assume that every investigation will complete successfully.

### Common exceptions

| Exception | Expected behavior |
|---|---|
| Invalid PCN | Stop and request valid document |
| Missing part number | Request clarification |
| Component not found | Record unresolved component |
| Missing BOM relationship | Attempt bounded recovery |
| Missing CAD metadata | Mark CAD analysis UNKNOWN |
| Missing requirement | Record traceability gap |
| No RAG evidence | Record evidence gap |
| Conflicting revisions | Request engineering review |
| Database unavailable | Retry within configured limits |
| LLM unavailable | Use controlled failure handling |
| Approval unavailable | Keep investigation awaiting review |

### Recovery rules

1. Do not fabricate data.
2. Preserve previous successful results.
3. Retry only eligible failures.
4. Enforce maximum retries.
5. Log every failure.
6. Preserve unresolved gaps.
7. Escalate unresolved engineering issues.

---

## 26. Workflow Performance Metrics

The workflow should be evaluated using measurable project metrics.

### Processing metrics

| Metric | Description |
|---|---|
| PCN extraction time | Time to extract document information |
| BOM discovery time | Time to identify affected assemblies |
| CAD analysis time | Time to compare metadata |
| RAG retrieval time | Time to retrieve evidence |
| Validation time | Time to execute deterministic checks |
| Total investigation time | Time from start to draft assessment |

### Quality metrics

- Correct affected assembly discovery.
- Correct variant applicability.
- CAD comparison correctness.
- Requirement traceability recall.
- Evidence citation accuracy.
- Gap detection accuracy.
- Unsupported claim rate.
- Human correction rate.

### Initial project targets

The following are proposed acceptance benchmarks, not measured customer or Siemens performance results.

| Metric | Initial target |
|---|---:|
| Supported PCN extraction success | 95% |
| BOM impact recall on synthetic test cases | 95% |
| Citation reference validity | 100% |
| Critical gap detection on defined test cases | 100% |
| Unauthorized production actions | 0 |
| Untraceable critical findings | 0 |

---

## 27. End-to-End Test Scenario

### Test ID

`E2E-PCN-001`

### Scenario

A supplier submits a synthetic PCN replacing `HV-CON-001` with `HV-CON-009`.

### Expected workflow

| Step | Expected result |
|---|---|
| 1 | PCN successfully uploaded |
| 2 | Supplier and part information extracted |
| 3 | Change classified as component replacement |
| 4 | Affected BOM assemblies discovered |
| 5 | Applicable variants identified |
| 6 | CAD metadata compared |
| 7 | Linked requirements retrieved |
| 8 | Relevant technical evidence retrieved |
| 9 | Engineering validation executed |
| 10 | Missing evidence detected |
| 11 | Impact assessment generated |
| 12 | Draft ECR created |
| 13 | Workflow pauses for human review |
| 14 | Reviewer decision recorded |
| 15 | Audit history preserved |

### Expected final assessment

```json
{
  "run_id": "RUN-2026-001",
  "pcn_id": "PCN-2026-015",
  "workflow_status": "awaiting_approval",
  "impact_status": "requires_engineering_review",
  "draft_ecr": "DRAFT-ECR-2026-001",
  "human_review_required": true,
  "production_release_authorized": false
}
```

---

## 28. Implementation Roadmap

### Phase 1 — Workflow Foundation

- Create investigation API.
- Implement PCN upload.
- Create investigation records.
- Connect LangGraph.
- Implement shared agent state.

**Deliverable:** A basic investigation workflow.

### Phase 2 — PLM and BOM Investigation

- Implement simulated Teamcenter adapter.
- Add BOM graph traversal.
- Add revision handling.
- Add variant effectivity.

**Deliverable:** A working dependency impact investigation.

### Phase 3 — Engineering Investigation

- Add CAD metadata retrieval.
- Add requirements retrieval.
- Add test traceability.
- Implement deterministic validation.

**Deliverable:** Structured engineering findings.

### Phase 4 — Compliance Investigation

- Implement RAG ingestion.
- Implement hybrid retrieval.
- Add evidence provenance.
- Add citation validation.

**Deliverable:** Evidence-backed compliance investigation.

### Phase 5 — Manufacturing Investigation

- Add inventory retrieval.
- Add purchase-order retrieval.
- Add manufacturing-order retrieval.
- Add operational impact findings.

**Deliverable:** Extended engineering and manufacturing impact analysis.

### Phase 6 — Reporting and Governance

- Generate draft ECR.
- Implement approval interruption.
- Add reviewer authorization.
- Add audit events.
- Add checkpoint recovery.

**Deliverable:** Controlled review workflow.

### Phase 7 — Frontend and Testing

- Implement investigation dashboard.
- Implement progress display.
- Implement evidence viewer.
- Implement impact report.
- Implement ECR review screen.
- Add end-to-end tests.

**Deliverable:** Complete demonstrable prototype.

---

## 29. Definition of Done

- [ ] PCN submission works.
- [ ] Document extraction preserves source information.
- [ ] Change classification is validated.
- [ ] BOM traversal identifies expected assemblies.
- [ ] Variant and effectivity filtering work.
- [ ] CAD metadata comparison is deterministic.
- [ ] Requirements and verification records are retrieved.
- [ ] Compliance RAG returns traceable evidence.
- [ ] Engineering validation produces structured results.
- [ ] Missing information is explicitly recorded.
- [ ] Recovery attempts are bounded.
- [ ] Manufacturing and inventory findings are available.
- [ ] Impact assessment is generated.
- [ ] Draft ECR is created.
- [ ] Human approval is mandatory.
- [ ] Reviewer decisions are audited.
- [ ] Workflow can resume from checkpoints.
- [ ] Unauthorized production actions are blocked.
- [ ] End-to-end tests pass.

## 30. Final Workflow Decision

The project will implement a controlled, evidence-driven engineering change workflow.

The complete sequence is:

1. Supplier submits a PCN.
2. System extracts and validates the notification.
3. AI classifies the engineering change.
4. Graph analysis discovers affected assemblies.
5. Variant analysis identifies applicable configurations.
6. CAD analysis identifies potential geometry impacts.
7. Requirements analysis identifies verification obligations.
8. RAG retrieves supporting technical evidence.
9. Deterministic validation evaluates available engineering parameters.
10. Manufacturing analysis identifies operational impacts.
11. Gap audit checks investigation completeness.
12. Bounded recovery attempts resolve missing relationships.
13. Agent generates an impact assessment.
14. System prepares a draft ECR.
15. Authorized engineers review and decide.
16. System preserves the decision and audit history.

**Final principle:**

> The system automates engineering investigation, organizes technical evidence, and prepares change documentation. Authorized engineers retain responsibility for engineering approval, compliance decisions, and production release.
