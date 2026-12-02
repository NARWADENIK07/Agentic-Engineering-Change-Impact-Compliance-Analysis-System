# Technology Stack

## Agentic Engineering Change Impact & Compliance Analysis System

**Project Name:** `engineering-change-agent`  
**Document:** `TECH_STACK.md`  
**Version:** 1.0  
**Status:** Proposed Implementation Baseline

---

# 1. Overview

This document defines the technology stack for the Agentic Engineering Change Impact & Compliance Analysis System.

The project is designed as an independently developed, AI-powered engineering change intelligence platform that simulates integrations with:

- Siemens Teamcenter — Product Lifecycle Management (PLM)
- Siemens Designcenter (formerly NX) — Computer-Aided Design (CAD)
- Siemens Polarion — Application Lifecycle Management (ALM)
- ERP and Manufacturing systems

The system analyzes a synthetic supplier Product Change Notification (PCN) involving the replacement of high-voltage connector `HV-CON-001` with `HV-CON-009` in an 800V electric vehicle traction inverter.

The architecture follows a **Neuro-Symbolic AI approach**, combining:

1. LLM-based planning and reasoning.
2. Graph-based engineering dependency discovery.
3. Deterministic Python engineering validation.
4. Hybrid retrieval-augmented generation (RAG).
5. Cyclic agent orchestration.
6. Mandatory Human-in-the-Loop (HITL) approval.

All Siemens platform integrations in this project are simulated through independently developed adapters. Access to proprietary Siemens systems is not required.

# 2. Technology Stack Summary

The following technologies form the recommended implementation baseline.

| Architectural Layer | Technology | Responsibility |
|---|---|---|
| Programming Language | Python 3.11+ | Backend, agent, validation |
| Backend Framework | FastAPI | REST API and service integration |
| Agent Framework | LangGraph | Cyclic agent orchestration |
| LLM Runtime | Ollama | Local LLM inference |
| LLM Model | GPT-OSS 20B | Planning, reasoning, tool selection |
| Structured Database | PostgreSQL | Engineering and workflow records |
| Graph Processing | NetworkX | Multi-hop dependency traversal |
| Data Validation | Pydantic | Structured schemas and engineering checks |
| Document Extraction | PyMuPDF | PDF text extraction |
| Keyword Retrieval | BM25 | Compliance keyword search |
| Embedding Model | BAAI/bge-m3 | Semantic document embeddings |
| Vector Database | ChromaDB | Vector storage and retrieval |
| Frontend Framework | React | Engineering dashboard |
| Graph Visualization | React Flow | Impact dependency visualization |
| Containerization | Docker | Application deployment |
| Service Orchestration | Docker Compose | Local multi-service environment |
| Testing | Pytest | Unit, integration, and workflow tests |

# 3. Backend Technology

## 3.1 Python 3.11+

**Purpose:** Primary programming language for the backend and AI infrastructure.

Python will implement:

- Agent orchestration.
- Engineering data processing.
- Enterprise mock adapters.
- Graph traversal.
- CAD metadata comparisons.
- Compliance validation.
- RAG pipelines.
- API integration.
- Automated testing.

Why Python?

- Strong AI/ML ecosystem.
- Extensive engineering and scientific computing libraries.
- Native integration with LangGraph and FastAPI.
- Suitable for deterministic validation and data processing.

Python is the primary language for the entire agent execution layer.

## 3.2 FastAPI

**Purpose:** Backend API framework.

FastAPI acts as the communication layer between the React frontend, agent orchestration system, and enterprise adapters.

Responsibilities:

- Receive supplier PCN submissions.
- Start engineering impact analysis.
- Manage analysis execution.
- Retrieve impact reports.
- Provide BOM and graph information.
- Manage human approval interactions.
- Expose agent execution results.

Example API operations:

| Operation | Responsibility |
|---|---|
| Submit PCN | Accept engineering change notification |
| Start analysis | Initiate LangGraph workflow |
| Retrieve impact | Return affected engineering objects |
| Retrieve BOM | Return product structure information |
| Review analysis | Present findings for human approval |
| Generate draft ECR | Prepare engineering change documentation |

Example API paths established in the architecture:

```text
/api/impacts
/api/bom
```

Additional API contracts will be defined during backend implementation.

Why FastAPI?

- Asynchronous request handling.
- Pydantic integration.
- Automatic API documentation.
- Simple Python integration.
- Suitable for modular service development.

