# AI Orchestration Platform

A local-first AI agent orchestration platform that lets developers run, configure, and coordinate multiple AI agents entirely on their own hardware.

---

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| [Docker](https://docs.docker.com/get-docker/) | 24+ (with Compose v2) | Required for containerised stack |
| [Node.js](https://nodejs.org/) | 20 LTS | Required for frontend development |
| [Python](https://www.python.org/downloads/) | 3.12 | Required for backend development |
| [Ollama](https://ollama.com/) | Latest | Runs local LLMs (llama3, mistral, codellama, etc.) |
| [Make](https://www.gnu.org/software/make/) | Any | Task runner |
| [pre-commit](https://pre-commit.com/) | 3+ | Git hook manager |

> Ollama must be running locally before starting the stack. Pull at least one model first:
> ```bash
> ollama pull llama3
> ```

---

## Quick Start

```bash
# 1. Clone the repository
git clone <repo-url> ai-orchestration-platform
cd ai-orchestration-platform

# 2. Install pre-commit hooks (one-time setup)
pre-commit install

# 3. Copy environment variable examples
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# 4. Start the full development stack
make dev
```

`make dev` starts three services via Docker Compose:

| Service | URL |
|---|---|
| Backend (FastAPI) | http://localhost:8000 |
| Frontend (React/Vite) | http://localhost:5173 |
| Ollama | http://localhost:11434 |

The backend and frontend both support hot reload — changes to source files are reflected immediately without restarting containers.

---

## Directory Structure

```
ai-orchestration-platform/
├── backend/                  # FastAPI application
│   ├── app/
│   │   ├── main.py           # FastAPI entry point
│   │   ├── config.py         # pydantic-settings env vars (no prefix)
│   │   ├── models/           # SQLModel ORM models
│   │   ├── routers/          # API route handlers (REST + ws.py)
│   │   ├── services/         # Business logic, Ollama adapter, export
│   │   └── db/               # Database init and session dependency
│   ├── tests/
│   │   ├── unit/             # Pure unit tests (no I/O)
│   │   └── integration/      # API tests (httpx AsyncClient + in-memory SQLite)
│   ├── .env.example          # Backend env var template (committed)
│   ├── Dockerfile
│   └── pyproject.toml        # Python deps + tool config
├── frontend/                 # React + Vite application
│   ├── src/
│   │   ├── components/       # Reusable UI components (shadcn/ui)
│   │   ├── hooks/            # Custom React hooks (useChat, useWebSocket, etc.)
│   │   ├── lib/              # API client, WebSocket client, utilities
│   │   ├── pages/            # Top-level route pages
│   │   └── tests/            # Vitest component and hook tests
│   ├── e2e/                  # Playwright E2E tests
│   ├── public/               # Static assets
│   ├── .env.example          # Frontend env var template (committed)
│   ├── Dockerfile
│   └── package.json
├── docs/                     # Architecture and design documents
├── ADR/                      # Architecture Decision Records
├── openapi.yaml              # OpenAPI spec (generated from FastAPI; used for frontend client gen)
├── .github/
│   └── workflows/
│       └── ci.yml            # GitHub Actions CI pipeline
├── .pre-commit-config.yaml   # Pre-commit hook definitions
├── docker-compose.yml        # Local dev stack definition
├── Makefile                  # Developer task runner
├── ARCHITECTURE.md           # System design source of truth
├── AGENTS.md                 # Agent roles and work order format
├── PROJECT.md                # Product brief and scope
└── STATE.md                  # Architect running state
```

For a fully annotated layout with naming conventions see [docs/monorepo-layout.md](docs/monorepo-layout.md).

---

## Available Make Targets

| Target | Description |
|---|---|
| `make dev` | Start all services (backend, frontend, Ollama) with hot reload |
| `make build` | Build all Docker images |
| `make test` | Run backend unit tests (pytest) and frontend unit tests (Vitest) |
| `make lint` | Run all linters (ruff, mypy, eslint, prettier check) |
| `make e2e` | Run Playwright E2E tests against the running stack |
| `make db-migrate` | Generate a new Alembic migration revision (stub in Phase 1) |
| `make db-downgrade` | Roll back the last Alembic migration (stub in Phase 1) |
| `make clean` | Stop containers and remove volumes |
| `make backend-shell` | Open a shell inside the running backend container |
| `make frontend-shell` | Open a shell inside the running frontend container |
| `make logs` | Tail logs from all running services |

Run `make help` to see all available targets with descriptions.

---

## Documentation

| Document | Description |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | System design source of truth (components, data model, API, CI) |
| [docs/monorepo-layout.md](docs/monorepo-layout.md) | Full directory tree and naming conventions |
| [docs/local-dev-stack.md](docs/local-dev-stack.md) | Docker Compose services, ports, CI workflow, developer workflow |
| [ADR/](ADR/) | Architecture Decision Records |

---

## Contributing

1. **Branch naming**: `phase{N}/{role}/{deliverable-slug}`
   - Example: `phase1/backend/fastapi-scaffold`

2. **Pre-commit hooks** run automatically on `git commit` and enforce:
   - Backend: `black` (formatting), `ruff` (linting), `mypy` (type checking)
   - Frontend: `eslint` (linting), `prettier` (formatting)

3. **Pull requests**:
   - All PRs must target `main`
   - PR title format: `[phase{N}/{role}] deliverable description`
   - CI must be green before review
   - Architect reviews and merges after human approval

4. **Tests**: Write tests for all new features. The CI gate requires passing tests before a PR can be merged.

5. **Architecture decisions**: Any change that affects API contracts, data models, or system patterns requires an ADR in `ADR/` before implementation.

See [AGENTS.md](AGENTS.md) for the full agent roles, escalation rules, and work order format.
