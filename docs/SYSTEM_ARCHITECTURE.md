# System Architecture

The **Engineering Change Impact & Compliance Analysis Agent** is built as a neuro-symbolic digital-thread orchestrator. It connects a LangGraph agent (LLM-based planner) to simulated Siemens enterprise tools (Teamcenter, Designcenter, Polarion, ERP) and a compliance knowledge base. The architecture ensures multi-hop variant-aware traversals, deterministic physics checks, hybrid semantic search, and human-in-the-loop governance. All data and logic are implemented with open-source stacks; **no actual Siemens systems are accessed** (Teamcenter/Polarion/Designcenter interactions are simulated). The diagram below shows the high-level flow:

```mermaid
flowchart LR
  subgraph Input
    A[Supplier PCN (HV-CON-001\u2192HV-CON-009)] 
  end
  subgraph Agent
    B[LangGraph Orchestrator<br/>(Impact Analysis Agent)]
  end
  subgraph Tools
    C[Teamcenter Adapter] 
    D[Designcenter Adapter]
    E[Polarion Adapter]
    F[Compliance RAG]
    G[Deterministic Validator]
  end
  subgraph Human & Output
    H[Human Approval Gate] 
    I[Draft ECR + Blast-Radius UI]
  end

  A --> |"Trigger analysis API"| B
  B --> |"GET/BOM, where-used"| C
  B --> |"GET/CAD properties"| D
  B --> |"GET/requirements & tests"| E
  B --> |"Search compliance docs"| F
  B --> |"Run physics checks"| G
  C --> H
  D --> H
  E --> H
  F --> H
  G --> H
  H --> |"on approval"| I
```

- **Input:** A supplier *Product Change Notification (PCN)* PDF is submitted (e.g. `mock_data/PCN-2026-015.pdf` replacing part `HV-CON-001` with `HV-CON-009`).  
- **Agent (LangGraph):** Orchestrates the multi-step impact analysis. It parses the PCN, plans tasks, calls various adapters, iterates if needed, and finally collates results into a draft Engineering Change Request (ECR). It never takes final action without human sign-off (`interrupt_before=["human_approval_gate"]`).  
- **Tools (Adapters):** Each adapter simulates a Siemens system: 
  - **Teamcenter Adapter:** Traverses the **BOM graph** (PostgreSQL + NetworkX) to find all affected assemblies, variants, and where-used links. Applies effectivity filters (dates, variant rules).  
  - **Designcenter Adapter:** Provides CAD envelope and mounting metadata. Used by the **Validator** to compute mechanical clashes, connector clearance, creepage distance, and thermal derating.  
  - **Polarion Adapter:** Retrieves requirements (e.g. ASIL/ISO electrical safety requirements) and linked test cases for changed components.  
  - **Compliance RAG:** Ingests synthetic ISO/IEC spec PDFs (via PyMuPDF), uses BM25 and BGE-M3 embeddings (ChromaDB) to retrieve relevant clauses (e.g. 800V creepage, IP ratings). Returns exact clause-level citations.  
  - **Deterministic Validator:** A Pydantic-based module applying engineering rules: compares 3D dimensions, checks mounting-pitch tolerances, computes creepage/clearance per ISO 6469-3 / IEC 60664-1 (using illustrative thresholds), verifies temperature/current derating curves, and flags any violation or change that exceeds design margins.  
- **Human Approval Gate:** All findings, risks, and draft actions are presented to engineers. The agent pauses (`interrupt_before`) until a reviewer approves or requests more work. Only with explicit approval does it finalize outputs.  
- **Output (Draft ECR):** On approval, the system generates the formal impact report, updated BOM summary, compliance evidence list, and a web-based “blast radius” visualization (React + React Flow) of affected parts. This is saved in the PLM system as a draft Engineering Change Request.

