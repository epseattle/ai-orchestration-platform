# Local Development Stack

This document defines the local development environment for the AI Orchestration Platform: Docker Compose services, port assignments, volume mounts, environment variables, Make targets, pre-commit hooks, GitHub Actions CI, and the recommended developer workflow.

---

## Docker Compose Services

The full local stack is defined in `docker-compose.yml` at the repository root. Three services run together:

### Service: `backend`

| Property | Value |
|---|---|
| Image | Built from `backend/Dockerfile` |
| Port | `8000:8000` |
| Framework | FastAPI (uvicorn, `--reload`) |
| Hot reload | Yes — source volume mounted |

### Service: `frontend`

| Property | Value |
|---|---|
| Image | Built from `frontend/Dockerfile` |
| Port | `5173:5173` |
| Framework | Vite dev server |
| Hot reload | Yes — source volume mounted |

### Service: `ollama`

| Property | Value |
|---|---|
| Image | `ollama/ollama:latest` |
| Port | `11434:11434` |
| Purpose | Local LLM inference (llama3, mistral, codellama, etc.) |
| GPU | Optional — see GPU pass-through section below |

---

## Port Assignments

| Service | Host Port | Container Port | Protocol |
|---|---|---|---|
| Backend (FastAPI) | 8000 | 8000 | HTTP / WebSocket |
| Frontend (Vite) | 5173 | 5173 | HTTP |
| Ollama | 11434 | 11434 | HTTP |

The Vite dev server proxies `/api` and `/ws` to `http://backend:8000` so the frontend never makes cross-origin requests during development.

---

## Volume Mounts for Hot Reload

```yaml
services:
  backend:
    volumes:
      - ./backend/app:/app/app        # Source code — triggers uvicorn reload
      - backend-db:/app/data          # SQLite database persistence

  frontend:
    volumes:
      - ./frontend/src:/app/src       # Source code — triggers Vite HMR
      - ./frontend/public:/app/public # Static assets

  ollama:
    volumes:
      - ollama-models:/root/.ollama   # Downloaded model weights (large, persistent)

volumes:
  backend-db:
  ollama-models:
```

Named volumes (`backend-db`, `ollama-models`) persist data across `docker compose down` / `up` cycles. They are removed only by `make clean` (`docker compose down -v`).

---

## GPU Pass-Through (Optional)

Ollama performs best when it can use a GPU. The default `docker-compose.yml` does not enable GPU pass-through to keep the setup portable. Enable it by un-commenting the block below in the `ollama` service definition:

```yaml
  ollama:
    image: ollama/ollama:latest
    ports:
      - "11434:11434"
    volumes:
      - ollama-models:/root/.ollama
    # --- Optional NVIDIA GPU pass-through ---
    # Requires: NVIDIA Container Toolkit installed on the host.
    # Un-comment the deploy block to enable GPU acceleration on Linux/NVIDIA.
    # deploy:
    #   resources:
    #     reservations:
    #       devices:
    #         - driver: nvidia
    #           count: all
    #           capabilities: [gpu]
```

**Apple Silicon (macOS)**: Docker on Apple Silicon does not support GPU pass-through. For full Metal acceleration, run Ollama natively outside Docker:

```bash
ollama serve
```

Then set `OLLAMA_BASE_URL=http://host.docker.internal:11434` in `backend/.env` so the backend container reaches the native Ollama process.

---

## Environment Variables

### Backend (`backend/.env` — not committed)

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `sqlite+aiosqlite:///./app.db` | SQLite connection string |
| `OLLAMA_BASE_URL` | `http://ollama:11434` | Ollama service URL (Docker internal hostname) |
| `OLLAMA_DEFAULT_MODEL` | `llama3` | Default model for new agents |
| `OLLAMA_READ_TIMEOUT` | `180.0` | Generous timeout (seconds) for cold model loads |
| `LOG_LEVEL` | `info` | uvicorn log level |
| `CORS_ORIGINS` | `http://localhost:5173` | Allowed CORS origins (comma-separated) |
| `TESTING` | (unset) | When set to any value, backend uses in-memory SQLite and stub Ollama adapter |

### Frontend (`frontend/.env` — not committed)

| Variable | Default | Description |
|---|---|---|
| `VITE_API_BASE_URL` | `http://localhost:8000` | Backend API base URL for browser fetch calls |
| `VITE_WS_BASE_URL` | `ws://localhost:8000` | WebSocket base URL |

### Providing environment variables

Copy the example files on first setup:

```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

Docker Compose loads `backend/.env` and `frontend/.env` automatically via `env_file` directives. Edit the copied files to override defaults for your local setup (e.g. set `OLLAMA_BASE_URL` when running Ollama natively on macOS).

---

## Make Targets

The `Makefile` at the repository root provides all common developer tasks.

| Target | Description |
|---|---|
| `make dev` | Start all services with hot reload (`docker compose up --build`) |
| `make build` | Build all Docker images without starting services |
| `make test` | Run backend unit tests (pytest `tests/unit/`) + frontend Vitest suite |
| `make lint` | Run all linters: ruff + mypy (backend) and eslint + prettier (frontend) |
| `make e2e` | Run Playwright E2E tests against the running stack |
| `make db-migrate` | Generate a new Alembic migration revision (stub in Phase 1) |
| `make db-downgrade` | Roll back the last Alembic migration (stub in Phase 1) |
| `make clean` | Stop containers and remove all volumes (`docker compose down -v`) |
| `make backend-shell` | Open bash shell in the running backend container |
| `make frontend-shell` | Open sh shell in the running frontend container |
| `make logs` | Tail logs from all running services |
| `make help` | Print all available targets with descriptions |

### Target implementation sketch

```makefile
.PHONY: dev build test lint e2e db-migrate db-downgrade clean \
        backend-shell frontend-shell logs help

dev:
	docker compose up --build

build:
	docker compose build

test:
	docker compose run --rm backend pytest tests/unit/ -v --tb=short
	docker compose run --rm frontend npm run test -- --run

lint:
	docker compose run --rm backend ruff check app/ && mypy app/
	docker compose run --rm frontend npm run lint && npm run format:check

e2e:
	docker compose run --rm frontend npx playwright test --project=chromium

db-migrate:
	# Phase 1 stub — Alembic deferred to Phase 2. Schema managed by create_all() on startup.
	@echo "db-migrate: Alembic not active in Phase 1. Schema is managed by SQLModel create_all()."

db-downgrade:
	# Phase 1 stub — Alembic deferred to Phase 2.
	@echo "db-downgrade: Alembic not active in Phase 1."

clean:
	docker compose down -v

backend-shell:
	docker compose exec backend bash

frontend-shell:
	docker compose exec frontend sh

logs:
	docker compose logs -f

help:
	@grep -E '^[a-zA-Z_-]+:.*?## .*$$' $(MAKEFILE_LIST) | \
	  awk 'BEGIN {FS = ":.*?## "}; {printf "  \033[36m%-20s\033[0m %s\n", $$1, $$2}'
```

> **Phase 1 note**: `db-migrate` and `db-downgrade` are stubs because Phase 1 uses SQLModel's `create_all()` on startup (no Alembic). They are defined now so QA's test teardown scripts can call them without failing, and so the Makefile contract is stable when Alembic is introduced in Phase 2.

---

## Pre-commit Hooks

Pre-commit hooks run automatically on `git commit` and keep code quality consistent without requiring CI feedback for trivial issues.

Install once after cloning:

```bash
pre-commit install
```

### Hook configuration (`.pre-commit-config.yaml`)

```yaml
repos:
  # ── Backend ──────────────────────────────────────────────────────────────
  - repo: https://github.com/psf/black
    rev: 24.4.2
    hooks:
      - id: black
        language_version: python3.12
        files: ^backend/

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.4.4
    hooks:
      - id: ruff
        args: [--fix]
        files: ^backend/
      - id: ruff-format
        files: ^backend/

  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.10.0
    hooks:
      - id: mypy
        args: [--ignore-missing-imports]
        files: ^backend/app/

  # ── Frontend ─────────────────────────────────────────────────────────────
  - repo: https://github.com/pre-commit/mirrors-eslint
    rev: v9.3.0
    hooks:
      - id: eslint
        files: ^frontend/src/
        types: [file]
        types_or: [javascript, jsx, ts, tsx]

  - repo: https://github.com/pre-commit/mirrors-prettier
    rev: v4.0.0-alpha.8
    hooks:
      - id: prettier
        files: ^frontend/
        types_or: [javascript, jsx, ts, tsx, css, json, yaml, markdown]
```

### What each hook does

| Hook | Scope | Action |
|---|---|---|
| `black` | Python | Auto-formats code to PEP 8 + Black style |
| `ruff` | Python | Lints and auto-fixes common issues (replaces flake8, isort, pyupgrade) |
| `ruff-format` | Python | Format pass (Black-compatible) |
| `mypy` | Python | Static type checking — fails on type errors |
| `eslint` | TypeScript/React | Lints for code quality and correctness |
| `prettier` | TypeScript, CSS, JSON, YAML | Auto-formats to consistent style |

Hooks that auto-fix will modify files and re-stage them. If mypy or eslint report errors that cannot be auto-fixed, the commit is blocked until you resolve them.

---

## GitHub Actions CI

### Pipeline structure

```
On every push (all branches):
  backend-lint      ─┐
  backend-unit      ─┤ parallel
  frontend-lint     ─┤
  frontend-unit     ─┘

On PR to main (additionally):
  backend-integration   (runs after backend-unit passes)
  frontend-e2e          (Playwright, Chromium only)
  coverage-upload       (runs after all tests pass)
```

### Workflow file: `.github/workflows/ci.yml`

```yaml
name: CI

on:
  push:
    branches: ["**"]
  pull_request:
    branches: ["main"]

