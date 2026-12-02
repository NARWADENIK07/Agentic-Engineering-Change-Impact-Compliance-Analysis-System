# Project Requirements

This document defines the **functional** and **non-functional** requirements for the *Agentic Engineering Change Impact & Compliance Analysis System*. It specifies what the system must do (and must not do), the interfaces and data sources, safety boundaries, acceptance criteria, and other constraints. All requirements refer to the scenario of a synthetic supplier Product Change Notification (PCN) announcing replacement of high-voltage connector `HV-CON-001` with `HV-CON-009` in an 800V EV traction inverter. Components, metrics, and baselines are *synthetic/illustrative* unless otherwise noted.

## 1. Context & Overview

- **Domain:** Automotive / Electric Vehicle (powertrain), specifically an 800V traction inverter assembly.
- **Trigger:** A supplier’s PCN PDF (`mock_data/PCN-2026-015.pdf`) reports discontinuation of connector `HV-CON-001` and proposes `HV-CON-009` as a replacement.
- **Goal:** Automate the downstream *impact analysis* across the digital thread (PLM BOM, CAD, requirements, testing, compliance, manufacturing) to prepare a **draft Engineering Change Request (ECR)** and validation plan.
- **Scope:** 
  - Integrations via simulated adapters for:
    - **Siemens Teamcenter** (BOM, revisions, effectivity/variant rules)
    - **Siemens Designcenter** (3D CAD metadata: envelope, mounting geometry, clearance)
    - **Siemens Polarion** (safety requirements, test cases, traceability)
    - **ERP/Manufacturing** (inventory, orders, plant BOMs)
    - **Compliance Documents** (PDFs with standards and supplier specs)
  - **Agent Architecture:** Neuro-symbolic pipeline using LangGraph orchestrator, property-graph traversal (NetworkX + PostgreSQL), deterministic engineering rule checks (via Pydantic models), hybrid RAG for document search (PyMuPDF, BM25, BGE-M3 embeddings in ChromaDB), and *cyclic audit loops* to detect and correct missing information (`fallback_parent_discovery`).  
  - **Human-in-the-Loop:** Mandatory approval gates before any formal change is created (`interrupt_before=["human_approval_gate"]`).  
  - **Outputs:** Draft impact report, proposed test/validation plan, risk register, and preliminary ECR record (inserting as draft in Teamcenter/Polarion, not releasing any production BOM).

## 2. Functional Requirements

The system’s capabilities are divided by domain/function. Each requirement is tagged as **Mandatory** (M) or **Optional** (O). 

### 2.1 Supplier PCN Ingestion (Framing the Change)
- **FR1 (M):** *PCN Parsing.* The system shall ingest the supplier’s PCN (PDF or email) and extract key fields: old part ID (`HV-CON-001`), new part ID (`HV-CON-009`), revision numbers if present, change reason, and effective date.
- **FR2 (M):** *Component Validation.* The system shall verify that the `old_part` and `replacement_part` IDs exist in the product database (Teamcenter). If either is missing, log a warning and proceed with available data.
- **FR3 (M):** *Change Classification.* Based on extracted data, classify the change type (e.g. “component substitution – HV connector”) and identify the relevant engineering domains (mechanical, electrical, testing, compliance).

### 2.2 Teamcenter / BOM Integration
- **FR4 (M):** *Multi-level BOM Traversal.* Given the obsolete part ID, find all parent assemblies and product configurations in which it appears. Use effectivity rules and variant filters so that only currently shipped configurations (e.g. variant “EV-PREMIUM”) are considered. (Implement via PostgreSQL graph + NetworkX.)
- **FR5 (M):** *Product Variant Impact.* List all product variants or vehicle models using the old connector. If the part is used in multiple revisions or variants, identify each variant’s name, assembly ID, and revision.
- **FR6 (M):** *Indirect Dependencies.* Traverse up multiple levels: e.g., if the connector is inside a subassembly that is used in higher-level assemblies, include those as impacted. Do not miss indirect uses.
- **FR7 (M):** *BOM Data:** For each impacted assembly, retrieve and record its BOM details (components, quantities, revisions) from Teamcenter.
- **FR8 (O):** *Alternate Parts Check.* (Optional) If Teamcenter has substitute or alternate part records, identify any documented alternatives to `HV-CON-001` besides the supplier’s suggestion.

