# Monorepo Layout

This document describes the full directory structure of the AI Orchestration Platform monorepo, explains the purpose of each directory and key file, defines naming conventions, and specifies where generated files are placed.

---

## Full Directory Tree

```
ai-orchestration-platform/          # Repository root
├── backend/                        # FastAPI application
│   ├── app/
│   │   ├── main.py                 # FastAPI app factory, lifespan, router registration
│   │   ├── config.py               # pydantic-settings Settings class (no prefix)
│   │   ├── models/                 # SQLModel ORM models (database schema)
│   │   │   ├── __init__.py
│   │   │   ├── agent.py            # Agent model (persona, system prompt, model config)
│   │   │   ├── session.py          # Session model (conversation thread)
│   │   │   └── message.py          # Message model (individual chat turns)
│   │   ├── routers/                # FastAPI route handlers (one file per resource)
│   │   │   ├── __init__.py
│   │   │   ├── agents.py           # CRUD endpoints for agent personas
│   │   │   ├── sessions.py         # Session management endpoints
│   │   │   ├── messages.py         # Message history and send endpoints
│   │   │   ├── models.py           # Ollama model listing endpoints
│   │   │   ├── health.py           # Health check endpoint
│   │   │   └── ws.py               # WebSocket streaming endpoint
│   │   ├── services/               # Business logic layer (stateless, injectable)
│   │   │   ├── __init__.py
│   │   │   ├── ollama.py           # Ollama HTTP client + streaming adapter
│   │   │   ├── agent_engine.py     # Agent orchestration, context building
│   │   │   └── export.py           # Session export (JSON, Markdown)
│   │   └── db/                     # Database initialisation and session factory
│   │       ├── __init__.py
│   │       ├── engine.py           # Async SQLite engine, create_all()
│   │       └── session.py          # get_session() dependency
│   ├── tests/                      # pytest test suite
│   │   ├── conftest.py             # Fixtures: test client, in-memory DB
│   │   ├── unit/                   # Pure unit tests, no I/O (Ollama mocked via httpx transport)
│   │   │   ├── test_agent_service.py
│   │   │   ├── test_session_service.py
│   │   │   ├── test_message_service.py
│   │   │   ├── test_ollama_adapter.py
│   │   │   └── test_context_builder.py
│   │   └── integration/            # API tests via httpx AsyncClient + in-memory SQLite
│   │       ├── test_agents_router.py
│   │       ├── test_sessions_router.py
│   │       └── test_ws_streaming.py
│   ├── .env.example                # Backend environment variable template (committed)
│   ├── Dockerfile                  # Multi-stage build: builder + runtime
│   └── pyproject.toml              # Python deps, tool config (ruff, mypy, pytest)
│
├── frontend/                       # React 18 + TypeScript + Vite application
│   ├── src/
│   │   ├── components/             # Reusable UI components (shadcn/ui pattern)
│   │   │   ├── ui/                 # shadcn/ui primitives (Button, Input, etc.)
│   │   │   ├── chat/               # ChatWindow, MessageBubble, StreamingIndicator
│   │   │   ├── agents/             # AgentCard, PersonaForm, ModelPicker
│   │   │   └── layout/             # AppShell, Sidebar, Header
│   │   ├── hooks/                  # Custom React hooks
│   │   │   ├── useWebSocket.ts     # WebSocket connection with auto-reconnect
│   │   │   ├── useAgent.ts         # Agent CRUD operations
│   │   │   ├── useSession.ts       # Session management and history
│   │   │   └── useChat.ts          # Chat send + streaming state coordination
│   │   ├── lib/                    # Utilities and API client
│   │   │   ├── api.ts              # Generated OpenAPI client (do not hand-edit)
│   │   │   ├── ws.ts               # WebSocket client (connect, reconnect, event dispatch)
│   │   │   ├── types.ts            # Shared TypeScript types
│   │   │   └── utils.ts            # General utility functions
│   │   ├── pages/                  # Top-level route pages (one file per route)
│   │   │   ├── index.tsx           # Home / session list
│   │   │   ├── chat.tsx            # Chat view for a session
│   │   │   ├── agents.tsx          # Agent persona management
│   │   │   └── settings.tsx        # Model config and app settings
│   │   └── tests/                  # Vitest component and hook tests
│   │       ├── setup.ts            # Vitest global setup (MSW server start)
│   │       ├── mocks/              # MSW request handlers and mock data
│   │       ├── components/         # Component render tests
│   │       ├── hooks/              # Hook behaviour tests
│   │       └── lib/                # Utility and API client unit tests
│   ├── e2e/                        # Playwright E2E test suite
│   │   ├── pages/                  # Page Object Model classes
│   │   ├── fixtures/               # Shared Playwright fixtures
│   │   └── flows/                  # E2E test specs (e.g. E2E-01.spec.ts)
│   ├── public/                     # Static assets served as-is
│   │   └── favicon.ico
│   ├── .env.example                # Frontend environment variable template (committed)
│   ├── Dockerfile                  # Multi-stage: node builder + nginx runtime
│   ├── package.json                # npm deps, scripts
│   ├── playwright.config.ts        # Playwright configuration
│   ├── tsconfig.json               # TypeScript compiler config
│   ├── vite.config.ts              # Vite bundler config, dev proxy
│   └── tailwind.config.ts          # TailwindCSS config
│
├── docs/                           # Architecture and design documents
│   ├── monorepo-layout.md          # This file
│   ├── local-dev-stack.md          # Docker Compose, CI, developer workflow
│   ├── backend-spike.md            # Ollama streaming spike (Backend Lead)
│   ├── sqlite-schema.md            # SQLite schema design (Backend Lead)
│   ├── ui-wireframe.md             # UI wireframes (Frontend Lead)
│   ├── api-contract-feedback.md    # API contract review (Frontend Lead)
│   ├── testing-strategy.md         # Test strategy (QA Agent)
│   └── review-devops.md            # DevOps cross-review notes
│
├── ADR/                            # Architecture Decision Records
│   ├── 001-stack.md                # Tech stack selection rationale
│   ├── 002-data-model.md           # Data model decisions
│   └── 003-streaming.md            # Streaming interaction model (REST-send / WS-receive)
│
├── .github/
│   └── workflows/
│       └── ci.yml                  # GitHub Actions: lint + test on push/PR
│
├── openapi.yaml                    # OpenAPI spec generated from FastAPI; used to generate frontend client
├── .pre-commit-config.yaml         # Pre-commit hook definitions
├── docker-compose.yml              # Local development stack (3 services)
├── Makefile                        # Developer task runner
├── ARCHITECTURE.md                 # System design source of truth (Architect)
├── AGENTS.md                       # Agent roles, escalation rules, work order format
├── PROJECT.md                      # Product brief and scope
└── STATE.md                        # Architect running state (phase tracking)
```