jobs:
  # ── Always: parallel on every push ───────────────────────────────────────

  backend-lint:
    name: Backend — Lint
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: pip install ".[dev]"
      - name: ruff check
        run: ruff check app/
      - name: ruff format check
        run: ruff format --check app/
      - name: mypy
        run: mypy app/

  backend-unit:
    name: Backend — Unit Tests
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: backend
    env:
      TESTING: "true"
      DATABASE_URL: "sqlite+aiosqlite:///:memory:"
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: pip install ".[dev]"
      - name: pytest unit
        run: pytest tests/unit/ -v --tb=short --cov=app --cov-report=term-missing

  frontend-lint:
    name: Frontend — Lint
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json
      - name: Install dependencies
        run: npm ci
      - name: eslint
        run: npm run lint
      - name: prettier check
        run: npm run format:check

  frontend-unit:
    name: Frontend — Unit Tests
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: frontend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json
      - name: Install dependencies
        run: npm ci
      - name: vitest
        run: npm run test -- --run --coverage

  # ── PR to main only ───────────────────────────────────────────────────────

  backend-integration:
    name: Backend — Integration Tests
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request' && github.base_ref == 'main'
    needs: backend-unit
    defaults:
      run:
        working-directory: backend
    env:
      TESTING: "true"
      DATABASE_URL: "sqlite+aiosqlite:///:memory:"
      OLLAMA_BASE_URL: "http://localhost:11434"
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
      - name: Install dependencies
        run: pip install ".[dev]"
      - name: pytest integration
        run: pytest tests/integration/ -v --tb=short --cov=app --cov-report=term-missing

  frontend-e2e:
    name: Frontend — E2E (Playwright)
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request' && github.base_ref == 'main'
    defaults:
      run:
        working-directory: frontend
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
          cache-dependency-path: frontend/package-lock.json
      - name: Install dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Run Playwright E2E tests
        run: npx playwright test --project=chromium

  coverage-upload:
    name: Coverage Upload
    runs-on: ubuntu-latest
    if: github.event_name == 'pull_request' && github.base_ref == 'main'
    needs: [backend-unit, backend-integration, frontend-unit, frontend-e2e]
    steps:
      - uses: actions/checkout@v4
      - name: Upload coverage to Codecov
        uses: codecov/codecov-action@v4
        with:
          token: ${{ secrets.CODECOV_TOKEN }}
          fail_ci_if_error: true
```

### CI job summary

| Job | Trigger | What it does |
|---|---|---|
| `backend-lint` | Every push | ruff check, ruff format check, mypy |
| `backend-unit` | Every push | pytest `tests/unit/` with coverage |
| `frontend-lint` | Every push | eslint, prettier format check |
| `frontend-unit` | Every push | Vitest unit test suite with coverage |
| `backend-integration` | PR to main only (after `backend-unit`) | pytest `tests/integration/` against in-memory SQLite |
| `frontend-e2e` | PR to main only | Playwright Chromium E2E tests |
| `coverage-upload` | PR to main only (after all tests) | Uploads combined coverage to Codecov |

The four push-triggered jobs run in parallel. A PR to `main` additionally requires `backend-integration`, `frontend-e2e`, and `coverage-upload` to pass before merging.

---

## Recommended Developer Workflow

### First-time setup

```bash
# 1. Clone the repository
git clone <repo-url> ai-orchestration-platform
cd ai-orchestration-platform

# 2. Install pre-commit hooks (one-time)
pre-commit install

# 3. Copy environment variable examples
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# 4. Pull an Ollama model (Ollama must be installed locally or running in Docker)
ollama pull llama3

# 5. Start the full development stack
make dev
```

### Day-to-day development

```bash
# 1. Pull latest main and create a feature branch
git checkout main && git pull
git checkout -b phase1/backend/my-feature

# 2. Start the dev stack (if not already running)
make dev

# 3. Edit source files — hot reload handles the rest
#    Backend: backend/app/**
#    Frontend: frontend/src/**

# 4. Run unit tests locally before committing
make test

# 5. Run linters (pre-commit will also catch these)
make lint

# 6. Commit — pre-commit hooks fire automatically
git add backend/app/services/my_service.py
git commit -m "feat: add my service"

# 7. Push and open a PR
git push -u origin phase1/backend/my-feature
# Then open a PR via GitHub UI or gh CLI
```

### Working without Docker (advanced)

If you need to run services natively (e.g., for faster iteration or debugging):

```bash
# Backend
cd backend
python -m venv .venv && source .venv/bin/activate
pip install ".[dev]"
uvicorn app.main:app --reload --port 8000

# Frontend (separate terminal)
cd frontend
npm install
npm run dev

# Ollama (separate terminal or system service)
ollama serve
```

When running natively, set `OLLAMA_BASE_URL=http://localhost:11434` in `backend/.env` (the Docker internal hostname `ollama` will not resolve outside of Docker Compose).

### Debugging tips

- **Backend logs**: `make logs` or `docker compose logs -f backend`
- **Frontend HMR not updating**: check that the `./frontend/src` volume mount is active (`docker compose ps`)
- **Ollama model not found**: run `ollama pull <model-name>` and restart the `ollama` container
- **Database reset**: `make clean` removes the `backend-db` volume; next `make dev` creates a fresh database
- **Pre-commit hook failure**: read the error output, fix the issue, then `git add` the changed files and retry `git commit`
- **E2E tests locally**: ensure `make dev` is running first, then run `make e2e` in a separate terminal