# 4. AI Agent Technology

## 4.1 LangGraph

**Purpose:** Orchestrate the engineering change analysis workflow.

LangGraph is the central orchestration framework.

Unlike a basic chatbot, this system requires multi-step execution, conditional routing, retries, verification, and human approval.

The agent workflow includes:

| Agent Node | Responsibility |
|---|---|
| `pcn_ingestion` | Extract change information |
| `change_classification` | Identify change type and affected component |
| `bom_discovery` | Discover affected product structures |
| `variant_analysis` | Apply variant and effectivity rules |
| `cad_analysis` | Analyze CAD metadata |
| `requirements_analysis` | Identify affected requirements |
| `compliance_analysis` | Retrieve relevant compliance evidence |
| `engineering_validation` | Execute deterministic checks |
| `gap_audit` | Identify missing information |
| `fallback_parent_discovery` | Recover missing relationships |
| `impact_summarization` | Prepare evidence-backed findings |
| `human_approval_gate` | Pause for engineering approval |
| `draft_ecr_generation` | Prepare the draft change package |

The workflow uses conditional edges and cycles to revisit incomplete analysis.

### Human-in-the-Loop

Mandatory approval is implemented through LangGraph interruption:

```python
interrupt_before=["human_approval_gate"]
```

The agent must stop before the approval node and wait for an authorized human decision.

The workflow should use persistent checkpointing so that the analysis can resume with its existing state.

The agent cannot independently approve safety compliance or release production BOMs.

## 4.2 Ollama

**Purpose:** Local LLM inference runtime.

Ollama provides the local execution environment for the language model.

Benefits:

- Local inference.
- No mandatory external LLM API.
- Reduced engineering-data exposure.
- Support for locally managed models.
- Integration with Python applications.

### Selected model

**GPT-OSS 20B**

Model identifier:

```bash
gpt-oss:20b
```

Pull the model:

```bash
ollama pull gpt-oss:20b
```

Start the local inference service:

```bash
ollama serve
```

Use the model for:

- PCN interpretation.
- Agent planning.
- Tool selection.
- Engineering document interpretation.
- Missing-information analysis.
- Impact report generation.

Important: The LLM is not the authority for engineering calculations. Critical checks must be performed by deterministic Python functions.

Model selection and inference performance must be validated against available hardware and tool-calling compatibility.

# 5. Database and Graph Technologies

## 5.1 PostgreSQL

**Purpose:** Primary structured database.

PostgreSQL stores the synthetic enterprise engineering dataset and agent execution records.

It will manage:

- Parts and components.
- Product assemblies.
- BOM relationships.
- Product variants.
- Revision history.
- Effectivity information.
- Engineering requirements.
- Verification test cases.
- Supplier notifications.
- Inventory records.
- Manufacturing records.
- Agent execution and audit information.
- Human approval decisions.

Why PostgreSQL?

- Relational data integrity.
- ACID transactions.
- Complex joins.
- JSON support.
- Reliable persistence.
- Open-source licensing.

PostgreSQL is the source of truth for the synthetic engineering records.

## 5.2 NetworkX

**Purpose:** Engineering dependency graph processing.

A component change can affect multiple levels of product structure.

NetworkX will represent relationships between engineering objects.

Example:

```text
HV-CON-001
    |
    v
INV-ASSY-001
    |
    v
EV-PLATFORM-001
    |
    +------ EV-BASE
    |
    +------ EV-PREMIUM
    |
    +------ EV-PERFORMANCE
```

The graph will support:

- Multi-level BOM traversal.
- Where-used analysis.
- Parent-child relationships.
- Variant-aware dependency discovery.
- Effectivity filtering.
- Requirement relationships.
- Verification traceability.
- Missing-link detection.

### Why PostgreSQL + NetworkX?

PostgreSQL manages persistent structured information.

NetworkX provides flexible in-memory graph algorithms.

This hybrid architecture avoids requiring a dedicated graph database for the initial prototype.

# 6. Engineering Validation Technology

## 6.1 Pydantic

**Purpose:** Structured data validation and engineering rule input validation.

Pydantic ensures that engineering records have valid structures and expected data types.

Example:

```python
from pydantic import BaseModel, Field


class CADProperties(BaseModel):
    part_id: str
    revision: str

    length_mm: float = Field(gt=0)
    width_mm: float = Field(gt=0)
    height_mm: float = Field(gt=0)

    mounting_pitch_mm: float = Field(gt=0)
    temperature_limit_c: float

    ip_rating: str
```

