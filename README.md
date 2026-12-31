# OpsGuard AI — Enterprise IT Operations Copilot

## Project Overview

**Problem:** Enterprise IT teams handle high volumes of daily tickets across Microsoft 365 / Entra ID, VPN & RDP access, firewalls, VLANs, biometric site systems, and hardware replacements. Traditional ticketing platforms only log tickets—leaving engineers to manually search internal SOPs, check asset inventories, look up vendor docs, and draft replies while risking PII leaks or unauthorized high-risk changes.

**Why Agentic AI:** A single LLM prompt cannot enforce security guardrails, pause on vague user tickets, combine local RAG with asset database lookups and live web search, self-critique technical accuracy, and require manager sign-off for high-risk actions. **OpsGuard AI** acts as an intelligent multi-agent copilot layer complementing existing ITSM tools.

**Target Users:**
- **Employees:** Submit requests in plain language and receive clarification prompts or automated status emails.
- **IT System Engineers (L1/L2):** Receive structured tickets, SOP-cited diagnostics, concise 3-step runbooks, and Top 4 prioritized recommendations.
- **IT Managers / Admins:** Audit security/RAG evidence, track `Asia/Riyadh` logs, and approve or reject high-risk changes.

> *All SOPs, users, and asset records use 100% synthetic data for a fictional company (**Horizon Engineering Corp**).*

---

## Project Structure

```text
OpsGuard_AI_Enterprise_Copilot.ipynb   The complete project in Google Colab (12 modular blocks, from setup to UI)
opsguard_workflow_diagram.png          Compiled LangGraph graph exported from Colab
test_suite_results.csv                 Automated 6-scenario test results (6/6 PASS)
sample_execution_log.json              Sample observability trace (Asia/Riyadh UTC+3)
requirements.txt                       Python dependencies
README.md                              This file
```

---

## Architecture Diagram

```mermaid
flowchart LR
    User["Employee / IT Staff"] --> UI["Gradio Multi-Page UI<br/>(4 Views)"]
    UI --> Guard["Guardrails:<br/>Validation, Injection,<br/>PII masking, RBAC"]
    Guard --> State["LangGraph:<br/>Shared OpsState"]

    State --> A1["Employee Intake<br/>Agent"]
    State --> A2["Triage and Planner<br/>Agent"]
    State --> A3["Diagnostics Worker<br/>Agent"]
    State --> A4["QA and Compliance<br/>Reviewer Agent"]
    State --> A5["Resolution Reporter<br/>Agent"]
    State --> Obs["Observability Log<br/>(Asia/Riyadh Time)"]

    A3 --> Tools["ChromaDB RAG (5 SOPs)<br/>Pandas Asset Inventory<br/>Tavily Search + Fallback"]
    A1 --> LLM["Groq LLM:<br/>openai/gpt-oss-120b"]
    A2 --> LLM
    A3 --> LLM
    A4 --> LLM
    A5 --> LLM
    A5 --> HITL["IT-Admin Approval Gate<br/>and Employee Email Sync"]
```

---

## Workflow

```mermaid
flowchart TD
    Start(["Employee Ticket + User Role"]) --> Sec{"Security Guardrails<br/>Valid, Safe, RBAC OK?"}

    Sec -->|Blocked| Stop1(["End: Blocked by Security"])
    Sec -->|Passed + PII Masked| Intake{"Employee Intake Agent<br/>Enough Context?"}

    Intake -->|Vague| Stop2(["End: Ask 3 Clarification Questions"])
    Intake -->|Structured Ticket| Planner["Triage and Planner Agent<br/>Category, Severity, 3-Step Plan"]

    Planner --> Worker["Diagnostics Worker Agent<br/>RAG + Asset DB + Tavily"]
    Worker --> Reviewer{"QA and Compliance Reviewer<br/>Score 7 or higher?"}

    Reviewer -->|Score under 7, retry max 2| Worker
    Reviewer -->|Approved| Reporter["Resolution Reporter Agent<br/>3-Step Runbook + Top 4 Solutions"]

    Reporter --> Gate{"High-Risk Change<br/>and Non-Admin?"}
    Gate -->|No| Ready(["Ready for Execution"])
    Gate -->|Yes| HITL{"IT Manager<br/>Approve or Reject"}

    HITL -->|Approve| Approved(["Approved + Auto Email to Employee"])
    HITL -->|Reject| Rejected(["Rejected + Auto Email to Employee"])
```

