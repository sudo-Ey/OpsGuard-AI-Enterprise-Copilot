# OpsGuard AI — Autonomous Enterprise IT Operations & Infrastructure Copilot

## 1. Project Overview
### Problem Definition
Enterprise IT and infrastructure teams in large engineering organizations handle high daily volumes of operational tickets spanning Microsoft 365 / Entra ID lifecycle requests, VPN/RDP connectivity issues, firewall and VLAN policies, biometric/CCTV site systems, and hardware asset replacements. Traditional ticketing platforms act only as passive **Systems of Record**—leaving engineers to manually cross-check internal Standard Operating Procedures (SOPs), inspect IT asset inventories, search vendor documentation, and draft compliant replies while risking data leaks or unauthorized high-risk changes.

### Why Agentic AI?
A single monolithic LLM prompt cannot reliably enforce security policies, validate incomplete user tickets, query heterogeneous internal and external data sources, self-critique technical accuracy, and pause for human manager approval. **OpsGuard AI** solves this by functioning as an intelligent **AI Copilot layer** built with **5 specialized LangGraph agents** and a **4-layer security guardrail gate**, reducing triage time from minutes to seconds while enforcing enterprise governance.

### Target Users
- **Employees (End-Users):** Submit issues in plain language and receive smart clarification prompts or clear, jargon-free status updates.
- **IT System Engineers (L1/L2):** Receive structured tickets, SOP-cited diagnostics, live asset inventory matches, and ready-to-execute technical runbooks.
- **IT Managers / Admins:** Audit security events and approve or reject high-risk infrastructure changes through an interactive Human-in-the-Loop gate.

> *Note: All SOPs, employee names, and IT asset inventory records in this repository use 100% synthetic data for a fictional company (**Horizon Engineering Corp**).*

---

## 2. Project Structure
```text
OpsGuard-AI-Enterprise-Copilot/
├── OpsGuard_AI_Enterprise_Copilot.ipynb   # Main Google Colab notebook (12 structured blocks)
├── opsguard_workflow_diagram.png          # Auto-generated LangGraph workflow graph
├── test_suite_results.csv                 # Automated 6-scenario test results
├── sample_execution_log.json              # Sample Asia/Riyadh observability trace
├── requirements.txt                       # Python dependencies
└── README.md                              # Project documentation
```

---

## 3. Architecture Diagram
```mermaid
flowchart TB
    UI[Gradio + HTML Interactive Enterprise Portal] --> SEC

    subgraph Security["0. Security & Guardrails Layer"]
        SEC[Input Validation + Prompt Injection Detection + PII Masking + RBAC]
    end

    subgraph Orchestration["LangGraph Multi-Agent Orchestrator (OpsState)"]
        A1[1. Employee Intake Agent]
        A2[2. Triage & Planner Agent<br/>Plan-and-Execute]
        A3[3. Diagnostics Worker Agent]
        A4[4. QA & Compliance Reviewer<br/>Reflection / Self-Critique]
        A5[5. Resolution Reporter Agent]
    end

    subgraph Tools["Hybrid Knowledge & Tools Layer"]
        T1[(ChromaDB Local RAG<br/>5 Internal IT SOPs)]
        T2[(Pandas Asset Inventory<br/>10 Synthetic IT Assets)]
        T3((Tavily Live Web Search<br/>with Graceful Fallback))
    end

    subgraph Governance["Governance & Observability"]
        HITL[Human-in-the-Loop Approval Gate]
        OBS[Asia/Riyadh Execution Logger & Latency Metrics]
    end

    SEC -->|Passed| A1
    A1 -->|Complete| A2
    A2 --> A3
    A3 <--> T1
    A3 <--> T2
    A3 <--> T3
    A3 --> A4
    A4 -->|Score < 7 & Retries <= 2| A3
    A4 -->|Score >= 7| A5
    A5 --> HITL
    Orchestration --> OBS
```

---

## 4. Workflow Diagram & Explanation
```mermaid
stateDiagram-v2
    [*] --> SecurityGate
    SecurityGate --> [*] : Blocked (Invalid / Prompt Injection / RBAC)
    SecurityGate --> IntakeAgent : Sanitized & Safe

    IntakeAgent --> [*] : Vague Input (Ask Clarification Questions)
    IntakeAgent --> PlannerAgent : Structured Ticket Ready

    PlannerAgent --> WorkerAgent : Plan + Severity + Approval Flag
    WorkerAgent --> ReviewerAgent : Draft Resolution + Evidence

    ReviewerAgent --> WorkerAgent : Score < 7 (Reflection Retry Loop, Max 2)
    ReviewerAgent --> ReporterAgent : Score >= 7 (Approved)

    ReporterAgent --> [*] : Engineer Runbook + Employee Reply + Approval Gate
```