The engineering validation module will implement:

| Validation | Responsibility |
|---|---|
| 3D envelope comparison | Compare old and replacement dimensions |
| Mounting tolerance | Evaluate mounting pitch differences |
| Clearance validation | Compare available geometric clearances |
| Creepage validation | Evaluate applicable insulation requirements |
| Thermal derating | Evaluate current capacity against temperature |
| IP rating comparison | Compare ingress protection ratings |
| Revision validation | Detect inconsistent engineering revisions |

Important distinction:

Pydantic validates data structures and constraints. The engineering calculations themselves will be implemented using explicit Python functions and domain-specific validation rules.

The validator must not treat an illustrative threshold as an official engineering requirement.

# 7. Compliance RAG Technology

## 7.1 PyMuPDF

**Purpose:** PDF document extraction.

Used to extract text and page information from:

- Supplier specifications.
- Engineering reference documents.
- Synthetic compliance documents.
- Technical datasheets.

Example:

```python
import fitz

document = fitz.open("document.pdf")

for page_number, page in enumerate(document):
    text = page.get_text()

    print(page_number + 1)
    print(text)
```

Page numbers must be retained so the final report can identify evidence locations.

## 7.2 BM25

**Purpose:** Keyword-based document retrieval.

BM25 identifies documents and clauses containing important technical terms.

Example search terms:

```text
800V insulation
creepage distance
electrical clearance
temperature derating
IP67
connector vibration
```

BM25 provides strong lexical retrieval for exact engineering terminology.

## 7.3 BAAI/bge-m3

**Purpose:** Semantic embedding generation.

The embedding model converts technical text into vector representations.

This allows the system to retrieve semantically related content even when the query and document use different wording.

Example:

```text
Query:
High-voltage connector insulation requirements

Retrieved content:
Electrical insulation coordination and separation requirements
```

## 7.4 ChromaDB

**Purpose:** Vector storage and semantic retrieval.

ChromaDB stores document embeddings and associated metadata.

Metadata should include:

- Document identifier.
- Document revision.
- Page number.
- Clause identifier.
- Source filename.
- Document classification.

### Hybrid RAG Architecture

```text
Engineering PDF
      |
      v
    PyMuPDF
      |
      v
 Text Extraction
      |
      v
 Clause-Level Chunking
      |
      +-------------------+
      |                   |
      v                   v
    BM25              BGE-M3
      |                   |
      v                   v
 Keyword Search     Embeddings
      |                   |
      |                   v
      |                ChromaDB
      |                   |
      +---------+---------+
                |
                v
       Hybrid Retrieval
                |
                v
       Evidence Validation
                |
                v
       Clause-Level Citations
```

The final report must identify the source document, revision, page, and clause where available.

### Compliance document licensing

Official ISO and IEC standards are copyrighted/licensed materials.

The project must not redistribute unauthorized copies.

For independent development, use:

- Authorized standards access where available.
- Synthetic technical reference PDFs.
- Clearly labelled illustrative compliance documents.

Synthetic documents must never be represented as official ISO or IEC publications.

# 8. Frontend Technology

## 8.1 React

**Purpose:** Engineering impact dashboard.

React will provide the user interface for:

- PCN submission.
- Analysis status.
- Impact summaries.
- Affected component lists.
- Requirements and test results.
- Compliance evidence.
- Engineering approval.
- Draft ECR review.

The frontend communicates with FastAPI.

## 8.2 React Flow

**Purpose:** Interactive engineering blast-radius visualization.

React Flow visualizes the relationships discovered by the agent.

Example:

```text
HV-CON-001
    |
    v
INV-ASSY-001
    |
    +---- CAD Assembly
    |
    +---- REQ-HV-014
    |          |
    |          v
    |       TEST-HV-021
    |
    +---- EV-PREMIUM
    |
    +---- EV-PERFORMANCE
```

The visualization should distinguish:

- Original component.
- Replacement component.
- Affected assemblies.
- Impacted variants.
- Affected requirements.
- Verification cases.
- Missing relationships.
- Human approval status.

The dashboard must display evidence and impact status rather than presenting LLM-generated conclusions as verified facts.

# 9. Infrastructure and Deployment

## 9.1 Docker

**Purpose:** Containerization.

Docker packages application services into reproducible execution environments.