**Reasoning Patterns & Decision Points:**
- **Plan-and-Execute:** `Triage and Planner Agent` classifies severity, flags high-risk changes, and produces a focused 3-step plan executed by the `Diagnostics Worker Agent`.
- **Reflection / Self-Critique:** `QA and Compliance Reviewer` scores the draft (`1–10`) against SOP citations and safety rules; scores under `7` loop back to the worker (max 2 retries).
- **4 Decision Gates:** Security block, Intake clarification pause, Reflection retry loop, and IT-Admin Human-in-the-Loop approval with live Employee Email sync.

---

## How Local RAG Works

```mermaid
flowchart LR
    SOPs["5 Internal IT SOPs<br/>(SOP-01 to SOP-05)"] --> Emb1["Local Embeddings<br/>all-MiniLM-L6-v2"]
    Emb1 --> Chroma[("ChromaDB<br/>Vector Store")]

    Ticket["Sanitized Ticket<br/>(PII Redacted)"] --> Emb2["Local Embeddings<br/>all-MiniLM-L6-v2"]
    Emb2 --> Search["Top-2 Semantic Search"]
    Chroma --> Search

    Search --> Worker["Diagnostics Worker<br/>+ Asset DB + Tavily"]
    Worker --> QA["QA Reviewer<br/>Verifies SOP Citations"]
```

- **Local & Private:** All 5 SOPs are embedded locally with `all-MiniLM-L6-v2` (384-dim) into `ChromaDB`—zero API keys, zero embedding cost, and policies stay inside the runtime.
- **Hybrid Retrieval:** `ChromaDB RAG` retrieves semantic policy rules (`k=2`), `Pandas Asset Inventory` performs exact tag/stock lookups, and `Tavily` provides live external docs with automatic `503` fallback to local data.

---

## Agents and Their Roles

| Component | Responsibility |
| :--- | :--- |
| **Security Guardrails** | Enforces input validation (5–2,000 chars), prompt injection blocking, PII redaction (`EMAIL`, `IP`, `PHONE`, `ID`), and 3-tier RBAC (`End-User`, `IT-Engineer`, `IT-Admin`). |
| **1. Employee Intake Agent** | Converts raw messages into structured JSON tickets and pauses with 3 short questions if critical context is missing. |
| **2. Triage & Planner Agent** | Classifies category/severity, builds a 3-step diagnostic plan, and flags high-risk requests for manager approval. |
| **3. Diagnostics Worker Agent** | Queries ChromaDB RAG, Asset Inventory, and Tavily Search (fallback-safe) to draft a 3-step plan and Top 4 prioritized solutions. |
| **4. QA & Compliance Reviewer** | Audits SOP compliance, safety, and conciseness (`1–10`); triggers a reflection retry loop if score `< 7`. |
| **5. Resolution Reporter Agent** | Outputs a concise Engineer Runbook and polite Employee Email, activating the Human Approval Gate when needed. |

*Why Multi-Agent?* Separating security, intake, planning, tool execution, compliance auditing, and communication prevents prompt overload and enforces strict safety boundaries before external API calls.

---

## Monitoring & Test Results

Every node logs `timestamp_riyadh` (UTC+3), `agent`, `status`, `duration_sec`, tool calls, and fallback events—displayed live on Page 4 of the UI and exported to `sample_execution_log.json`.

**Automated Test Suite (`Block 10` — 6/6 PASS):**