---

## Top-Level Directory Explanations

### `backend/`

The Python 3.12 / FastAPI server. The `app/` subdirectory contains all application code organised by layer:

- `config.py` — `pydantic-settings` `Settings` class. Reads environment variables with no prefix. All configurable behaviour is sourced from here.
- `models/` — SQLModel ORM classes. Each file corresponds to one database entity. Changes here drive schema evolution.
- `routers/` — FastAPI `APIRouter` instances, one per resource. Kept thin: they validate inputs, call services, and return responses. The WebSocket endpoint lives in `routers/ws.py`.
- `services/` — Business logic that is independent of the HTTP layer. The Ollama adapter (`ollama.py`), agent engine (`agent_engine.py`), and session export logic (`export.py`) all live here.
- `db/` — Async database engine setup and the `get_session` FastAPI dependency. Phase 1 uses `create_all()` on startup; no Alembic until Phase 2.

The `tests/` directory is split into `unit/` and `integration/` sub-directories. `unit/` contains pure Python tests with no I/O (Ollama is mocked via httpx transport). `integration/` contains full API tests using `httpx.AsyncClient` and an in-memory SQLite database. A shared `conftest.py` at the `tests/` root provides fixtures used by both tiers.

### `frontend/`

The React 18 + TypeScript + Vite application. The `src/` subdirectory contains all application code:

- `components/` — Stateless or lightly stateful UI components. The `ui/` sub-folder holds shadcn/ui primitives. Feature-specific components live in named sub-folders (`chat/`, `agents/`, `layout/`).
- `hooks/` — Custom hooks that encapsulate side effects and API calls, keeping components declarative. `useChat.ts` coordinates sending messages via REST and receiving streaming tokens from the WebSocket.
- `lib/` — The typed API client generated from `openapi.yaml` (`api.ts`), the WebSocket client (`ws.ts`), shared TypeScript types, and general utilities.
- `pages/` — One file per application route. Pages compose hooks and components but contain minimal logic themselves.
- `src/tests/` — Vitest component and hook tests, using MSW for API mocking.
- `e2e/` — Playwright E2E tests. Page Objects in `pages/`, shared fixtures in `fixtures/`, test specs in `flows/`.

### `docs/`

Human-readable design and architecture documents produced during Phase 0. All agents write their Phase 0 deliverables here. This directory is not auto-generated — all files are hand-authored.

### `ADR/`

Architecture Decision Records. Each file is numbered sequentially (`NNN-short-title.md`) and records the context, options considered, decision made, and consequences. ADRs are immutable once merged; superseding decisions create a new ADR that references the old one. `003-streaming.md` records the REST-send / WS-receive streaming interaction model agreed by all agents.

### `.github/workflows/`

GitHub Actions workflow definitions. `ci.yml` is the primary CI gate. It runs four parallel jobs on every push and adds three more jobs (integration tests, E2E tests, coverage upload) on pull requests targeting `main`.

### `openapi.yaml` (root)

The OpenAPI 3.x specification generated from FastAPI (`/openapi.json` → exported to file). This file is the contract between backend and frontend. The frontend TypeScript client (`src/lib/api.ts`) is generated from it. Committed to source control so the generation step can be validated in CI.

---

## Naming Conventions

### Files and Directories

| Scope | Convention | Example |
|---|---|---|
| Python modules | `snake_case.py` | `agent_engine.py` |
| Python packages | `snake_case/` | `services/` |
| TypeScript/TSX files | `camelCase.ts` / `PascalCase.tsx` for components | `useWebSocket.ts`, `ChatWindow.tsx` |
| Pages | `kebab-case.tsx` or lowercase | `chat.tsx` |
| Docker files | `Dockerfile` (no extension) | `backend/Dockerfile` |
| Config files | per-tool convention | `pyproject.toml`, `vite.config.ts` |
| ADR files | `NNN-kebab-title.md` | `001-stack.md` |
| Doc files | `kebab-case.md` | `local-dev-stack.md` |
| Branch names | `phase{N}/{role}/{deliverable-slug}` | `phase1/backend/fastapi-scaffold` |

### Python

- Classes: `PascalCase`
- Functions and variables: `snake_case`
- Constants: `UPPER_SNAKE_CASE`
- Private module members: `_leading_underscore`

### TypeScript / React

- React components: `PascalCase` (file and export name match)
- Hooks: `camelCase` with `use` prefix (`useAgent`, `useWebSocket`)
- Types and interfaces: `PascalCase`
- Utility functions: `camelCase`
- CSS classes: TailwindCSS utility classes directly in JSX; no custom class names unless necessary

---

## Generated Files and Where They Go

Generated files are never committed to source control unless they serve as a contract (e.g. `openapi.yaml`). They are produced at build or dev time and excluded via `.gitignore`.

| Generated Artifact | Location | Produced By | Committed? |
|---|---|---|---|
| Python bytecode / `__pycache__` | `backend/**/__pycache__/` | Python runtime | No |
| pytest cache | `backend/.pytest_cache/` | pytest | No |
| mypy cache | `backend/.mypy_cache/` | mypy | No |
| ruff cache | `backend/.ruff_cache/` | ruff | No |
| Virtual env | `backend/.venv/` | uv / pip | No |
| SQLite database (dev) | Docker volume `backend-db` | SQLModel `create_all()` at startup | No |
| Node modules | `frontend/node_modules/` | npm | No |
| Vite build output | `frontend/dist/` | `vite build` | No |
| TypeScript build info | `frontend/tsconfig.tsbuildinfo` | tsc | No |
| Docker layer cache | managed by Docker daemon | Docker | No |
| TypeScript API client | `frontend/src/lib/api.ts` | openapi-generator (from `openapi.yaml`) | No (regenerated on build) |
| OpenAPI spec | `openapi.yaml` (root) | FastAPI `/openapi.json` export | Yes (serves as contract) |

> The SQLite database for the development environment is mounted as a Docker volume (`backend-db`) so it persists across container restarts but is not tracked in git.