All components communicate via a **FastAPI** backend. The key data flow is:
1. **PCN Ingestion:** FastAPI endpoint (e.g. `/api/impacts`) accepts the PCN PDF.
2. **Agent Planning:** The Ollama-hosted LLM (e.g. `gpt-oss:20b`) receives a prompt to start analysis. LangGraph nodes manage the conversation context and tool calls.
3. **Data Retrieval:** Adapters query the **PostgreSQL** database (mock Teamcenter/Polarion/ERP data) and return structured JSON. The Compliance RAG uses **ChromaDB** (vector DB) and keyword search.
4. **Graph Model:** The agent constructs a NetworkX property graph for BOM traversal. Nodes represent parts, assemblies, variants, requirements, etc. Edges encode “contained-in”, “tested-by”, and variant effectivity relationships. Multi-hop graph algorithms (e.g. DFS/BFS) find all impacted items across subassemblies and product variants.
5. **Processing & Validation:** The agent invokes the deterministic validator on results (ensuring no clearance or rating violations). Any gap (e.g. missing requirement link) triggers LangGraph’s fallback logic (`fallback_parent_discovery`) to re-explore data from another angle.
6. **Iteration:** LangGraph’s cyclic loop (`agent_cycle`) can revisit previous steps if inconsistencies are found. It logs each tool call and intermediate conclusion for traceability.
7. **Human-in-the-loop:** Once the agent believes analysis is complete, it raises the `human_approval_gate`. The system halts agent execution and alerts a human user.
8. **Finalization:** After approval, LangGraph resumes, and the FastAPI service creates the draft ECR records (`/api/bom` etc) and serves the UI at `http://localhost:3000`.

Below is a sequence diagram illustrating a simplified analysis run:

```mermaid
sequenceDiagram
  participant Supplier as Supplier PCN
  participant API as FastAPI Backend
  participant Agent as LangGraph Agent
  participant TC as TeamcenterAdapter
  participant DC as DesignAdapter
  participant PA as PolarionAdapter
  participant RAG as ComplianceRAG
  participant Val as Validator
  participant Human as Engineer
  participant UI as React UI

  Supplier->>API: POST /api/impacts (PCN PDF)
  API->>Agent: start_analysis(HV-CON-001, HV-CON-009)
  Agent->>TC: get_where_used("HV-CON-001")
  TC-->>Agent: list of assemblies/variants
  Agent->>DC: get_assembly_metadata("INV-ASSY-001")
  DC-->>Agent: CAD dimensions & mounting data
  Agent->>PA: get_linked_requirements("HV-CON-001")
  PA-->>Agent: ["REQ-HV-014", "REQ-HV-015", ...]
  Agent->>PA: get_test_history("TEST-HV-021")
  PA-->>Agent: test results summary
  Agent->>RAG: search_compliance("800V creepage")
  RAG-->>Agent: clause 5.4 (creepage spec)
  Agent->>Val: run_checks(old=new_geometry)
  Val-->>Agent: {clearance_ok: true, creepage_ok: false}
  Agent->>Agent: fallback_parent_discovery()  # re-examine graph for missing data
  Agent->>Human: request_approval(report)
  Human-->>Agent: approved
  Agent->>UI: generate_draft_ECR(...)
  UI-->>Human: display blast-radius graph & report
```

## Major Components & Data Stores

- **Property Graph (PostgreSQL + NetworkX):** All enterprise data is stored in a relational DB (PostgreSQL). Core tables include **Parts**, **Assemblies**, **BOM_Links**, **Variants**, **Requirements**, **TestCases**, **SupplierNotices**, and **Inventory**. The Teamcenter adapter exports relevant subsets into a NetworkX graph for recursive traversal. Each node/edge has properties (e.g. `effectivity_dates`, `variant_filter`, `revision`). This hybrid model combines the query power of SQL (joins) with flexible graph algorithms.
- **Compliance Knowledge Base:** Technical requirements (e.g. creepage tables from ISO/IEC) are stored as PDF(s) in `mock_data/compliance/`. Using PyMuPDF, the system splits them into text chunks and indexes via BM25. BAAI/bge-m3 model creates embeddings for semantic search, stored in ChromaDB. The RAG service returns both the text snippet and the document reference (for citation).
- **FastAPI Backend:** Hosts the LangGraph agent, adapters, validation logic, and API endpoints. It exposes endpoints such as `/api/impacts` (trigger agent) and `/api/bom` (fetch affected items).
- **Agent (LangGraph):** Defines a directed graph of tasks (parse, find_products, analyze_cad, analyze_req, compliance_check, validation, summarization). Nodes can be revisited (cyclic) if new data appears. The special `fallback_parent_discovery` node handles gap analysis (e.g. if a subassembly’s parent was missed, it backtracks).
- **Frontend (React + React Flow):** After analysis, shows a visual “blast radius” graph of impacted parts/assemblies, linked reports, and approval status. It fetches data from `/api/bom` and `/api/impacts/status`.