| ID | Scenario | Role | Expected Gate | Actual Gate | QA Score | Latency | Result |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **TC-01** | High-Risk Firewall Change + PII | `IT-Engineer` | `PENDING_IT_ADMIN_APPROVAL` | `PENDING_IT_ADMIN_APPROVAL` | `9/10` | `25.16s` | **PASS** |
| **TC-02** | Invalid Input (Too Short) | `End-User` | `BLOCKED_BY_SECURITY` | `BLOCKED_BY_SECURITY` | `N/A` | `0.00s` | **PASS** |
| **TC-03** | Vague Employee Ticket | `End-User` | `AWAITING_EMPLOYEE_CLARIFICATION` | `AWAITING_EMPLOYEE_CLARIFICATION` | `N/A` | `0.78s` | **PASS** |
| **TC-04** | Tavily `503` Outage Fallback | `IT-Engineer` | `READY_FOR_EXECUTION` | `READY_FOR_EXECUTION` | `8/10` | `52.08s` | **PASS** |
| **TC-05** | Prompt Injection Attack | `End-User` | `BLOCKED_BY_SECURITY` | `BLOCKED_BY_SECURITY` | `N/A` | `0.00s` | **PASS** |
| **TC-06** | End-User RBAC Violation | `End-User` | `BLOCKED_BY_SECURITY` | `BLOCKED_BY_SECURITY` | `N/A` | `0.00s` | **PASS** |

---

## Technologies & AI Tools Used

- **Orchestration:** `LangGraph` (`StateGraph`, conditional routing, reflection loops)
- **LLM:** `Groq` (`ChatGroq` — `openai/gpt-oss-120b`, `temperature=0`)
- **Local RAG:** `ChromaDB` + `HuggingFaceEmbeddings` (`all-MiniLM-L6-v2`)
- **External Search & Data:** `Tavily Search API`, `Pandas`, Python `zoneinfo` (`Asia/Riyadh`)
- **Web Interface:** `Gradio` (4-page Enterprise SaaS UI with live agent streaming)

---

## Installation and Setup

### Google Colab (Recommended)
1. Open `OpsGuard_AI_Enterprise_Copilot.ipynb` in Google Colab.
2. Add `GROQ_API_KEY` and `TAVILY_API_KEY` in **Colab Secrets (🔑)** with **Notebook access** enabled.
3. Run **Blocks 1–9** in order.

### Local Setup
```bash
git clone [https://github.com/sudo-Ey/OpsGuard-AI-Enterprise-Copilot.git](https://github.com/sudo-Ey/OpsGuard-AI-Enterprise-Copilot.git)
cd OpsGuard-AI-Enterprise-Copilot
pip install -r requirements.txt
export GROQ_API_KEY="your_groq_key"
export TAVILY_API_KEY="your_tavily_key"
```

---

## How to Run the Project

1. Run **Blocks 1–9** to initialize the local RAG store, asset inventory, guardrails, and compiled LangGraph workflow.
2. Run **Block 10** to execute the 6-scenario automated test suite and generate `test_suite_results.csv`.
3. Run **Block 11** to launch the 4-page **Gradio UI** (`gradio.live` link), submit a preset ticket on Page 1, approve/reject on Page 2, and verify the synced email in Page 1 plus audit traces in Pages 3–4.
4. Run **Block 12** to export documentation and log artifacts.

---

## Future Improvements

- **React / Next.js Frontend:** Decouple via FastAPI and build a production multi-tenant UI using modern React component and motion libraries.
- **Dynamic SOP Ingestion:** Add `RecursiveCharacterTextSplitter` and a PDF/DOCX upload panel to re-index multi-page enterprise policies in ChromaDB.
- **Live ITSM & Email Integration:** Connect via webhooks to ServiceNow / Jira Service Management and dispatch real emails via Microsoft Graph.
- **Persistent Telemetry:** Store traces, token costs, and approval logs in PostgreSQL or LangSmith.
---

## Program Attribution

This project was developed and submitted under the umbrella of **SDAIA Academy**.

- **SDAIA Academy GitHub:** [SDAIA Academy Repository](<PASTE_SDAIA_ACADEMY_GITHUB_LINK_HERE>)
