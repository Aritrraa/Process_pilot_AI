# ProcessPilot AI — Enterprise Knowledge & Operations Copilot

**Enterprise AI knowledge platform with hybrid RAG, multi-agent orchestration, RBAC/ABAC security, and a SQL-backed knowledge graph.**

[Live Frontend (Vercel)](https://process-pilot-ai-lac.vercel.app) · [GitHub Repository](https://github.com/Aritrraa/Process_pilot_AI)

---

## Problem Statement

Enterprise teams scatter operational context across PDFs, DOCX specifications, meeting transcripts, incident tickets, and organizational directories. Standard single-pass RAG chatbots cannot enforce department-level data boundaries, correlate tickets with reporting structures, or convert meeting action items into tracked tasks.

---

## Feature Implementation Status

| Capability | Status | Evidence |
| :--- | :--- | :--- |
| **Multi-Agent Orchestration (`CEOAgent` + 6 Agents)** | `IMPLEMENTED AND VERIFIED` | `backend/app/agents/ceo_agent.py` + `memory_agent.py`, `search_agent.py`, `incident_agent.py`, `graph_agent.py`, `comparison_agent.py`, `sop_agent.py` |
| **RBAC & ABAC Access Control** | `IMPLEMENTED AND VERIFIED` | `backend/app/abac.py`, `backend/tests/test_abac_policies.py`, `test_auth_api.py` |
| **Hybrid Vector + BM25 Retrieval** | `IMPLEMENTED AND VERIFIED` | `backend/app/vectorstore.py`, `backend/app/ingestion.py`, `test_ingestion.py` |
| **SQL-Backed Knowledge Graph** | `IMPLEMENTED AND VERIFIED` | `backend/app/knowledge_graph.py`, `backend/app/routes/knowledge_graph_routes.py`, `test_knowledge_graph.py` |
| **Unified Multi-Provider `LLMClient` + Circuit Breaker** | `IMPLEMENTED AND VERIFIED` | `backend/app/llm_client.py`, `test_llm_client.py`, `test_groq_fallback.py` |
| **PII Redaction & Fernet Key Encryption** | `IMPLEMENTED AND VERIFIED` | `backend/app/pii_redactor.py`, `backend/app/crypto.py`, `test_session_credentials.py` |
| **Kanban Task Operations & Meeting Intelligence** | `IMPLEMENTED BUT NOT FULLY VERIFIED` | `backend/app/routes/tasks.py`, `meetings.py`, `frontend/src/` (React UI not built/e2e-tested in this audit) |
| **Real-Time WebSocket Notifications (`/api/v1/ws/{user_id}`)** | `IMPLEMENTED BUT NOT FULLY VERIFIED` | `backend/app/routes/ws.py` (no live WebSocket load test verified) |
| **Live Render Backend Hosting** | `IMPLEMENTED BUT NOT FULLY VERIFIED` *(AVAILABILITY UNVERIFIED)* | `frontend/.env` points to `https://process-pilot-ai.onrender.com/api/v1`; `/health` and `/api/v1` timed out (`HTTP 000`) within 15s during audit |
| **Unattended Autonomous Execution Loops** | `PLANNED / NOT IMPLEMENTED` | Task creation suspends at an explicit human-in-the-loop confirmation (`yes`/`approve`) with a 10-turn loop cap (`ceo_agent.py` lines 250–378) |

---

## System Architecture

```mermaid
flowchart LR
    U[React 19 Frontend\nVite + TanStack Query] -->|REST + WebSockets| API[FastAPI API\n/api/v1 + JWT + ABAC]
    API --> CEO[CEOAgent Orchestrator\nmax 10 turns + HITL gate]
    CEO --> Mem[MemoryAgent]
    CEO --> Search[SearchAgent]
    CEO --> Inc[IncidentAgent]
    CEO --> Graph[GraphAgent]
    CEO --> Cmp[ComparisonAgent]
    CEO --> SOP[SOPAgent]
    Search --> Vec[(Vector Store\npgvector / ChromaDB / BM25)]
    Graph --> KG[(Knowledge Graph\nkg_nodes / kg_edges)]
    Inc --> DB[(PostgreSQL / SQLite\nSQLAlchemy + Alembic)]
    Mem --> DB
    CEO --> LLM[LLMClient\nGemini / OpenAI / Groq / Sim]
    LLM --> API
    API --> U
```

---

## Technology Stack

- **Backend (`backend/requirements.txt`):** Python 3.11+, FastAPI `0.110.0`, Uvicorn `0.28.0`, SQLAlchemy `2.0.28` (async), Alembic `1.18.4`, Pydantic `2.6.4`, `pydantic-settings`, PyJWT, Passlib/bcrypt, `cryptography`, `tenacity`
- **AI / Retrieval:** `google-generativeai`, `openai`, `groq`, `chromadb`, `pgvector`, `pinecone-client`, `rank-bm25`, `networkx`, `pymupdf`, `python-docx`
- **Frontend (`frontend/package.json`):** React `19.2.6`, Vite `5.4.19`, `@tanstack/react-query`, `react-router-dom`, `dompurify`, `lucide-react`
- **Database & Storage:** PostgreSQL (`asyncpg` / `psycopg2-binary`), SQLite (`aiosqlite`), optional `supabase` storage
- **Quality & CI (`.github/workflows/ci.yml`):** Pytest, `pytest-cov`, Ruff

---

## API Endpoints (`/api/v1`)

| Domain | Endpoints |
| :--- | :--- |
| **Auth & Org (`routes/auth.py`)** | `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `GET /auth/me`, `GET/POST /auth/departments`, `GET /auth/users`, `GET /auth/managers`, `GET /auth/team`, `PATCH /auth/employees/{employee_id}/transfer`, `PATCH /auth/select-manager`, `PATCH /auth/users/{user_id}/role`, `DELETE /auth/users/{user_id}`, `POST /auth/users/swap-positions` |
| **Copilot Chat (`routes/chat.py`)** | `POST /chat/`, `POST /chat/feedback` |
| **Documents (`routes/documents.py`)** | `POST /documents/upload`, `GET /documents/`, `GET /documents/{document_id}/status`, `GET /documents/{document_id}`, `DELETE /documents/{document_id}` |
| **Meetings & Tasks (`routes/meetings.py`, `tasks.py`)** | `POST/GET/DELETE /meetings/`, `POST/GET/PATCH/DELETE /tasks/` |
| **Knowledge Graph (`routes/knowledge_graph_routes.py`)** | `GET /knowledge-graph/stats`, `GET /knowledge-graph/full`, `GET /knowledge-graph/search`, `GET /knowledge-graph/entity/{entity_id}` |
| **Analytics, Settings & WS** | `GET /analytics/`, `GET /analytics/ai-failures`, `GET /analytics/synthetic-export`, `GET/PUT/DELETE /settings/`, `WS /ws/{user_id}`, `GET /health`, `GET /health/detailed` |

---

## Installation & Setup

### 1. Backend
```bash
git clone https://github.com/Aritrraa/Process_pilot_AI.git
cd Process_pilot_AI/backend
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create `backend/.env` from a dedicated `backend/.env.example` template (placeholder values only — never commit real keys):
```env
ENVIRONMENT=development
SECRET_KEY=replace-with-32-plus-char-random-secret
DATABASE_URL=sqlite+aiosqlite:///./processpilot.db
REDIS_URL=redis://localhost:6379/0
VECTOR_DB_TYPE=chroma
CHROMA_PERSIST_DIR=./chroma_db
GEMINI_API_KEY=your_gemini_api_key_here
GROQ_API_KEY=your_groq_api_key_here
OPENAI_API_KEY=your_openai_api_key_here
INFRA_EMBEDDING_PROVIDER=gemini
INFRA_EMBEDDING_API_KEY=your_embedding_api_key_here
```

Apply Alembic migrations and start FastAPI:
```bash
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```

### 2. Frontend
```bash
cd ../frontend
npm install
# Create frontend/.env.local from frontend/.env.example (never commit .env files):
# VITE_API_URL=http://localhost:8000/api/v1
npm run dev
```

---

## Testing & Verification

Run the backend test suite from the repository root:
```bash
PYTHONPATH=backend pytest backend/tests/
```

- **Verified Result (isolated scratch clone of `main` @ `6af18f88`):** `195 passed, 1 skipped` in `88.87s` across 14 test modules in `backend/tests/`.
- **CI (`.github/workflows/ci.yml`):** Configured for `ruff check backend/` and `pytest backend/tests/ --cov=backend/app`.

---

## Screenshots & Deployment Status

- **Live Frontend:** `https://process-pilot-ai-lac.vercel.app` returned `HTTP 200` during audit.
- **Backend URL:** `https://process-pilot-ai.onrender.com/api/v1` (configured in `frontend/.env`) timed out (`HTTP 000`) within 15s during audit (free-tier Render sleep or inactive service).
- **Repository Screenshots:** None are currently committed inside `Process_pilot_AI` (UI captures currently reside in the portfolio assets repo and should be copied into `docs/screenshots/` before referencing via relative links).

---

## Known Limitations

- `frontend/.env` is currently tracked in Git (`d4bf9618`, `a24ec0e7`, `aff4b92f`) and root `.gitignore` omits `.env` rules (`backend/.gitignore` lists `.env`, while `frontend/.gitignore` only ignores `*.local`).
- **Production `SECRET_KEY` Fallback Nuance (`backend/app/config.py`):** `SECRET_KEY` defaults to `"dev_secret_key_processpilot_ai_9876543210"` and `ENVIRONMENT` defaults to `"development"`. The startup check only raises a `RuntimeError` when `ENVIRONMENT == "production"` AND `SECRET_KEY` equals that exact literal; meanwhile `detect_environment()` only inspects `os.getenv("DATABASE_URL", "")` (before `.env` file parsing) for `"postgres"`, so a non-Postgres production deploy or `.env`-only DB config without explicit `ENVIRONMENT=production` can fall back to `"development"` and silently accept the dev key.
- `frontend/src/pages/Login.jsx` exposes hardcoded demo user credentials (`admin123`, `sarah123`) for demo sign-in convenience.
- Root directory contains redundant documentation (`MASTER_DOCUMENTATION.md`, `walkthrough.md`, `ProcessPilot_AI_From_Problem_to_Production (1).pdf`) and one-off helper scripts in `backend/`.
