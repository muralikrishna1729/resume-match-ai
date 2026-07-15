# Resume Match AI

An AI-powered platform that analyzes how well a resume matches a job description — producing a match score, identifying skill gaps, and suggesting targeted resume rewrites. Built as a full-stack project combining a FastAPI backend, async task processing, embedding-based similarity scoring, and a LangGraph-orchestrated LLM reasoning pipeline.

> **Status: 🚧 In active development.** Project structure, Docker setup, and architecture are in place. Core services (parsing, embeddings, LangGraph pipeline) are being built incrementally. See [Progress](#progress) below for what's implemented vs. planned.

---

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [File-Level Project Map](#file-level-project-map)
- [Workflow Diagrams](#workflow-diagrams)
  - [1. HTTP Request Flow (Upload)](#1-http-request-flow-upload)
  - [2. Auth Flow](#2-auth-flow)
  - [3. Celery Async Processing Flow](#3-celery-async-processing-flow)
  - [4. LangGraph Analysis Pipeline](#4-langgraph-analysis-pipeline)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Regenerating Diagrams](#regenerating-diagrams)
- [Progress](#progress)
- [Design Decisions](#design-decisions)

---

## Overview

Job seekers often don't know *why* their resume doesn't match a job posting, or what specifically to change. This project takes a resume (PDF/DOCX) and a job description, and produces:

- A **match score** (embedding-based cosine similarity between resume and JD)
- A **skill gap analysis** (skills present in the JD but missing from the resume)
- **Targeted rewrite suggestions** for resume bullets — but only when the match score is high enough to make rewriting worthwhile (see the [LangGraph pipeline](#4-langgraph-analysis-pipeline) below)

The system is built to reflect real production patterns: async processing so the API isn't blocked on slow LLM calls, JWT-based auth, structured LLM output rather than free text, and a stateful multi-step reasoning pipeline rather than one large prompt.

---

## Architecture

```mermaid
flowchart TB
    FE["React Frontend"]
    API["FastAPI Backend"]
    DB[("PostgreSQL<br/>users, analyses")]
    Celery["Celery Worker<br/>(async)"]
    S3[("S3<br/>resume file storage")]
    Graph["LangGraph Analysis Pipeline<br/>(Groq LLM + embeddings)"]

    FE -- "HTTP" --> API
    API -- "response" --> FE
    API <--> DB
    API -- "enqueue task" --> Celery
    Celery <--> S3
    Celery --> Graph
```

**Request flow:**

1. User uploads a resume (PDF/DOCX) and pastes a job description via the React frontend.
2. FastAPI backend parses the request, stores the resume file in S3, creates an `Analysis` record in PostgreSQL with status `pending`, and enqueues a Celery task.
3. The API responds immediately with an `analysis_id` — the frontend polls a status endpoint rather than blocking on the request.
4. The Celery worker picks up the task, runs the LangGraph pipeline (extraction → scoring → gap analysis → conditional rewrite), and writes the result back to PostgreSQL.
5. Frontend polls until status is `complete`, then renders the match score, gaps, and (if applicable) rewrite suggestions.

This mirrors the same async-offload pattern used in the Meeting Minutes API project (Celery + Redis broker), and reuses the RBAC/embedding groundwork from the Multi-Role RAG Chatbot project.

---

## File-Level Project Map

Every planned file, what it contains, and how files connect. Useful as a map while developing — source also available standalone at `diagrams/01_file_structure.mmd`.

```mermaid
flowchart TB
    subgraph Root["resume-match-ai/"]
        DC["docker-compose.yml<br/><i>orchestrates postgres, redis, backend, celery_worker</i>"]
        README["README.md<br/><i>this file</i>"]
    end

    subgraph Backend["backend/"]
        DF["Dockerfile<br/><i>builds backend image</i>"]
        REQ["requirements.txt<br/><i>pinned deps</i>"]
        ENV[".env / .env.example<br/><i>secrets + config values</i>"]

        subgraph Src["src/"]
            MAIN["main.py<br/><i>FastAPI app instance, mounts routers</i>"]
            CONFIG["config.py<br/><i>Settings class, get_settings()</i>"]
            CELERYAPP["celery_app.py<br/><i>Celery instance, broker/backend config</i>"]
            TASKS["tasks.py<br/><i>run_analysis task: parse → graph → save</i>"]

            subgraph Models["models/"]
                UMODEL["user.py<br/><i>User table: id, email, hashed_password</i>"]
                AMODEL["analysis.py<br/><i>Analysis table: resume_text, jd_text,<br/>status, match_score, result_json</i>"]
            end

            subgraph Schemas["schemas/"]
                USCHEMA["user.py<br/><i>UserCreate, UserOut Pydantic models</i>"]
                ASCHEMA["analysis.py<br/><i>AnalysisRequest, AnalysisStatus,<br/>AnalysisResult schemas</i>"]
            end

            subgraph Routers["routers/"]
                RAUTH["auth.py<br/><i>/register, /login endpoints</i>"]
                RRESUME["resume.py<br/><i>/upload endpoint</i>"]
                RANALYSIS["analysis.py<br/><i>/analysis/{id} status + result</i>"]
            end

            subgraph Auth["auth/"]
                JWTH["jwt_handler.py<br/><i>create_token, verify_token, blacklist</i>"]
                DEPS["dependencies.py<br/><i>get_current_user FastAPI dependency</i>"]
            end

            subgraph Services["services/"]
                PARSER["parser.py<br/><i>extract_text(): PDF/DOCX → plain text</i>"]
                EMBED["embeddings.py<br/><i>embed_text(), cosine_similarity()</i>"]
                S3SVC["s3_storage.py<br/><i>upload_file(), get_file_url()</i>"]

                subgraph Graph["graph/"]
                    STATE["state.py<br/><i>AnalysisState TypedDict</i>"]
                    NODES["nodes.py<br/><i>extract_skills_node, score_node,<br/>gap_analysis_node, low_fit_node,<br/>rewrite_node</i>"]
                    GRAPHPY["graph.py<br/><i>StateGraph wiring + conditional edge<br/>+ compiled graph export</i>"]
                end
            end
        end

        subgraph Alembic["alembic/"]
            VERSIONS["versions/<br/><i>migration files</i>"]
        end

        subgraph Tests["tests/"]
            TESTFILES["test_*.py<br/><i>unit + integration tests</i>"]
        end
    end

    subgraph Frontend["frontend/ (planned)"]
        FE2["React + Vite + Tailwind<br/><i>upload form, polling, results view</i>"]
    end

    MAIN --> Routers
    MAIN --> CONFIG
    RAUTH --> Auth
    RAUTH --> Models
    RRESUME --> S3SVC
    RRESUME --> TASKS
    TASKS --> PARSER
    TASKS --> Graph
    Graph --> EMBED
    RANALYSIS --> Models
```

---

## Workflow Diagrams

Each diagram traces one user-facing workflow through the actual files that implement it. Sources live in `diagrams/*.mmd` — regenerate standalone SVGs locally (see [Regenerating Diagrams](#regenerating-diagrams)).

### 1. HTTP Request Flow (Upload)

What happens, file by file, from the moment a user uploads a resume to getting back an `analysis_id`.

```mermaid
sequenceDiagram
    participant User
    participant FE as React Frontend
    participant Main as main.py
    participant RRes as routers/resume.py
    participant Auth as auth/dependencies.py
    participant S3 as services/s3_storage.py
    participant Model as models/analysis.py
    participant DB as PostgreSQL
    participant Task as tasks.py

    User->>FE: Upload resume + paste JD
    FE->>Main: POST /resume/upload (multipart + JWT)
    Main->>RRes: route to upload handler
    RRes->>Auth: get_current_user(token)
    Auth-->>RRes: user or 401
    RRes->>S3: upload_file(resume_bytes)
    S3-->>RRes: s3_key
    RRes->>Model: create Analysis(status="pending")
    Model->>DB: INSERT analysis row
    DB-->>Model: analysis_id
    RRes->>Task: run_analysis.delay(analysis_id)
    Task-->>RRes: task queued (celery task_id)
    RRes-->>FE: 202 Accepted {analysis_id}
    FE-->>User: "Analyzing..." (starts polling)
```

### 2. Auth Flow

Registration, login, and how a protected route verifies a request — tied to `auth/` and `models/user.py`.

```mermaid
sequenceDiagram
    participant User
    participant RAuth as routers/auth.py
    participant Schema as schemas/user.py
    participant Model as models/user.py
    participant JWT as auth/jwt_handler.py
    participant DB as PostgreSQL
    participant Deps as auth/dependencies.py

    Note over User,DB: Registration
    User->>RAuth: POST /auth/register {email, password}
    RAuth->>Schema: validate UserCreate
    RAuth->>Model: hash password, create User
    Model->>DB: INSERT user row
    DB-->>RAuth: user created

    Note over User,DB: Login
    User->>RAuth: POST /auth/login {email, password}
    RAuth->>Model: fetch user by email
    Model->>DB: SELECT user
    DB-->>RAuth: user row
    RAuth->>JWT: create_token(user_id)
    JWT-->>RAuth: access_token (jti embedded)
    RAuth-->>User: {access_token}

    Note over User,Deps: Using a protected route
    User->>Deps: request with Authorization: Bearer token
    Deps->>JWT: verify_token(token)
    JWT->>JWT: check jti against blacklist
    JWT-->>Deps: decoded payload or raise 401
    Deps-->>User: proceeds as authenticated user
```

### 3. Celery Async Processing Flow

What happens after the API responds — the background pipeline, file by file.

```mermaid
flowchart TB
    Enqueue["routers/resume.py<br/><i>calls run_analysis.delay(analysis_id)</i>"]
    Broker[("Redis<br/><i>message broker</i>")]
    CeleryApp["celery_app.py<br/><i>Celery instance picks up task</i>"]
    TaskFn["tasks.py :: run_analysis()<br/><i>orchestrates the pipeline</i>"]

    Parser["services/parser.py<br/><i>extract_text(s3_key)</i>"]
    S3["services/s3_storage.py<br/><i>fetch resume file</i>"]

    GraphInvoke["services/graph/graph.py<br/><i>compiled_graph.invoke(initial_state)</i>"]
    State["services/graph/state.py<br/><i>AnalysisState schema</i>"]
    Nodes["services/graph/nodes.py<br/><i>runs each node in sequence</i>"]
    Embed["services/embeddings.py<br/><i>used inside score_node</i>"]

    ModelWrite["models/analysis.py<br/><i>update Analysis row</i>"]
    DB[("PostgreSQL")]

    Enqueue --> Broker --> CeleryApp --> TaskFn
    TaskFn --> S3
    S3 --> Parser
    Parser --> GraphInvoke
    GraphInvoke --> State
    GraphInvoke --> Nodes
    Nodes --> Embed
    GraphInvoke --> TaskFn
    TaskFn --> ModelWrite --> DB
```

### 4. LangGraph Analysis Pipeline

The core reasoning pipeline — not a single LLM call, but an explicit **stateful graph** where each node reads and writes shared state, with one conditional branch.

```mermaid
flowchart TB
    Start(["START"])
    Extract["extract_skills_node<br/><i>nodes.py</i><br/>LLM call via Groq"]
    Score["score_node<br/><i>nodes.py + embeddings.py</i><br/>deterministic cosine similarity"]
    Gap["gap_analysis_node<br/><i>nodes.py</i><br/>LLM call"]
    Cond{"router fn in graph.py<br/>match_score < 40?"}
    LowFit["low_fit_node<br/><i>nodes.py</i><br/>short verdict only"]
    Rewrite["rewrite_node<br/><i>nodes.py</i><br/>LLM call — bullet rewrites"]
    End(["END<br/>state written back<br/>by tasks.py"])

    Start --> Extract
    Extract --> Score
    Score --> Gap
    Gap --> Cond
    Cond -- YES --> LowFit
    Cond -- NO --> Rewrite
    LowFit --> End
    Rewrite --> End

    StateNote["state.py defines the shared<br/>AnalysisState TypedDict that<br/>flows through every node above"]
    StateNote -.-> Extract
    StateNote -.-> Score
    StateNote -.-> Gap
    StateNote -.-> LowFit
    StateNote -.-> Rewrite
```

**Why a graph instead of one prompt or a plain function chain:**

- Each step is independently testable and debuggable — a bad gap analysis can be diagnosed without re-running skill extraction.
- The conditional branch encodes a real product decision: generating detailed rewrite suggestions for a resume that's a poor match (e.g. 15% similarity to a Senior DevOps role) wastes LLM cost and produces misleading advice. Below a match-score threshold, the pipeline short-circuits to a low-fit verdict instead.
- State is explicit (`resume_text`, `jd_text`, `resume_skills`, `jd_skills`, `match_score`, `missing_skills`, `rewrite_suggestions`), which makes the pipeline's behavior traceable rather than implicit in prompt engineering.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React (Vite), Tailwind CSS |
| Backend API | FastAPI |
| Auth | JWT (access tokens, jti blacklisting) |
| Database | PostgreSQL, SQLAlchemy, Alembic migrations |
| Async processing | Celery, Redis (broker + result backend) |
| File storage | AWS S3 |
| Resume parsing | pypdf, python-docx |
| Embeddings | sentence-transformers (`all-MiniLM-L6-v2`) |
| LLM orchestration | LangGraph, LangChain |
| LLM provider | Groq (LLaMA) |
| Containerization | Docker, Docker Compose |

---

## Project Structure

```
resume-match-ai/
├── docker-compose.yml
├── README.md
├── diagrams/                        # Mermaid sources + regenerated SVGs
│   ├── 01_file_structure.mmd
│   ├── 02_request_flow.mmd
│   ├── 03_auth_flow.mmd
│   ├── 04_celery_async_flow.mmd
│   └── 05_langgraph_pipeline.mmd
├── backend/
│   ├── Dockerfile
│   ├── requirements.txt
│   ├── .env.example
│   ├── src/
│   │   ├── main.py                  # FastAPI entrypoint
│   │   ├── config.py                # Settings via pydantic-settings
│   │   ├── celery_app.py            # Celery app instance
│   │   ├── tasks.py                 # Celery task: run_analysis
│   │   ├── models/                  # SQLAlchemy models (User, Analysis)
│   │   ├── schemas/                 # Pydantic request/response schemas
│   │   ├── routers/                 # auth, resume, analysis endpoints
│   │   ├── auth/                    # JWT auth logic
│   │   └── services/
│   │       ├── parser.py            # PDF/DOCX text extraction
│   │       ├── embeddings.py        # Similarity scoring
│   │       └── graph/
│   │           ├── state.py         # Shared LangGraph state schema
│   │           ├── nodes.py         # Node functions
│   │           └── graph.py         # StateGraph wiring + conditional edge
│   ├── alembic/                     # DB migrations
│   └── tests/
└── frontend/                        # React + Vite + Tailwind (planned)
```

---

## Getting Started

> Note: setup below assumes the backend is complete enough to run. Until then, use this as a reference for the intended workflow.

**Prerequisites:** Docker, Docker Compose, a Groq API key, AWS credentials (for S3).

```bash
git clone <repo-url>
cd resume-match-ai
cp backend/.env.example backend/.env
# edit backend/.env with your real GROQ_API_KEY and AWS credentials

docker compose up --build
```

- Backend API: `http://localhost:8000`
- API docs (Swagger): `http://localhost:8000/docs`

---

## Regenerating Diagrams

Diagram sources are plain Mermaid (`.mmd`) files in `diagrams/`. GitHub renders the versions embedded in this README automatically. To regenerate standalone `.svg` files for local viewing while developing:

```bash
npm install -g @mermaid-js/mermaid-cli
cd diagrams
for f in *.mmd; do mmdc -i "$f" -o "${f%.mmd}.svg"; done
```

Open any `.svg` in a browser tab and keep it up while you code — useful for tracing which file you're working on relative to the whole pipeline.

---

## Progress

- [x] Project structure, Docker Compose (Postgres, Redis, backend, Celery worker)
- [x] Dockerfile, requirements.txt
- [x] Architecture, file map, and workflow diagrams
- [ ] `config.py` — settings management
- [ ] Database models (`User`, `Analysis`)
- [ ] JWT auth
- [ ] Resume parser (PDF/DOCX)
- [ ] Embeddings service
- [ ] LangGraph state, nodes, graph wiring
- [ ] Celery task integration
- [ ] API routers (upload, analysis status/result)
- [ ] React frontend
- [ ] CI/CD, deployment

---

## Design Decisions

A few decisions worth calling out explicitly (useful for anyone — including an interviewer — asking "why this way"):

- **FastAPI over Flask/Django**: consistency with the rest of the portfolio (Meeting Minutes API, SmartTicket AI, AutoInsight API, RAG Chatbot all use FastAPI), native async support for I/O-bound LLM/embedding calls, and tight Pydantic integration for request/response validation.
- **Celery + Redis for async offload**: LLM calls and embedding computation are too slow to run inline in an HTTP request; the same pattern used in the Meeting Minutes API's summarization pipeline.
- **LangGraph over a single prompt or plain function chain**: the analysis has genuine multi-step structure and a real conditional branch (skip rewrite suggestions below a match-score threshold) — not just for the sake of using the library.
- **Two containers, one image** (`backend` + `celery_worker` in `docker-compose.yml`): both run from the same Dockerfile but with different commands, so the web server is never blocked by long-running background work.