## LangGraph Workflow & State

LangGraph manages the agent’s reasoning loop with explicit states. Key aspects:

- **Cyclic Reasoning:** The workflow graph allows loops. For example, after initial BOM traversal, if the **Validator** finds a spacing violation, the agent can return to the CAD analysis step to reassess assumptions or call the **fallback** node to search additional BOM nodes that might affect clearance.
- **Fallback Node:** The `fallback_parent_discovery` state is triggered when an expected relationship is missing. For example, if a requirement is linked to `HV-CON-001` but no direct test case is found, the agent may query for related parent assemblies or higher-level requirements to bridge the gap.
- **Interrupt (Human-in-the-Loop):** The workflow includes a terminal interrupt state named `"human_approval_gate"`. Using `interrupt_before`, the agent stops here and waits for external input. This ensures no autonomous release of changes. The agent’s state and evidence remain auditable in logs/DB until approval.
- **State Persistence:** LangGraph persists its current state and memory (evidence list, partial results) in PostgreSQL, so if the system restarts or the agent is paused, it can resume without losing context.
- **Tool Invocation:** Each LangGraph node that calls a tool (e.g. `get_where_used`, `search_compliance`) is defined via LangGraph’s tool abstraction. The backend wraps each external call (to adapters or RAG) in a function. All tool inputs/outputs are logged.

## Key Design Decisions & Trade-offs

- **Neuro-Symbolic vs. RAG Alone:** A pure RAG approach (GPT-4 over documents) would lack guaranteed accuracy in multi-step BOM traversals and deterministic checks. By contrast, this architecture uses LLM planning (LangGraph) to drive **symbolic tools** (SQL/NetworkX, Pydantic) for critical tasks. The LLM is never asked to hallucinate final answers; it selects which tools to call and how to interpret their outputs.
- **Property Graph for Variants:** We chose a relational DB + NetworkX hybrid instead of a specialized graph database. This is sufficient for our synthetic dataset and leverages SQL for complex queries. In a scaled enterprise, a true graph DB (e.g. Neo4j) could replace or augment this layer.
- **Local LLM (Ollama):** We use an open-source model (e.g. GPT-OSS 20B via Ollama) entirely offline. This avoids cloud API latency and data egress. The trade-off is computational cost, but for a dedicated engineering workstation, it is acceptable.
- **Compliance Data Handling:** Since official standards text is copyrighted, we use **illustrative** PDFs with simplified content. The system’s RAG pipeline is agnostic to the content source; it demonstrates clause-level retrieval without redistributing actual ISO text. All numeric thresholds used in validation are either from open references or labeled synthetic.
- **Fallback Overhead:** Allowing fallback and loops increases complexity but is crucial for coverage. In testing, we deliberately include missing links to ensure the agent triggers `fallback_parent_discovery`. In production, these loops help maintain accuracy (e.g. catching deep BOM edges).
- **Mandatory Approval:** Architecturally enforced. Even if the agent finds no issues, it still stops for human confirmation. This meets compliance requirements and prevents unauthorized automation beyond analysis.
- **Scalability:** The prototype uses single-node Postgres and ChromaDB. For larger data, these could be clustered. LangGraph allows multiple agents in parallel (e.g. per product program). The main bottleneck is LLM inference time, which can be mitigated by prompt optimization or smaller specialized models.

## Deployment Topology

The system runs via **Docker Compose** in a local development environment:

- **Containers:**
  - `backend`: FastAPI service hosting the agent, adapters, validators, and DB interface (Python 3.11).
  - `postgres`: PostgreSQL for enterprise data (BOMs, parts, requirements, etc).
  - `chromadb`: Chroma vector store for compliance embeddings.
  - `frontend`: React app (Node.js 20).
  - `ollama/model`: (Not always containerized) Ollama LLM engine serving `gpt-oss:20b`.
- **Networking:** Internal Docker network connects backend, DB, and vector store. The front-end (port 3000) communicates with backend API (port 8000). No external internet calls are made at runtime.
- **Seed Data:** On startup, `docker-compose up` followed by `docker-compose exec backend python backend/scripts/seed_all.py` populates the DB with our synthetic EV inverter data (BOMs, CAD metrics, requirements, test records, inventory).
- **Service Ports:**
  - FastAPI: `localhost:8000` (APIs: `/api/impacts`, `/api/bom`, etc).
  - React UI: `localhost:3000`.
- **Environment Variables:** Credentials for DB and Chroma are defined in `docker/docker-compose.yml`. (All credentials are for local demo only.)

The sequence of actions after deployment is:
1. **Start Docker Stack:** `docker-compose up -d`.
2. **Seed Data:** `docker-compose exec backend python backend/scripts/seed_all.py`.
3. **Launch LLM:** `ollama model pull gpt-oss:20b` and `ollama serve`.
4. **Run Services:** Backend auto-serves on port 8000; front-end dev server on 3000.
5. **Test PCN:** Upload `mock_data/PCN-2026-015.pdf` via the UI or a REST client. Observe the agent cycle, then review the output on the frontend.

## Security, Trust & Audit

- **Local Data Privacy:** No cloud services or external APIs. All AI inference and data storage occur within the Docker network or on the local machine.  
- **Role-Based Access:** (Planned) The API can enforce JWT or basic auth. By default, the seed data scripts create a demo user. In an enterprise, only authorized engineers would trigger analyses.  
- **Audit Logging:** Every tool call, agent decision, and user action is logged with timestamps in PostgreSQL. For example, the `AgentLog` table records tool inputs/outputs, and `ChangeRequestLog` tracks approvals. This meets traceability requirements.  
- **Encryption:** The prototype does not include encryption, but an enterprise deployment would use TLS and database encryption-at-rest.  
- **Failure Modes:** Timeouts or errors in adapters are caught and reported. For instance, if a Teamcenter query fails, the agent logs an error and stops, rather than guessing. The fallback loops ensure the agent does not silently ignore missing data.  

## Extensions & Trade-offs

- **Distributed Agents:** In future, separate LangGraph agents could run per department (e.g. mechanical vs electrical), coordinating through shared state.  
- **Graph Database:** For large-scale PLM data, a graph DB (Neo4j, JanusGraph) might replace PostgreSQL for faster multi-hop queries.  
- **Advanced RAG:** Using a more powerful LLM (e.g. GPT-4 with a paid API) could improve the clause-matching in compliance, but adds latency and cost. For now, BM25 + BGE-M3 is a balanced approach.  
- **Integration Hooks:** The current FastAPI could be extended to push approved ECRs back into a real PLM system via its API. This is out of scope for the demonstration.  

## Safety Boundary

**Important:** The agent **only prepares drafts** and recommendations. It **cannot** automatically update production BOMs, release official parts, or certify safety. The explicit design ensures:
- **Agent Awareness:** LangGraph is programmed to state uncertainties and explicitly identify where human judgment is needed.
- **Mandatory HITL:** Under no circumstances does the agent proceed past the approval gate. Even successful findings require manual sign-off.
- **No Compliance Claims:** Though we verify against illustrative thresholds (e.g. *“creepage distance for 800V > 10mm”*), these are examples. Users must consult the real ISO/IEC standards for final compliance decisions.

All data (e.g. `HV-CON-001`) is synthetic. Metrics like **“manual analysis: 16–24h vs agent: <4h”** are illustrative performance targets, not actual Siemens customer figures. The focus is on demonstrating the **capabilities** of the architecture—robust graph traversal, deterministic checks, and hybrid LLM orchestration—within an enterprise governance framework.