The project uses containers for the backend, database, vector store, and frontend as configured in Docker Compose.

## 9.2 Docker Compose

**Purpose:** Local multi-service orchestration.

The project infrastructure is defined in:

```text
docker/docker-compose.yml
```

Expected services include:

- FastAPI backend.
- PostgreSQL.
- ChromaDB.
- React frontend.

Ollama may run directly on the host machine or in a separately configured container.

Docker Compose allows the project to be started and managed through a common local development workflow.

# 10. Testing Technology

## 10.1 Pytest

**Purpose:** Automated testing.

Pytest will validate the system at multiple levels.

| Test Category | What to Test |
|---|---|
| Unit tests | Engineering calculation functions |
| Schema tests | Pydantic validation |
| Graph tests | Multi-hop BOM traversal |
| Variant tests | Effectivity filtering |
| Adapter tests | Mock enterprise tool responses |
| RAG tests | Clause retrieval and citations |
| Agent tests | LangGraph node execution |
| Recovery tests | `fallback_parent_discovery` |
| HITL tests | Mandatory approval interruption |
| Integration tests | PostgreSQL, ChromaDB, FastAPI |
| End-to-end tests | Complete PCN analysis |

### Important evaluation scenarios

1. A component appears in multiple product variants.
2. A component exists several levels deep in the BOM.
3. A CAD replacement exceeds mounting tolerance.
4. A requirement has no directly linked test case.
5. A compliance document contains relevant evidence.
6. A revision conflict exists between records.
7. A graph relationship is deliberately missing.
8. An agent reaches the human approval checkpoint.

The evaluation dataset must include known expected results so that the agent's output can be measured objectively.

# 11. System Communication

The main communication flow is:

```text
React Frontend
      |
      v
FastAPI Backend
      |
      v
LangGraph Orchestrator
      |
      +-------------------------+
      |           |             |
      v           v             v
   Ollama      Mock Tools     RAG Pipeline
                  |
          +-------+-------+
          |       |       |
          v       v       v
     Teamcenter Designcenter Polarion
       Mock       Mock      Mock
          |
          v
    PostgreSQL
          |
          v
       NetworkX
          |
          v
 Engineering Validator
          |
          v
     HITL Approval
          |
          v
    Draft ECR Report
          |
          v
    React Dashboard
```

All integrations are implemented within the independently developed project.

No actual Siemens enterprise connection is assumed.

# 12. Development Environment Requirements

| Software | Minimum / Selection |
|---|---|
| Operating System | Windows / Linux |
| Python | 3.11+ |
| Node.js | 20+ |
| Docker | Docker Engine or Docker Desktop |
| Docker Compose | Compose support |
| Ollama | Local inference runtime |
| PostgreSQL | Dockerized database |
| ChromaDB | Dockerized or configured service |
| Git | Version control |
| IDE | VS Code or equivalent |

Hardware requirements depend on the selected LLM, quantization, context size, and concurrent workload.

A 20B model can require substantial memory. Verify that the available system RAM and GPU/CPU resources can support the chosen Ollama model configuration.

# 13. Dependency Management

Backend dependencies should be managed using a pinned Python dependency file.

The dependency groups should include:

**Backend and API**
- fastapi
- uvicorn
- pydantic

**Agent orchestration**
- langgraph
- langchain
- langchain-ollama

**Database**
- sqlalchemy
- psycopg

**Graph processing**
- networkx

**RAG**
- pymupdf
- rank-bm25
- sentence-transformers
- chromadb

**Testing**
- pytest
- pytest-asyncio
- httpx

These are proposed package selections. Exact versions and compatibility constraints should be validated and pinned in the implementation's dependency lock or requirements file.

Frontend dependencies should be managed separately through the Node.js package manager.

# 14. Technology Selection Rationale

| Requirement | Selected Technology | Reason |
|---|---|---|
| Agentic workflow | LangGraph | Cyclic execution and HITL |
| Local inference | Ollama | Local model deployment |
| Enterprise data | PostgreSQL | Structured persistent storage |
| Multi-hop traversal | NetworkX | Flexible graph algorithms |
| Engineering checks | Python + Pydantic | Deterministic validation |
| Semantic retrieval | BGE-M3 | Technical semantic search |
| Keyword retrieval | BM25 | Exact terminology matching |
| Vector storage | ChromaDB | Embedding retrieval |
| PDF extraction | PyMuPDF | Technical document processing |
| API services | FastAPI | Backend integration |
| Interactive UI | React | Dashboard development |
| Graph UI | React Flow | Engineering dependency visualization |
| Deployment | Docker Compose | Reproducible local setup |
| Testing | Pytest | Automated validation |

