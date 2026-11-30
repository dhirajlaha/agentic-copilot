# Agentic Dev/Test Copilot

> Give it a GitHub issue, get back a checked patch as a draft pull request.

An agent pipeline that reads a ticket from a connected repository, plans the change, writes a patch that is checked against the real files, and (only when the owner asks) opens it as a **draft PR** on a new branch. It runs as a small multi-tenant service: sign in with GitHub, install the GitHub App on the repos you choose, create tickets, run the agents.

![Python](https://img.shields.io/badge/Python_3.11-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/Postgres_+_pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React_+_Vite-61DAFB?style=flat-square&logo=react&logoColor=black)
![Status](https://img.shields.io/badge/status-in_active_development-orange?style=flat-square)

## How a run works

```mermaid
flowchart LR
    T[Ticket] --> Q[(Run queue<br/>Postgres)]
    Q --> W[Worker]
    W --> I[Index repo<br/>changed files only]
    I --> P[Planner agent<br/>sub-tasks + candidate files]
    P --> C[Coder agent<br/>exact-text edits]
    C --> V{Edits match<br/>real files?}
    V -- no, up to 2 repairs --> C
    V -- yes --> R[Verified patch<br/>+ step trace]
    R -. owner clicks publish .-> PR[Draft PR<br/>on a new branch]
```

1. **Queue.** `POST /tickets/{id}/run` queues a run. Separate worker processes pick runs up with Postgres row locking, so each run is executed exactly once and you can scale workers horizontally.
2. **Index.** The repository is chunked, embedded (Gemini embeddings) and stored in pgvector. Only changed files are re-embedded, so a run on an unchanged repo costs two GitHub requests and zero embedding calls. Secrets (`.env`, `*.pem`, key-shaped content), binaries, lockfiles and vendored code are never indexed.
3. **Plan.** The Planner gets the ticket (escaped and delimited as data, not instructions) plus the file list, returns structured sub-tasks and candidate files, and every path is verified against the real tree.
4. **Code.** The Coder reads the chosen files, retrieves related code from the index, and proposes exact-text edits. Each edit is checked against the files; if any is wrong, the model is shown its mistakes and asked again (max two repairs).
5. **Publish.** An explicit owner action re-applies the patch to the exact base commit, commits it on a new branch and opens a **draft** PR. The default branch is never touched, and publishing twice returns the same PR.

Every step is stored, so `GET /runs/{id}` returns the full agent trace.

## Highlights

- **LangGraph state machine** with the LLM client injected, so the whole graph is testable with fakes
- **Provider-agnostic LLM layer:** Claude (API, Bedrock, Foundry), Gemini, and OpenAI or any OpenAI-compatible endpoint (Azure OpenAI, vLLM)
- **Incremental RAG index** on Postgres + pgvector, with a secret-aware indexing policy
- **GitHub App auth** for sign-in and least-privilege repo access, with `__Host-` session cookies, no dev bypass, and fail-fast config
- **Layered backend:** routes → services → repositories, one direction only
- **365 tests:** GitHub and every LLM provider are faked (the real SDKs run against a fake HTTP transport), so the suite needs no keys or network

## Tech stack

| Area | Tools |
| --- | --- |
| API | FastAPI, Pydantic Settings, SQLAlchemy 2, Alembic |
| Agents | LangGraph, Anthropic / Gemini / OpenAI SDKs |
| Data | PostgreSQL 16, pgvector |
| Frontend | React, Vite, TanStack Query, React Router |
| Tooling | uv, Ruff, pytest |
| Infra | Kubernetes manifests (`infra/k8s`, base + overlays) |

## Project structure

```text
backend/
  app/
    agents/     LangGraph graph, planner, coder, patching, prompts
    api/        FastAPI routers (auth, repos, tickets, runs)
    services/   business logic: runs, indexing, publishing
    llm/        provider adapters + embedding clients
    db/         models and migrations
  tests/
frontend/       React + Vite dashboard
docs/           PRD and technical spec
infra/k8s/      Kubernetes base and overlays
```

## Run it locally

```bash
# 1. Postgres with pgvector
docker run -d --name copilot-db -e POSTGRES_USER=copilot -e POSTGRES_PASSWORD=copilot \
  -e POSTGRES_DB=copilot -p 5432:5432 pgvector/pgvector:pg16

# 2. Backend
cd backend
uv sync
cp .env.example .env        # fill in DB URL, secret key, GitHub App and LLM settings
uv run alembic upgrade head
uv run uvicorn app.main:app --reload --port 8000

# 3. Worker (second terminal)
uv run python -m app.worker

# Tests
uv run pytest
```

Setting up the GitHub App and every environment variable is covered step by step in [`backend/README.md`](backend/README.md).

## Roadmap

- [x] GitHub sign-in, repo connect via GitHub App, tickets CRUD
- [x] Run queue + workers with stored step traces
- [x] Incremental code index (pgvector)
- [x] Planner and Coder agents with verified patches
- [x] Publish a run as a draft PR
- [ ] Test Generator + sandboxed Test Executor (network-disabled container), with failures fed back to the Coder
- [ ] Reporter agent and dashboard with live agent traces
- [ ] Benchmark on real closed issues: self-hosted quantized model (vLLM) vs. API model, measuring pass rate, latency and cost
- [ ] Docker Compose and deployment

The product scope and design decisions are written up in [`docs/PRD.md`](docs/PRD.md) and [`docs/Project Technical Spec.md`](docs/Project%20Technical%20Spec.md).