### 2.3 CAD/Design Impact Analysis
- **FR9 (M):** *CAD Metadata Retrieval.* For both old and new connector parts, retrieve 3D CAD metadata (dimensions: length, width, height; mounting hole pitch; pin configuration; thermal properties) using the Designcenter adapter.
- **FR10 (M):** *Envelope Comparison.* Compute the difference in 3D envelope (min/max coordinates) between the old and new parts. Validate whether physical space conflicts might occur in existing assemblies.
- **FR11 (M):** *Mounting Compatibility.* Check critical geometric parameters (e.g. hole spacing, pitch). If the new part’s mounting dimensions differ beyond tolerance (see Appendix A), flag a mechanical rework needed.
- **FR12 (M):** *Electrical/Mechanical Checks.* 
  - Verify that the new connector meets or exceeds voltage, current, and temperature requirements (e.g. 800V creepage distance per ISO 6469-3, IEC 60664-1 compliance, current derating curves).
  - Check IP (ingress protection) rating: ensure `IP67` (old) vs new’s rating; if lower, flag environmental test requirement.
  - Compare material and thermal limits; if new part’s temperature limit is lower, note potential derating.
  - (Implement these checks via deterministic Pydantic rules.)
- **FR13 (O):** *Thermal & Vibration Simulation.* (Optional) If available, perform or fetch simple thermal and vibration check results to confirm if substitution affects thermal rise or structural response.

### 2.4 Requirements & Test Case Analysis (Polarion)
- **FR14 (M):** *Requirements Retrieval.* From Polarion, retrieve all high-level and subsystem requirements linked to the old connector (`HV-CON-001`), especially those concerning safety (ASIL), electrical insulation, connectivity, IP rating, vibration, etc.
- **FR15 (M):** *Traceability Check.* For each affected requirement, list associated verification test cases and their status. Flag any requirement that has no linked test as a traceability gap.
- **FR16 (M):** *Impact Determination.* Determine which requirements are potentially impacted by the new connector (e.g., if insulation or temperature spec changes). Mark each as “No Impact,” “Potential Impact,” or “High Impact” and justify based on data (e.g. new connector’s spec differences).
- **FR17 (O):** *Automatic Citation.* (Optional) Provide references to requirement documents or CAD schematics supporting each impact determination.

### 2.5 Compliance Document Analysis (RAG + Retrieval)
- **FR18 (M):** *PCN Content Search.* Use a PDF parser (PyMuPDF) to verify that the PCN’s textual content is fully captured by the LLM. As fallback, the agent should have the entire PCN text accessible via its retrieval system.
- **FR19 (M):** *Standards Retrieval.* Maintain an index of compliance documents (e.g. ISO 6469-3, IEC 60664-1, supplier spec sheets) in a vector database (ChromaDB) using BGE-M3 embeddings with BM25 keyword search. The agent must retrieve relevant clauses (e.g. creepage distances, IP tables) when needed.
- **FR20 (M):** *Clause-Level Answers.* When the agent makes an engineering claim (e.g. “Creepage distance insufficient”), it must cite the specific clause/paragraph from the standard or supplier datasheet. 
- **FR21 (O):** *Additional Document Types.* (Optional) Extend compliance search to include regulatory data (e.g. UN-ECE regs, product category certifications) if relevant.

### 2.6 ERP and Manufacturing Data
- **FR22 (M):** *Inventory Check.* Query the ERP simulator for current stock of `HV-CON-001` and `HV-CON-009`. If old-part stock exists, note available quantity; if new-part orders exist, note expected arrival.
- **FR23 (M):** *Manufacturing Impact.* Identify any in-progress work orders or plant BOMs containing `HV-CON-001`. Flag if production instructions may require update.
- **FR24 (O):** *Supplier Qualification.* (Optional) Fetch supplier qualification status or performance data (if in ERP) for the new part.

### 2.7 Agent Orchestration & Workflow
- **FR25 (M):** *LangGraph Pipeline.* The entire analysis must be orchestrated by LangGraph, breaking the task into modular tools and steps (PCN parsing, graph traversal, RAG search, etc.).
- **FR26 (M):** *Multi-step Planning.* The agent must autonomously plan its sequence of tool calls (e.g., after PCN parsing, call Teamcenter, then CAD checks, then Polarion, then RAG, etc.) and dynamically adjust if data is missing (fallback loops).
- **FR27 (M):** *Fallback / Gap Audit.* Implement a cyclic check (`fallback_parent_discovery`) that reviews which expected data or links are still unresolved (e.g., unsearched variants, missing CAD checks, missing requirements). The agent must attempt alternative queries or escalate the issue before finalizing.
- **FR28 (M):** *Interruptable Flow.* Insert an explicit human approval step (`interrupt_before=["human_approval_gate"]`) before any draft outputs are created, ensuring the agent stops and waits for sign-off.

### 2.8 Draft Change Request Output
- **FR29 (M):** *Impact Report Generation.* Produce a structured report (JSON and human-readable summary) listing:
  - Impacted parts and assemblies (with variant, revision).
  - Affected requirements and test plans.
  - Results of CAD/deterministic checks with PASS/FAIL.
  - Compliance references (clause citations).
  - Detected risks, missing data, and required follow-ups.