# 15. Alternatives Considered

The selected stack is intended for an independently developed prototype rather than a production Siemens deployment.

| Area | Selected | Alternative |
|---|---|---|
| Agent framework | LangGraph | LlamaIndex Workflows |
| Backend | FastAPI | Flask |
| Database | PostgreSQL | MySQL |
| Graph processing | NetworkX | Neo4j |
| Vector database | ChromaDB | FAISS / Qdrant |
| Embeddings | BGE-M3 | Other compatible embedding models |
| Frontend | React | Vue |
| Graph visualization | React Flow | Cytoscape.js |
| Local inference | Ollama | vLLM |
| Testing | Pytest | unittest |

### Why not use Neo4j initially?

The current dataset is synthetic and can be managed with PostgreSQL and NetworkX.

A dedicated graph database may be considered if future requirements demand larger-scale graph persistence and traversal.

### Why not use only RAG?

RAG retrieves relevant documents, but it does not guarantee complete BOM traversal, revision consistency, or correct engineering calculations.

The selected architecture combines retrieval with deterministic validation and structured graph analysis.

# 16. Security and Governance Considerations

The selected stack supports a local-first implementation.

Security responsibilities include:

- Keep engineering datasets within the approved local environment.
- Avoid uploading proprietary data to public LLM services.
- Use environment variables for credentials.
- Restrict access to approval operations.
- Log tool execution and workflow decisions.
- Validate adapter inputs and outputs.
- Preserve document revisions and evidence references.
- Prevent unauthorized state-changing operations.

The prototype should not expose database credentials or unrestricted administrative operations to the agent.

### Mandatory safety boundary

The agent can:

- Investigate engineering changes.
- Identify potentially affected components.
- Recommend validation activities.
- Retrieve compliance evidence.
- Generate draft ECR documentation.

The agent cannot:

- Certify engineering safety.
- Approve its own recommendations.
- Independently release production BOMs.
- Bypass authorized engineering review.

# 17. Performance and Evaluation Targets

The following targets are proposed project acceptance benchmarks.

They are not official Siemens performance statistics.

| Evaluation Metric | Target |
|---|---:|
| Impacted-item recall | ≥ 95% |
| Impact classification precision | ≥ 90% |
| Critical finding evidence coverage | 100% |
| Revision consistency checks | 100% |
| Unauthorized production releases | 0 |
| Manual baseline | Illustrative 16–24 hours |
| Agent-assisted analysis aspiration | Under 4 hours |

The final implementation must measure these metrics against a synthetic ground-truth evaluation dataset.

# 18. Implementation Priority

Build the system incrementally.

| Phase | Component | Priority |
|---|---|---|
| Phase 1 | Python project foundation | Mandatory |
| Phase 2 | PostgreSQL schema and synthetic data | Mandatory |
| Phase 3 | Teamcenter mock adapter and NetworkX graph | Mandatory |
| Phase 4 | Designcenter and Polarion mock adapters | Mandatory |
| Phase 5 | Deterministic engineering validator | Mandatory |
| Phase 6 | Compliance hybrid RAG | Mandatory |
| Phase 7 | LangGraph orchestration and recovery loop | Mandatory |
| Phase 8 | Human approval workflow | Mandatory |
| Phase 9 | FastAPI integration | Mandatory |
| Phase 10 | React and React Flow dashboard | Mandatory |
| Phase 11 | Evaluation and automated testing | Mandatory |
| Phase 12 | Production Siemens API integrations | Optional / Future |

# 19. Final Technology Decision

The recommended implementation stack is:

**Python + FastAPI + LangGraph + Ollama + PostgreSQL + NetworkX + Pydantic + PyMuPDF + BM25 + BGE-M3 + ChromaDB + React + React Flow + Docker + Pytest.**

This combination provides the capabilities needed to demonstrate an enterprise-style engineering change intelligence workflow without requiring access to proprietary Siemens platforms.

The core design principle is:

> Use AI for planning and reasoning, graph algorithms for dependency discovery, deterministic Python for engineering validation, RAG for evidence retrieval, and humans for final engineering approval.

The system must remain evidence-driven, traceable, and safe by design.

---

**End of TECH_STACK.md**