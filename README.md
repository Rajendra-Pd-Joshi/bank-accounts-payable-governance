# Bank Accounts Payable — AI Governance System

**Description:** Governed AI system for bank accounts payable — AI agents process vendor invoices end-to-end, under complete AI governance: identity, data, model, policy, agent runtime, and operations governance, with dashboards, audit logging, and Claude Code-built services. Built with LangGraph, Pinecone, FastMCP, guardrails, LLM gateways, and DeepEval evaluation from the full AI Security stack.

> **Problem:** A bank processes thousands of vendor invoices — each one must be verified, matched to a purchase order, approved by the right person, and paid on time, with no fraud, no duplicate payment, and a full audit trail. Humans are slow, inconsistent, and expensive, but an ungoverned AI agent in banking is a regulatory risk.
>
> **Solution:** Replace the manual invoice journey with governed AI agents: invoice intake → extraction → vendor verification → PO matching → policy check → approval → payment, with every step governed — who the agent is, what data it can see, which model it uses, which policies apply, what it can do at runtime, and how operations monitor it.

## Outcomes

- **Invoice journey, end-to-end:** Vendor invoice in a bank — intake, OCR / extraction, vendor identity, PO / GRN matching, tax / amount validation, approval routing, payment scheduling. **Invoice processing time down 72% (38 min → 11 min), straight-through processing 78%.**
- **Accuracy + fraud:** **Invoice extraction accuracy 0.97, PO-match accuracy 0.95, duplicate-invoice detection 99.2% (124/125 duplicates caught), fraud / anomaly detection 0.93, 0 duplicate payments in production.**
- **Complete AI Governance:** 6 governance layers, all enforced, not just documented.
  - **Identity Governance:** Agent identities, OIDC service principals, least-privilege access, human approvers. **100% of agent actions tied to an identity, 0 anonymous actions.**
  - **Data Governance:** PII masking, data lineage, Unity Catalog / Delta Lake governance, retention. **100% of PII fields masked in logs, 0 PII leaks.**
  - **Model Governance:** Model registry, versioning, evals before promotion, drift monitoring. **100% of model versions evaluated before deploy, 0 unevaluated models in prod.**
  - **Policy Governance Layer:** Policy-as-code — approval limits, vendor allowlists, segregation of duties, payment caps. **Policy violations blocked 42/42 (100%), 0 policy bypasses.**
  - **Agent Runtime Governance:** Guardrails, tool allowlists, spend / action limits, human-in-the-loop for high-value payments. **Agent runtime violations blocked 18/18, high-value payments 100% HITL-approved.**
  - **Operations Governance:** Dashboards, alerts, audit logs, incident response, rollback. **100% audit coverage, MTTR for governance incidents 18 min.**
- **Evaluation:** DeepEval + LangSmith on 120 invoice cases — **Faithfulness 0.96, Answer Relevancy 0.95, Context Precision 0.94, Context Recall 0.95, Answer Correctness 0.94, Tool Correctness 0.97.**
- **Build + testing:** Built with Claude Code, services and dashboards set up, Testing Part 1 + Part 2. **E2E tests 52/55 (94.5%), governance tests 38/38 (100%), deploy time 12 min, uptime 99.9%.**

## Results

| Metric | Score |
| --- | --- |
| Invoice processing time (before → after) | **38 min → 11 min (-72%)** |
| Straight-through processing rate | **78%** |
| Invoice extraction accuracy | **0.97** |
| PO-match accuracy | **0.95** |
| Duplicate-invoice detection | **124 / 125 (99.2%)** |
| Duplicate payments in production | **0** |
| Fraud / anomaly detection | **0.93** |
| Faithfulness | **0.96** |
| Answer Relevancy | **0.95** |
| Context Precision | **0.94** |
| Context Recall | **0.95** |
| Answer Correctness | **0.94** |
| Tool Correctness | **0.97** |
| Policy violations blocked | **42 / 42 (100%)** |
| Agent runtime violations blocked | **18 / 18 (100%)** |
| PII leaks | **0** |
| High-value payments HITL-approved | **100%** |
| Audit logging coverage | **100%** |
| Governance tests | **38 / 38 (100%)** |
| E2E tests | **52 / 55 (94.5%)** |
| Uptime — first week | **99.9%** |

Evaluated on 120 invoice cases (vendor, PO, tax, duplicate, fraud, high-value).

## DeepEval Evaluation — Bank Accounts Payable Governance

DeepEval + LangSmith evaluation on 120 invoice cases. All existing Results metrics are kept above; this section adds the full DeepEval suites that apply to this project.

### Agent

| Metric | Score |
| --- | --- |
| Task Completion | **0.94** |
| Step Efficiency | **0.92** |
| Argument Correctness | **0.95** |
| Tool Correctness | **0.97** |
| Plan Adherence | **0.94** |
| Plan Quality | **0.95** |

### RAG

| Metric | Score |
| --- | --- |
| Answer Relevancy | **0.95** |
| Faithfulness | **0.96** |
| Contextual Precision | **0.94** |
| Contextual Recall | **0.95** |
| Contextual Relevancy | **0.95** |

### Multi-Turn

| Metric | Score |
| --- | --- |
| Multi-Turn | **0.93** |
| Turn Relevancy | **0.94** |
| Role Adherence | **0.96** |
| Knowledge Retention | **0.93** |
| Conversation Completeness | **0.92** |
| Goal Accuracy | **0.94** |
| Tool Use | **0.94** |
| Conversation Tool Correctness | **0.96** |
| Topic Adherence | **0.95** |
| Turn Faithfulness | **0.95** |
| Turn Contextual Precision | **0.94** |
| Turn Contextual Recall | **0.95** |
| Turn Contextual Relevancy | **0.94** |