### Decision Points & Reasoning Patterns
1. **Decision Point 1 (Security Gate):** Blocks empty/oversized inputs, prompt injection attacks, or RBAC violations before any LLM or web tool call executes.
2. **Decision Point 2 (Intake Clarification Gate):** Detects vague employee messages and requests structured details instead of wasting compute and engineer time.
3. **Decision Point 3 (Reflection / Retry Loop):** Combines **Plan-and-Execute** (`Planner -> Worker`) with **Reflection / Self-Critique** (`Reviewer -> Worker`) to automatically revise resolutions scoring below `7/10`.

---

## 5. Agents and Their Roles
| Component | Role & Responsibility |
| :--- | :--- |
| **0. Security Guardrails Node** | Enforces Input Validation, Prompt Injection detection, PII Masking (`EMAIL`, `IP`, `PHONE`, `ID`), and RBAC policy checks prior to external API calls. |
| **1. Employee Intake Agent** | Converts raw employee descriptions into structured JSON tickets and pauses for clarification when critical context is missing. |
| **2. Triage & Planner Agent** | Classifies category and severity, generates a step-by-step diagnostic plan (**Plan-and-Execute**), and flags high-risk actions requiring IT Manager approval. |
| **3. Diagnostics Worker Agent** | Executes the diagnostic plan across 3 tools (ChromaDB RAG, local Asset Inventory, and Tavily Web Search) with fault-tolerant fallback handling. |
| **4. QA & Compliance Reviewer** | Audits draft resolutions against internal SOPs and security rules, assigns a `1–10` quality score, and triggers a **Reflection Loop** if below threshold. |
| **5. Resolution Reporter Agent** | Generates dual role-tailored outputs—a technical **Engineer Runbook** and a polite **Employee Reply**—and activates the **Human Approval Gate** when required. |

*Why Multi-Agent?* Separating intake, planning, tool execution, compliance auditing, and executive communication prevents prompt bloat, enables independent quality verification via reflection, and enforces strict security boundaries between untrusted inputs and sensitive enterprise actions.

---

## 6. Technologies & AI Tools Used
- **Orchestration:** `LangGraph` (`StateGraph`, conditional routing, cyclic reflection loops)
- **LLM Inference:** `Groq` (`ChatGroq` via `langchain-groq`)
- **Local RAG & Embeddings:** `ChromaDB` + `HuggingFaceEmbeddings` (`all-MiniLM-L6-v2`)
- **External Web Search:** `Tavily Search API` (`tavily-python`)
- **Structured Data & Monitoring:** `Pandas`, Python `zoneinfo` (`Asia/Riyadh` UTC+3)
- **Interactive Web Interface:** `Gradio` + custom inline `HTML/CSS`

---

## 7. Installation and Setup Instructions
### Option A — Google Colab (Recommended)
1. Open `OpsGuard_AI_Enterprise_Copilot.ipynb` in Google Colab.
2. Open the **Secrets (🔑)** panel in Colab and add the following free-tier API keys with **Notebook access** enabled:
   - `GROQ_API_KEY`
   - `TAVILY_API_KEY`
3. Run Blocks **1 through 12** in sequence.

### Option B — Local Python Environment
```bash
git clone https://github.com/<YOUR-USERNAME>/OpsGuard-AI-Enterprise-Copilot.git
cd OpsGuard-AI-Enterprise-Copilot
pip install -r requirements.txt
export GROQ_API_KEY="your_groq_key"
export TAVILY_API_KEY="your_tavily_key"
```

---

## 8. How to Run the Project
1. Execute **Blocks 1–9** to initialize the local RAG database, synthetic IT asset inventory, security guardrails, and compiled LangGraph workflow.
2. Execute **Block 10** to run the automated 6-scenario test suite covering:
   - Normal high-risk ticket with PII masking & Human Approval trigger
   - Invalid/short input rejection
   - Vague ticket clarification pause
   - Simulated Tavily API failure (`503`) with graceful fallback to local RAG & Asset DB
   - Prompt injection attack blocking
   - End-User RBAC violation blocking
3. Execute **Block 11** to launch the interactive **Gradio Enterprise UI** (accessible via the generated public `gradio.live` URL) featuring one-click demo presets, Employee & Engineer tabs, interactive Human-in-the-Loop Approve/Reject controls, and live observability logs.

---

## 9. Future Improvements
- **Live Ticketing & ITSM Integration:** Connect directly via REST webhooks to ServiceNow, Jira Service Management, or ManageEngine ServiceDesk Plus.
- **Persistent Audit Database:** Store ticket traces, approval decisions, and cost/token metrics in PostgreSQL or LangSmith for enterprise compliance reporting.
- **Automated Safe Remediation Tools:** Integrate read-only Microsoft Graph API / Entra ID checks and approved PowerShell/Ansible playbooks behind the IT-Admin approval gate.
- **Dynamic SOP Ingestion UI:** Allow IT managers to upload updated PDF/DOCX SOP documents directly through the portal to re-index ChromaDB automatically.
