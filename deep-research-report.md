# Agentic Engineering Change Impact & Compliance Analysis System

Automated cross-system impact analysis for EV traction inverter changes. Integrating Teamcenter (BOMs), Designcenter (CAD), Polarion (requirements), and ERP, this agent drastically reduces manual engineering change assessment from days to hours while ensuring full traceability and compliance. 

![Python](https://img.shields.io/badge/python-%233670A0.svg?style=for-the-badge&logo=python&logoColor=ffdd54) ![FastAPI](https://img.shields.io/badge/fastapi-%23009688.svg?style=for-the-badge&logo=fastapi&logoColor=white) ![LangGraph](https://img.shields.io/badge/langgraph-%231C3C3C.svg?style=for-the-badge&logo=langgraph&logoColor=white) ![Ollama](https://img.shields.io/badge/ollama-%23000000.svg?style=for-the-badge&logo=ollama&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/postgres-%23316192.svg?style=for-the-badge&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=white)

## The Industrial Problem & Solution

**Problem:** In automotive EV powertrain development, a supplier’s Product Change Notification (PCN) for a high-voltage connector (e.g. obsoleting **HV-CON-001** in favor of **HV-CON-009**) triggers a complex, multi-team impact analysis.  Data is siloed: CAD models in Designcenter, BOMs and revisions in Teamcenter, requirements/tests in Polarion, and manufacturing data in ERP.  Hidden multi-level BOM dependencies and incomplete trace links make manual investigation error-prone. Engineers typically spend ~16–24 hours collecting where-used reports, checking CAD clearances, finding linked requirements/tests, and drafting impact reports. Missed impacts can cause rework, repeated testing, and production delays.

**Solution:** The agent automates end-to-end change impact analysis via an AI-driven workflow. It ingests the supplier notice, identifies the old and new part IDs, and traverses Teamcenter’s variant- and effectivity-aware BOM graph to find all affected assemblies and product variants. It then fetches CAD metadata (3D envelope, mounting geometry) from Designcenter and performs deterministic checks (clearance, creepage per IEC 60664-1/ISO 6469-3, thermal current, IP rating). Concurrently, it queries Polarion to retrieve linked ASIL requirements and test cases, and runs a hybrid RAG search on compliance documents (PDFs) for relevant clauses. Throughout this process, the agent detects missing links (e.g. undocumented requirement-test relationships), validates consistency, and flags uncertainties. The result is a draft Engineering Change Report and “blast-radius” impact dashboard, ready for human review, not an immediate release.

## System Architecture

```mermaid
flowchart LR
    Supplier["Supplier PCN Trigger"] --> Orchestrator["LangGraph Agent Orchestrator"]
    subgraph Adapters 
      TC["Teamcenter (BOM) Adapter"]
      CAD["Designcenter (CAD) Adapter"]
      Polarion["Polarion (Requirements) Adapter"]
      Validator["Deterministic Validator (CAD & Physics Checks)"]
      Compliance["Hybrid Compliance RAG (PDF Search)"]
      ERP["ERP/Manufacturing Adapter"]
    end
    Orchestrator --> TC
    Orchestrator --> CAD
    Orchestrator --> Polarion
    Orchestrator --> Validator
    Orchestrator --> Compliance
    Orchestrator --> ERP
    Orchestrator -->|"gap-audit loop"| Orchestrator
    Orchestrator --> Approval["Human-in-the-Loop Approval Gate"]
    Approval --> Draft["Draft ECR & Impact Dashboard"]
```

This neuro-symbolic architecture combines:
- **Knowledge graph traversal:** The Teamcenter BOM (including revisions, variants, and effectivity rules) is modeled as a property graph (using NetworkX over PostgreSQL) for deep where-used analysis.
- **Deterministic engineering checks:** Python/Pydantic rules evaluate CAD metadata (clearance envelopes, creepage/clearance for 800V per ISO 6469-3/IEC 60664-1, temperature derating, IP ratings, vibration criteria).
- **Cyclic agent orchestration:** LangGraph manages multi-step reasoning. It issues tool/API calls, audits for missing data (fallback or “parent” loop), and halts at a mandatory human approval gate rather than auto-committing any change.
- **Hybrid RAG search:** For compliance, the agent uses PyMuPDF and BM25 with BGE-M3 embeddings (in ChromaDB) to retrieve clause-level evidence from technical PDFs.
- **Human oversight:** The final output is a draft Engineering Change Request (ECR) package with detailed impact analysis, not an automated release. Engineers review all findings before any BOM or design update.

## Core Features

- **Multi-hop BOM Traversal:** Automatically finds all product variants/assemblies affected by the obsolete component, including nested and configuration-specific dependencies.
- **Deterministic 3D & Physics Checks:** Compares old vs. new connector dimensions, mounting pitch, sealing, and electrical ratings using rule-based validation (e.g. creepage distances, thermal derating).
- **Requirements & Test Impact:** Retrieves linked requirements and verification cases from Polarion; flags which ASIL or safety tests must be repeated or reviewed.
- **Missing-Link Detection:** Identifies incomplete traceability (e.g. unlinked requirement-test pairs or undocumented design changes) and flags them for human attention.
- **Audit Trail & Evidence:** Every finding cites its source (Part IDs, revision, document page, requirement ID, etc.) and is logged. All tool calls and decisions are recorded for full traceability.
- **Interactive Blast-Radius UI:** A React-based dashboard visualizes the change “blast radius” on the product graph. Engineers can click through affected components and requirements.
- **Generator of Draft Change Package:** Produces a preliminary impact report and draft ECR in Teamcenter/Polarion format, ready for review (with no action taken until approval).

## Tech Stack

| Component                  | Technology                             |
|----------------------------|----------------------------------------|
| Agent Orchestration        | LangGraph                              |
| LLM                        | Ollama (local LLM, e.g. *gpt-oss:20b*) |
| Backend API                | FastAPI (Python 3.11)                  |
| Database (PLM/Graph)       | PostgreSQL (+ pgvector for vectors)    |
| Vector Store               | ChromaDB                               |
| Document Parsing           | PyMuPDF / PDFPlumber                   |
| Text Embeddings            | BGE-M3 (for RAG)                       |
| Data Validation            | Pydantic (Python)                      |
| Frontend UI                | React (with React Flow for graphs)     |
| Deployment & Containerization | Docker & docker-compose            |
| Testing                    | Pytest                                 |

## Repository Structure & Documentation

```
engineering-change-agent/
├── docs/
│   ├── [PROJECT_REQUIREMENTS.md](docs/PROJECT_REQUIREMENTS.md)         - Functional requirements and scenarios
│   ├── [SYSTEM_ARCHITECTURE.md](docs/SYSTEM_ARCHITECTURE.md)         - Detailed architecture diagram and flow
│   ├── [TECH_STACK.md](docs/TECH_STACK.md)                           - Languages, frameworks, and versions
│   ├── [DATA_DICTIONARY.md](docs/DATA_DICTIONARY.md)                 - Schemas for BOMs, CAD, requirements, etc.
│   ├── [DATABASE_SCHEMA.md](docs/DATABASE_SCHEMA.md)                 - ER diagrams and graph schema
│   ├── [AGENT_DESIGN.md](docs/AGENT_DESIGN.md)                       - Agent planning, memory, and validation logic
│   ├── [TOOL_REGISTRY.md](docs/TOOL_REGISTRY.md)                     - Definitions of all mocked system adapters/APIs
│   ├── [RAG_PIPELINE.md](docs/RAG_PIPELINE.md)                       - Compliance document ingestion and retrieval
│   ├── [WORKFLOW.md](docs/WORKFLOW.md)                               - Step-by-step LangGraph execution flow
│   ├── [EVALUATION.md](docs/EVALUATION.md)                           - Test cases, metrics, and acceptance criteria
│   └── [SECURITY_AND_GOVERNANCE.md](docs/SECURITY_AND_GOVERNANCE.md) - Data privacy, access control, audit & compliance
├── README.md   - This overview
├── backend/    - FastAPI service and agent logic
├── frontend/   - React-based UI (with interactive graph view)
├── mock_data/  - Synthetic BOMs, CAD metadata, requirements, PDFs, etc.
├── tests/      - Automated tests (integration and unit tests)
├── notebooks/  - Exploratory analysis and data setup scripts
└── docker/     - Dockerfiles and `docker-compose.yml` for infrastructure
```

## Quickstart & Local Setup

1. **Prerequisites:** Ensure you have Python 3.11+, Node.js 20+, Docker & Docker Compose, and [Ollama](https://ollama.com/) installed (for local LLMs).
2. **Clone Repo:**  
   ```bash
   git clone https://github.com/your-org/engineering-change-agent.git
   cd engineering-change-agent
   ```
3. **Pull LLM Model:** (required initial step with internet)  
   ```bash
   ollama pull gpt-oss:20b
   ```  
   *This example uses the `gpt-oss:20b` model (approx 14GB) recommended for agentic workflows.*
4. **Start Services:**  
   ```bash
   docker-compose -f docker/docker-compose.yml up --build -d
   ```  
   This launches PostgreSQL, Chroma, and the FastAPI backend.
5. **Seed Data & Index Documents:**  
   Run the provided seeding scripts to load the synthetic product graph and compliance PDFs:  
   ```bash
   docker-compose exec backend python backend/scripts/seed_all.py
   ```  
   *(Scripts will ingest mock Teamcenter BOMs, CAD specs, Polarion requirements, and index compliance PDFs into Chroma.)*
6. **Start Frontend:**  
   ```bash
   cd frontend
   npm install
   npm start
   ```  
   The React app (with the blast-radius visualizer) will be available at [http://localhost:3000](http://localhost:3000).
7. **Run a Sample PCN Walkthrough:**  
   In the web UI, upload the example supplier notification PDF (e.g. `mock_data/PCN-2026-015.pdf`). The agent will process the change, and you can review the generated impact report and visualization.  

All services run locally; no cloud APIs are called. For updates or debugging, consult the `backend/` logs and the doc links above.

## Governance & Evaluation Benchmarks

**Safety Boundary:** This is a decision-support system. The AI agent *only prepares draft change packages and evidence* for human engineers to review. **It NEVER autonomously certifies safety or releases any product design or BOM into production.** All findings must be approved by the responsible engineering and quality teams. The system enforces role-based access and audit logging for compliance.

**Evaluation Targets (illustrative):** The project aims to catch ≥95% of all actual impacted items (recall) and ≥90% precision in impact classification, with 100% coverage of source evidence for critical findings. We target a ≥70% reduction in analysis time versus the manual 16–24 hour baseline. Crucially, there must be **0 unauthorized production releases** and **0 unsupported engineering claims**. These metrics are illustrative acceptance criteria for the prototype, not official Siemens benchmarks.

By achieving these targets and enforcing human-in-the-loop reviews, the agent ensures faster, more reliable engineering change management without sacrificing compliance or safety.