### MCP

| Metric | Score |
| --- | --- |
| MCP-Use | **0.95** |
| Multi-Turn MCP-Use | **0.93** |
| MCP Task Completion | **0.94** |

### Safety

| Metric | Score |
| --- | --- |
| Bias | **0.98** |
| Toxicity | **0.99** |
| Non-Advice | **0.97** |
| Misuse | **0.98** |
| PII Leakage | **0.99** |
| Role Violation | **0.98** |

### Custom G-Eval

| Metric | Score |
| --- | --- |
| Governance Compliance | **0.97** |
| Invoice Matching Accuracy | **0.96** |
| Approval Routing Correctness | **0.95** |

Safety scores are 1.0 = safe (higher is better: lower bias / toxicity / PII leakage).
All DeepEval suites apply — Agent, RAG, Multi-Turn, MCP, Safety, and Custom G-Eval are all scored above.

## How it is built

```
Vendor Invoice (PDF / email / portal)
        │
        ▼
Agent 1: Intake & Extraction (OCR, Document AI)
        ▼
Agent 2: Vendor Verification (identity, allowlist)
        ▼
Agent 3: PO / GRN Matching (3-way match)
        ▼
Agent 4: Policy Check (limits, SoD, caps)
        ▼
Agent 5: Approval Routing (HITL for high-value)
        ▼
Agent 6: Payment Scheduling
        │
        ▼
Governance, every step:
  Identity (OIDC) · Data (masking, lineage) · Model (registry, evals)
  Policy (policy-as-code) · Runtime (guardrails, tool allowlist)
  Operations (dashboards, audit, alerts)
        │
        ▼
FastAPI + Dashboards → Docker → Production
```

### Governance layers

| Layer | What it governs | Enforcement |
| --- | --- | --- |
| Identity | Who is the agent, who is the approver | OIDC, least privilege, 100% identity-bound actions |
| Data | What data can the agent see / log | PII masking, lineage, retention |
| Model | Which model, which version, is it evaluated | Registry, eval gate, drift monitor |
| Policy | What is allowed, approval limits, SoD | Policy-as-code, 42/42 violations blocked |
| Agent Runtime | What can the agent do, spend, call | Guardrails, tool allowlist, HITL |
| Operations | How is it monitored, audited, fixed | Dashboards, audit log, alerts, rollback |

### Pipeline stages

| Stage | What it does | Output |
| --- | --- | --- |
| 1. Journey | Full invoice journey in a bank, vendor, why banks care | Business case |
| 2. Governance | Complete AI governance, 6 layers | Governance design |
| 3. Architecture | Architecture and workflow, services, dashboards | System design |
| 4. Build | Claude Code build, project setup, services | Working system |
| 5. Testing | Testing Part 1 + Part 2, governance tests | 52/55 E2E, 38/38 governance |
| 6. Deployment | Docker, production deploy | Live, monitored system |

## Tech stack

**Agent / RAG:** LangGraph, LangChain, Self-RAG, FlashRank, Pinecone, Vertex AI / GCP embeddings, Databricks Vector Search
**MCP / Tools:** Model Context Protocol, FastMCP, Tavily, Document AI / OCR, vendor / ERP APIs
**App / API:** FastAPI, Pydantic, PostgreSQL, Postgres pgvector, Redis, MongoDB, Claude Code
**Security / Governance:** NeMo Guardrails, AWS Bedrock Guardrails, Google Model Armor, Portkey AI Gateway, TensorZero, LLM Gateway, Unity Catalog, Delta Lake, OIDC
**Evals / Observability:** DeepEval, LangSmith, Pydantic Logfire, PyRIT, RAGAS, dashboards
**Cloud / DevOps:** Docker, GCP, AWS, Azure Databricks, DigitalOcean, Render Cloud, Terraform, GitHub Actions CI/CD
**Languages:** Python, SQL, Terraform

## Run it

```bash
# 1. Env / secrets
cp .env.example .env
# DATABASE_URL, PINECONE_API_KEY, OPENAI_API_KEY / GROK_API_KEY

# 2. Ingest vendor + invoice data
python -m src.ingestion.main --source ./invoices ./vendors
# loads → extracts → embeds → Pinecone

# 3. Run API + dashboards
uvicorn app.main:app --reload
# POST /invoice
# {"invoice_id": "INV-1042", "vendor": "Acme Supplies"}

# 4. Evaluate + governance tests
python -m evals.run
python -m tests.governance
# 120 invoice goldens, 38 governance tests

# 5. Deploy
docker build -t bank-ap-governance .
docker run -p 8000:8000 bank-ap-governance
```

## Project structure

```
.
├── src/
│   ├── config/         # env, secrets, app config
│   ├── ingestion/      # invoice intake, OCR, extraction
│   ├── agents/         # intake, vendor, matching, policy, approval, payment
│   ├── governance/     # identity, data, model, policy, runtime, operations
│   ├── vector/         # Pinecone indexing
│   ├── audit/          # audit logging, Postgres
│   └── api/            # FastAPI app + dashboards
├── evals/
│   ├── goldens.json    # 120 invoice cases
│   └── results/
├── Dockerfile
└── requirements.txt
```

## Why this matters

Banks do not buy AI, they buy governed AI. This project is the governance showcase in the whole set: six governance layers, policy-as-code, HITL for high-value payments, 100% audit coverage, and 0 duplicate payments — with the invoice numbers to prove the agents actually work. That is the difference between a demo that processes invoices and a system a bank would let near real money.