- **FR30 (M):** *Draft ECR Creation.* Using the Teamcenter/Polarion adapters, create draft records for the engineering change and associated validation tasks. The draft must include summary fields, attached evidence references, and links to traced items, but not finalize or release any changes without human approval.
- **FR31 (O):** *Automatic Notifications.* (Optional) Notify relevant engineers (design, quality, etc.) via an internal message/email simulation about the pending change and link to the report.

### 2.9 User Interface (React)
- **FR32 (M):** *Blast-Radius Visualization.* Provide an interactive network graph (React Flow) showing the “blast radius” of the change: starting from the old part, highlighting impacted assemblies, requirements, and tests. Nodes must be clickable to view details (e.g. via backend API endpoints).
- **FR33 (O):** *Manual Override.* (Optional) Allow a human reviewer to mark an impacted item as “False Positive” or add a missed dependency manually in the UI, which should be recorded in the audit log.

## 3. Non-Functional Requirements

### 3.1 Performance & Scalability
- **NFR1 (M):** *Response Time.* The initial end-to-end analysis (seed to draft report) should complete within **4 hours wall-clock** in the prototype environment. (Target dramatically below the baseline manual 16–24 hours.)
- **NFR2 (O):** *Scalability.* The system design should allow scaling to larger BOMs (10x component count) without fundamental changes.

### 3.2 Reliability & Robustness
- **NFR3 (M):** *Idempotence.* Tool calls (API adapters) must be idempotent; repeated calls produce consistent results or cache reuse.
- **NFR4 (M):** *Error Handling.* The agent must handle transient failures (API timeouts, PDF parse errors) by retrying or logging and proceeding with partial data. It should not crash or hang indefinitely.
- **NFR5 (M):** *Determinism.* Engineering checks (e.g., Pydantic validations) must be deterministic and not change on repeated runs given the same inputs.
- **NFR6 (M):** *Data Consistency.* The system must respect revision/effectivity: it should not match outdated BOM items against new part data, etc.

### 3.3 Security & Privacy
- **NFR7 (M):** *Local Deployment.* All components (LLM, embeddings, data) must run on-premises or in the local environment. No external API calls to model providers or cloud services are allowed. (Use Ollama for local LLM inference.)
- **NFR8 (M):** *Access Control.* The system must simulate role-based access: only authorized roles can approve changes, view certain data, or trigger the agent. For prototype, an emulated check is sufficient.
- **NFR9 (M):** *Data Privacy.* No logging of sensitive data beyond audit logs. Mock data must not contain real PII. Communications between components should be secure (e.g. HTTPS for APIs in Docker).

### 3.4 Maintainability & Extensibility
- **NFR10 (M):** *Modular Design.* The codebase should be organized by functionality (adapters, agent logic, UI) to allow independent updates. New adapters (e.g. for additional ERPs or CAD systems) should be pluggable.
- **NFR11 (O):** *Configurable Embeddings.* It should be straightforward to swap the embedding model (e.g. BGE-M3) or retrieval method if needed.
- **NFR12 (M):** *Version Control.* All source code and data (mock datasets) are versioned in Git. The documentation should be kept in sync (as it is here in `docs/`).

### 3.5 Usability
- **NFR13 (M):** *Logging & Traceability.* Every decision and data retrieval (agent chain-of-thought) must be logged with source references (database row IDs, document names, page numbers). This enables auditability of the reasoning.
- **NFR14 (M):** *Reproducibility.* Running `seed_all.py` followed by a single PCN upload should produce deterministic output given the same synthetic dataset.
- **NFR15 (M):** *User-Friendly.* The generated report and UI should present information clearly. For example, list impacted items in tables and highlight high-severity issues.

## 4. Safety & Governance Requirements

- **SR1 (M):** *Safety Boundary.* The agent **must not** make any final engineering decisions or release any changes to production BOMs. Its outputs are **draft** analyses only. Final sign-off is always by a human engineer.
- **SR2 (M):** *Human Oversight.* Explicit human approval is required before any formal change request is created (`interrupt_before=["human_approval_gate"]`). The agent should be designed so that this checkpoint cannot be bypassed.
- **SR3 (M):** *No Hallucinated Conclusions.* The agent’s claims must be backed by data. E.g., if no test exists for a requirement, the agent should flag it rather than invent a test.
- **SR4 (M):** *Audit Logging.* All agent actions (tool calls, decisions, loops) and human approvals should be recorded in an immutable audit log (e.g., append-only file or database table).
- **SR5 (M):** *Regulatory Compliance.* Although the data is synthetic, the system shall mimic compliance with relevant standards (ISO, IEC). The actual standards text can be embedded in mock PDFs, and the agent must cite them as if performing a real compliance check.

## 5. Data & Interfaces

- **Input Data:**
  - **Supplier PCN:** PDF or text (`mock_data/PCN-2026-015.pdf`), containing old/new part IDs.
  - **Teamcenter Data:** JSON/CSV mocks for BOMs, parts, revisions (seeded via `backend/scripts/seed_all.py`).
  - **CAD Metadata:** JSON/CSV for geometric properties (e.g., `mock_data/cad_properties.json`).
  - **Requirements:** JSON/CSV export of Polarion requirements and links (e.g., `mock_data/requirements.csv`).
  - **Verification Tests:** JSON/CSV of test case definitions and results.
  - **Compliance PDFs:** Scanned or text PDFs of standards, supplier datasheets (in `mock_data/compliance/`).
  - **ERP Data:** JSON/CSV of inventory and orders (e.g., `mock_data/inventory.json`).
- **Output Data:**
  - **Impact Report:** Structured JSON and a human-readable summary (Markdown/PDF).
  - **Draft ECR:** Data inserted into the Teamcenter/Polarion mock via API (simulated by writing JSON to `backend/data/`).
  - **Audit Log:** Text/JSON log file listing each agent action.
- **APIs / Endpoints:**
  - **Teamcenter Adapter:** Endpoints or functions like `get_bom(assembly_id, revision)`, `get_where_used(part_id)`, `get_product_variants(part_id)`.
  - **Designcenter Adapter:** Functions like `get_cad_properties(part_id)`, `check_compatibility(old_id, new_id)`.
  - **Polarion Adapter:** `search_requirements(query)`, `get_linked_requirements(part_id)`, `get_test_cases(requirement_id)`.
  - **Document Search:** `search_supplier_notices(part_id)`, `search_compliance_documents(query)`, `extract_pdf_clause(document, clause_id)`.
  - **ERP Adapter:** `get_inventory(part_id)`, `get_open_orders(part_id)`, `get_wip_orders(part_id)`.
  - **Agent Coordination:** LangGraph nodes calling the above tools in sequence.
  - **Frontend API:** Backend endpoints for UI to fetch report data (e.g., `/api/impacts`, `/api/bom`).
- **Data Formats:** JSON and CSV for structured data, PDF/TXT for documents. Embeddings stored in ChromaDB.

## 6. Assumptions & Open Questions

- **Assumption:** The mock datasets are consistent and cover the necessary relations (no missing link that isn't flagged as a test case).
- **Assumption:** The new connector’s spec details are accurate and complete; if not, the agent will note data gaps.
- **Assumption:** All effectivity rules (variant date ranges) are encoded in the BOM data.
- **Open Question:** How to handle multi-revision scenarios (e.g., if both old and new parts have multiple revisions)? For simplicity, assume revision “A” for both in this project.
- **Open Question:** If multiple suppliers or multiple replacement options exist, the agent currently considers only one new part; extension to multiple replacements is future work.
- **Open Question:** The compliance RAG uses BGE-M3; if a smaller model is needed for performance, that can be swapped out.

## 7. Acceptance Criteria & Traceability

The system will be validated against synthetic test cases. Key metrics (from [docs/EVALUATION.md](./EVALUATION.md)) include:

- **AC1:** Impacted-item recall ≥ 95%. (The agent must identify at least 95% of all truly impacted assemblies/parts in test scenarios.)
- **AC2:** Impact classification precision ≥ 90%. (At least 90% of identified “impacted” items should indeed be impacted.)
- **AC3:** 100% evidence coverage for reported critical impacts. (Every reported high-impact item must cite a source: a BOM record, requirement ID, or document clause.)
- **AC4:** Revision consistency check = 100%. (All part IDs in the report must match correct revisions per the database.)
- **AC5:** Tool call success ≥ 99%. (Tools should execute successfully in all controlled test runs; failures logged/retried.)
- **AC6:** Analysis time reduction ≥ 70% compared to manual baseline. (Prototype should perform full analysis in under 4 hours wall-clock.)
- **AC7:** Human approval gate enforced. (Tests ensure the agent stops for approval before creating drafts.)
- **AC8:** No unauthorized actions. (If tested on protected data, no actual changes to production data occur.)
- **AC9:** No unsupported engineering claims. (Any claim without a source should trigger a test failure.)

Each requirement above should be covered by at least one unit or integration test (e.g., Pytest). For instance:
- A test for **FR4** could insert a multi-level BOM and verify `get_where_used()` finds the correct assemblies.
- A test for **FR12** checks that if new part’s creepage is 10% less than required, the agent flags it.
- A test for **SR1** ensures the agent does not proceed past the human approval without the interrupt.

Traceability is ensured by linking each FR/NFR/SR to either a section in the `docs/` or to a specific test. For example, **NFR7** corresponds to the requirement “Local LLM (Ollama, no internet)” described in [docs/TECH_STACK.md](./TECH_STACK.md).  

---

**Status:** Draft requirements. Changes to scope or design should be reflected here. This document, along with the [README](../README.md), guides development and testing.