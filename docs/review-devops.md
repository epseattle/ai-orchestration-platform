# DevOps Agent Cross-Review

**Author**: DevOps Agent
**Date**: 2026-03-30
**Phase**: 0 — Architecture cross-agent review round
**Documents reviewed**: ARCHITECTURE.md, ADR/001-stack.md, ADR/002-data-model.md, ADR/003-streaming.md, docs/backend-spike.md, docs/sqlite-schema.md, docs/ui-wireframe.md, docs/api-contract-feedback.md, docs/local-dev-stack.md, docs/monorepo-layout.md, docs/testing-strategy.md, README.md

---

## Conflicts Found

### Conflict 1: `adapters/` directory missing from monorepo-layout.md

**What backend-spike.md says**: The Backend Lead places the Ollama client at `backend/app/adapters/ollama_client.py` and the exception hierarchy at `backend/app/adapters/ollama_exceptions.py`. The sqlite-schema.md alembic env excerpt also imports from `app.models.*` and `app.adapters`.

**What monorepo-layout.md says**: The layout does not include an `adapters/` directory under `backend/app/`. Instead it has `services/ollama.py` doing the Ollama adapter work.

**Impact**: The Backend Lead will create `backend/app/adapters/` as the Ollama client layer. The DevOps directory tree does not reflect this, which means new contributors reading `monorepo-layout.md` will have an incorrect mental model of the codebase.

**Proposed resolution**: Add `backend/app/adapters/` to `monorepo-layout.md` with entries for `ollama_client.py`, `ollama_exceptions.py`, and `__init__.py`. Retain `services/` for the higher-level `agent_engine.py`, `export.py`, and `session_service.py` business logic layer. The two directories serve distinct purposes: `adapters/` is the external-service boundary, `services/` is internal orchestration.

---

### Conflict 2: `alembic/` directory missing from monorepo-layout.md

**What sqlite-schema.md says**: Section 4 ("Migration Strategy") uses Alembic from Phase 1, provides `backend/alembic/env.py` code, and specifies the `alembic revision --autogenerate` workflow. It also references `make dev-db` to apply migrations.

**What ADR-002 says**: ADR-002 originally designated `SQLModel.metadata.create_all(engine)` as the Phase 1 migration approach, with Alembic deferred to Phase 2. However the Backend Lead's sqlite-schema.md (the later, more detailed document) overrides this and adopts Alembic in Phase 1.

**What monorepo-layout.md says**: No `alembic/` directory is present in the tree. The `db/` layer only has `engine.py` and `session.py`.

**Impact**: Alembic generates `alembic/`, `alembic/versions/`, and `alembic.ini` at the repository root or backend root. These are structural elements that affect CI (migrations must run before tests), `.gitignore`, and the `Makefile`.

**Proposed resolution**: Add `backend/alembic/` with `env.py`, `script.py.mako`, and `versions/` to `monorepo-layout.md`. Add `backend/alembic.ini` to the root listing. Note also that ADR-002 is now outdated with respect to the migration strategy — see Proposed Changes to ARCHITECTURE.md.

---

### Conflict 3: `make dev-db` target missing from local-dev-stack.md and Makefile sketch

**What sqlite-schema.md says**: "For local development, `make dev-db` applies all pending migrations against `local.db`."

**What local-dev-stack.md says**: The Makefile sketch does not define a `dev-db` target. The only database-related operation is `make clean` (which removes the volume).

**Impact**: Developers have no documented command to initialise or upgrade the schema after pulling new migration files. This is a practical blocker — someone who runs `git pull` after a migration is added will see SQLAlchemy errors with no clear recovery path documented.

**Proposed resolution**: Add `make dev-db` target to the Makefile sketch in `local-dev-stack.md`:
```makefile
dev-db:
	docker compose run --rm backend alembic upgrade head
```
Also add `make db-migrate` for generating new revision files, and `make db-downgrade` for rollback during development.

---

### Conflict 4: Environment variable names do not match backend-spike.md `config.py`

**What backend-spike.md (Section 6) says**: The `Settings` class uses the prefix `APP_` (i.e., `class Config: env_prefix = "APP_"`). This means the actual environment variable names are:
- `APP_OLLAMA_BASE_URL`
- `APP_OLLAMA_CONNECT_TIMEOUT`
- `APP_OLLAMA_READ_TIMEOUT`
- `APP_DEFAULT_MODEL`
- `APP_DEFAULT_TEMPERATURE`
- `APP_DEFAULT_NUM_CTX`

**What local-dev-stack.md says**: The environment variable table lists:
- `DATABASE_URL`
- `OLLAMA_BASE_URL`
- `OLLAMA_DEFAULT_MODEL`
- `LOG_LEVEL`
- `CORS_ORIGINS`

None of these have the `APP_` prefix. The names also differ: `OLLAMA_DEFAULT_MODEL` vs `APP_DEFAULT_MODEL`, `DATABASE_URL` vs `APP_DATABASE_URL`.

**What sqlite-schema.md (Section 5) says**: The DB path env var is `APP_DATABASE_URL` (value `sqlite+aiosqlite:///./local.db`). The `database.py` code uses `settings.database_url`, and the `config.py` in sqlite-schema.md Section 6 would produce `APP_DATABASE_URL` given the `APP_` prefix convention.

**Impact**: If developers copy `backend/.env.example` using the names in `local-dev-stack.md`, the application will ignore all of them because pydantic-settings will look for `APP_*` variables. The application will silently fall back to defaults — pointing at `http://localhost:11434` for Ollama (correct in Docker context only by accident if the default is changed) and using incorrect DB paths.

**Proposed resolution**: Update the environment variable table in `local-dev-stack.md` to match the `APP_` prefix convention and align names exactly with `config.py`. The corrected table should be:

| Variable | Default | Description |
|---|---|---|
| `APP_OLLAMA_BASE_URL` | `http://ollama:11434` | Ollama service URL (Docker internal hostname) |
| `APP_OLLAMA_CONNECT_TIMEOUT` | `5.0` | Seconds before connect fails |
| `APP_OLLAMA_READ_TIMEOUT` | `180.0` | Seconds for streaming read (generous for cold model loads) |
| `APP_DEFAULT_MODEL` | `llama3` | Default Ollama model name |
| `APP_DEFAULT_TEMPERATURE` | `0.7` | Default generation temperature |
| `APP_DEFAULT_NUM_CTX` | `4096` | Default context window size |
| `APP_DATABASE_URL` | `sqlite+aiosqlite:////app/data/local.db` | SQLite connection string |
| `APP_LOG_LEVEL` | `info` | uvicorn log level |
| `APP_CORS_ORIGINS` | `http://localhost:5173` | Comma-separated allowed CORS origins |
| `APP_DB_ECHO` | `false` | SQLAlchemy query logging (set `true` to debug SQL) |

---

### Conflict 5: `e2e/` directory missing from monorepo-layout.md

**What testing-strategy.md (Section 4.2) says**: Playwright E2E tests live in `frontend/e2e/` with sub-directories `pages/`, `fixtures/`, `flows/`, and files `global.setup.ts`, `global.teardown.ts`. The `playwright.config.ts` is at the frontend root.

**What monorepo-layout.md says**: No `e2e/` directory appears anywhere in the tree. The `frontend/` listing ends at `tailwind.config.ts`. There is no `playwright.config.ts` entry.

**Impact**: New contributors will not know where to put E2E tests or that Playwright configuration exists. The CI workflow also references Playwright without a corresponding directory in the layout document.

**Proposed resolution**: Add to `monorepo-layout.md` under `frontend/`:
```
│   ├── e2e/                        # Playwright E2E test suite
│   │   ├── pages/                  # Page Object Model classes
│   │   ├── fixtures/               # Shared Playwright fixtures
│   │   ├── flows/                  # E2E test specs (E2E-01.spec.ts, etc.)
│   │   ├── global.setup.ts         # Suite-level seed data and health checks
│   │   └── global.teardown.ts      # Suite-level cleanup
│   ├── playwright.config.ts        # Playwright configuration
```
Also add `frontend/src/tests/` to reflect the Vitest unit/component test structure QA defines (with `mocks/`, `components/`, `hooks/`, `lib/`, `setup.ts`).

---

### Conflict 6: CI workflow in local-dev-stack.md does not cover all test tiers QA specifies

**What testing-strategy.md (Section 5.1) says**: The QA Agent specifies this workflow structure:

- Every push: lint, backend-unit-tests, frontend-unit-tests, backend-integration-tests (after unit)
- PR to main only: e2e-tests (after integration), coverage-report

Specific commands from testing-strategy.md Section 5.2 and 5.3:
- Backend unit: `pytest backend/tests/unit/ --cov=backend --cov-report=term-missing`
- Frontend unit: `pnpm --filter frontend test --run --coverage`
- Backend integration: `pytest backend/tests/integration/ --cov=backend --cov-append`
- E2E: `playwright test --project=chromium`
- Coverage gate: upload to Codecov with `CODECOV_TOKEN`

**What local-dev-stack.md CI workflow says**: Only four jobs exist:
- `backend-lint` (ruff, mypy)
- `backend-test` (runs `pytest tests/ -v --tb=short` — does not separate unit from integration)
- `frontend-lint` (eslint, prettier)
- `frontend-test` (runs `npm run test -- --run` — no coverage flags)

Missing entirely:
- Separate `backend-unit-tests` and `backend-integration-tests` jobs (QA requires different triggers)
- E2E test job (`playwright test`) on PR to main
- Coverage enforcement (`--cov-fail-under` or Codecov upload)
- `TESTING`, `OLLAMA_BASE_URL`, `DATABASE_URL` CI environment variables (QA Section 5.6)
- The `pnpm` package manager (QA's commands use `pnpm`; local-dev-stack.md uses `npm`)

**Impact**: The CI workflow as written will not enforce the QA Agent's coverage gates or run E2E tests. The `make test` target and CI workflow conflate unit and integration tests, which QA explicitly separates to allow different triggers and timeouts.

**Proposed resolution**: Expand the `.github/workflows/ci.yml` sketch in `local-dev-stack.md` to match QA's five-job structure. Add a `playwright` job gated on `pull_request` to `main` only. Add coverage flags to pytest and Vitest commands. Add the required CI environment variables block. Resolve the `npm` vs `pnpm` discrepancy (see Gap 3 below).

---

### Conflict 7: Makefile `test` target does not cover Playwright

**What testing-strategy.md (Appendix A) says**: Three test commands are defined:
- `pytest --cov=backend --cov-report=term-missing -v` (backend)
- `pnpm test --run --coverage` (frontend Vitest)
- `pnpm exec playwright test --project=chromium` (E2E)

**What local-dev-stack.md Makefile sketch says**: The `test` target only runs:
```makefile
test:
    docker compose run --rm backend pytest tests/ -v
    docker compose run --rm frontend npm run test
```
There is no `make e2e` target. Playwright tests are not runnable via Make.

**Proposed resolution**: Add the following targets to the Makefile sketch:
```makefile
e2e:
    docker compose run --rm frontend npx playwright test --project=chromium

e2e-ui:
    docker compose run --rm frontend npx playwright test --ui

test-all: test e2e
```
Update the `test` target to include coverage flags, and add `make e2e` to the Make target table in `local-dev-stack.md`.

---

### Conflict 8: Docker Compose `ollama` service does not specify GPU pass-through

**What backend-spike.md (Section 4.4) says**: "A cold model load (first request after `ollama serve`) can take 10–60 seconds depending on hardware and model size." This implies GPU acceleration is important for usable performance.

**What local-dev-stack.md says**: The `ollama` service entry notes "GPU: Optional — Ollama auto-detects NVIDIA/Apple Silicon" but provides no Docker Compose YAML for enabling GPU pass-through.

**What is actually required**: For NVIDIA GPU pass-through in Docker Compose, the service requires:
```yaml
ollama:
  image: ollama/ollama:latest
  deploy:
    resources:
      reservations:
        devices:
          - driver: nvidia
            count: all
            capabilities: [gpu]
```
Without this configuration, Docker will not pass the GPU through even if the NVIDIA Container Toolkit is installed, and Ollama will fall back to CPU-only inference, making models unusably slow in Docker.

**Proposed resolution**: Add a `docker-compose.gpu.yml` override file (documented in `local-dev-stack.md`) that developers on NVIDIA Linux machines can layer with `docker compose -f docker-compose.yml -f docker-compose.gpu.yml up`. Add a `make dev-gpu` Makefile target that applies this override. Document Apple Silicon GPU behaviour separately: on macOS, Ollama's native Metal acceleration works automatically without Docker GPU pass-through because the recommended pattern on Apple Silicon is to run `ollama serve` natively (outside Docker) and point the backend container at `http://host.docker.internal:11434`.

---

### Conflict 9: Data model in sqlite-schema.md substantially diverges from ARCHITECTURE.md and ADR-002

**What ARCHITECTURE.md and ADR-002 say**: Three tables — `Agent`, `Session`, `Message` — with `Agent` containing `temperature`, `context_length`, `top_p` directly, and `Session` having a direct `agent_id` FK.

**What sqlite-schema.md says**: Five tables — `agent`, `session`, `message`, `model_config`, `session_agent`. The Backend Lead has:
- Extracted model parameters into a separate `model_config` table (agents reference it via FK)
- Added a `session_agent` join table (supporting multi-agent sessions and pipeline ordering)
- Added soft-delete (`is_deleted`, `deleted_at`) to all tables
- Added a `position` column to `message` (replacing timestamp-based ordering)
- Made `Session` independent of `Agent` (agents join via `session_agent`)

This is a significant schema expansion beyond what ARCHITECTURE.md and ADR-002 sanction. The DevOps layer (migrations, CI DB setup, test fixtures) will need to support all five tables, not three.

**Impact on DevOps work**: The `make dev-db` migration command becomes more important. Test fixture creation becomes more complex (need `model_config` before `agent`, need `session_agent` to link them). The coverage exclusion path in `pyproject.toml` should exclude `backend/migrations/` not `backend/alembic/` (the QA config says `backend/migrations/*` but Alembic uses `backend/alembic/versions/`).

**Proposed resolution**: This conflict requires the Architect to rule whether the Backend Lead's schema expansion is approved or should revert to ADR-002's simpler three-table design. As the DevOps Agent, I flag this as a Level 2 issue requiring human review before Phase 1 begins. I will update monorepo-layout.md to reflect the five-table model once approved. I also note a discrepancy in the coverage omit path between testing-strategy.md (`backend/migrations/*`) and Alembic's actual directory (`backend/alembic/versions/`) — the `pyproject.toml` config must use the correct path.

---

### Conflict 10: WebSocket event type names differ between backend-spike.md, ADR-003, and api-contract-feedback.md

**What ADR-003 and backend-spike.md say**: Backend emits `stream_start`, then token events, then `stream_end` or error. The backend-spike.md router uses `"type": "stream_start"` and `"type": "stream_end"`.

**What api-contract-feedback.md (Frontend Lead, Section 3.2) says**: Event type names are `stream_start`, `stream_token`, `stream_end`, `stream_error`, `ping`.

**What ADR-003 says**: Event names are `token`, `done`, `error`, `pong`.

These are three different naming conventions for the same protocol. The CI integration tests and E2E stubs (testing-strategy.md Section 4.5 — "stub server returning deterministic NDJSON") will fail if they are coded against one set of names but the implementation uses another.

**Impact on DevOps**: The CI stub Ollama adapter (`StubOllamaAdapter`, toggled by `TESTING=true` env var as QA specifies) must emit the agreed event types. The local-dev-stack.md does not define `TESTING` as a supported environment variable.

**Proposed resolution**: Add `TESTING` to the backend environment variable table in `local-dev-stack.md`. The Architect must resolve the event type naming before Phase 1 backend work begins. I adopt the Frontend Lead's naming convention (`stream_start`, `stream_token`, `stream_end`, `stream_error`, `ping`) as it is the most complete and was written last with knowledge of all prior documents.

---

### Conflict 11: README.md quick start omits `cp .env.example` steps required by local-dev-stack.md

**What local-dev-stack.md (First-time setup) says**: Setup requires:
```bash
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env
```

**What README.md Quick Start says**: The quick start section has only three steps: clone, `pre-commit install`, `make dev`. The `.env` copy step is absent.

**Impact**: A developer following the README quick start will start the stack without any `.env` files. Docker Compose will use container defaults for all variables, which may work in some configurations but will fail if `backend/.env.example` contains required variables with no defaults (e.g., a future `APP_SECRET_KEY`). It also means developers do not know they are supposed to have `.env` files.

**Proposed resolution**: Update `README.md` Quick Start to add the `.env` copy step between `pre-commit install` and `make dev`:
```bash
# 3. Copy environment variable examples
cp backend/.env.example backend/.env
cp frontend/.env.example frontend/.env

# 4. Start the full development stack
make dev
```

---

### Conflict 12: `backend/tests/` structure in monorepo-layout.md does not match testing-strategy.md

**What testing-strategy.md (Section 2.5) says**: Tests are organised as:
```
backend/tests/
  unit/
    test_agent_service.py
    test_session_service.py
    test_message_service.py
    test_ollama_adapter.py
    test_context_builder.py
  integration/
    test_agents_router.py
    test_sessions_router.py
    test_ws_streaming.py
  conftest.py
```

**What monorepo-layout.md says**: Tests are a flat structure:
```
backend/tests/
  conftest.py
  test_agents.py
  test_sessions.py
  test_messages.py
  test_ollama.py
```
No `unit/` or `integration/` sub-directories. The flat layout contradicts QA's requirement to run unit and integration tests with separate `pytest` invocations and separate CI triggers.

**Proposed resolution**: Update `monorepo-layout.md` to use the `unit/` and `integration/` sub-directory structure QA specifies. Update the `test` Makefile target to invoke `pytest tests/unit/` for the fast test run and add a separate `make test-integration` target for the slower integration suite.

---

## Gaps Found

### Gap 1: No `backend/.env.example` or `frontend/.env.example` defined

Neither `monorepo-layout.md` nor `local-dev-stack.md` includes the `.env.example` files in the directory tree, even though `local-dev-stack.md` instructs developers to copy them. These files must be committed to source control (they contain variable names with safe placeholder values, never real secrets). The DevOps Agent must define and commit them before Phase 1 begins. The content should match the corrected environment variable table from Conflict 4.

### Gap 2: No `pyproject.toml` coverage path alignment

`testing-strategy.md` Section 2.4 specifies:
```toml
[tool.coverage.run]
omit = ["backend/tests/*", "backend/migrations/*"]
```
But the Backend Lead uses Alembic, which places migrations at `backend/alembic/versions/`, not `backend/migrations/`. The DevOps Agent must ensure the `pyproject.toml` template (or the CI configuration) uses the correct omit path: `backend/alembic/*`.

### Gap 3: `npm` vs `pnpm` inconsistency

`local-dev-stack.md` uses `npm ci` and `npm run test` throughout the CI workflow. `testing-strategy.md` Appendix A uses `pnpm test`, `pnpm exec playwright test`, and `pnpm --filter frontend test`. The Frontend Lead's Dockerfile and package scripts have not been reviewed here, but the package manager choice affects the CI `cache-dependency-path` setting (`package-lock.json` for npm vs `pnpm-lock.yaml` for pnpm). The DevOps Agent must confirm the package manager with the Frontend Lead and standardise all references in `local-dev-stack.md` and the CI workflow.

### Gap 4: No Playwright installation step in CI workflow

The `frontend-test` CI job in `local-dev-stack.md` installs npm dependencies but does not install Playwright browsers. Playwright requires a separate installation step:
```bash
npx playwright install --with-deps chromium
```
This is missing from both the CI workflow sketch and the Make target for E2E tests. Without it, `playwright test` will fail in a fresh CI environment.

### Gap 5: No `TESTING` environment variable defined for CI stub adapter

`testing-strategy.md` (Section 4.5) specifies that `TESTING=true` causes the backend to swap the real Ollama adapter for a stub. `local-dev-stack.md` does not document this variable in either the backend environment variable table or the CI environment variables section. The DevOps Agent must add it to both places and ensure the E2E CI job sets `TESTING=true` in its environment.

### Gap 6: No `make db-migrate` or `make db-downgrade` targets

The Backend Lead uses Alembic for migrations but only `make dev-db` (apply migrations) is mentioned in `sqlite-schema.md`. Developers need commands to generate new migration files and to roll back. The Makefile should include:
- `make db-migrate` — `alembic revision --autogenerate -m "$(MSG)"`
- `make db-downgrade` — `alembic downgrade -1`
These are missing from the current Makefile sketch.

### Gap 7: No `openapi.yaml` file location in monorepo-layout.md

`api-contract-feedback.md` (Section 6) specifies a docs/openapi.yaml as the API source of truth, with `frontend/src/api/schema.d.ts` as the generated output. `monorepo-layout.md` does not include `docs/openapi.yaml` in the `docs/` listing, and the `frontend/src/api/` directory (with `schema.d.ts` and `client.ts`) is not in the tree. The DevOps Agent must add these to the layout and document the generation step (`npx openapi-typescript docs/openapi.yaml --output frontend/src/api/schema.d.ts`) as a Make target (`make generate-client`) and as a CI step that validates the generated client is up to date.

### Gap 8: No `docker-compose.override.yml` or GPU variant documented

As noted in Conflict 8, there is no documented path for GPU-accelerated development. This is a gap that blocks developers on NVIDIA hardware from using GPU inference efficiently. The DevOps Agent must create `docker-compose.gpu.yml` and document it.

### Gap 9: No `ADR/003-streaming.md` reference in monorepo-layout.md ADR listing

`monorepo-layout.md` lists the ADR directory as containing only `001-stack.md` and `002-data-model.md`. ADR/003-streaming.md exists but is not in the layout document. This is a minor documentation gap but inconsistency nonetheless.

### Gap 10: No Codecov token or coverage badge setup

`testing-strategy.md` (Section 5.3) requires a `CODECOV_TOKEN` GitHub secret and coverage upload step. `local-dev-stack.md` does not mention Codecov at all, does not document the required GitHub secret, and does not include the upload step in the CI workflow sketch. The DevOps Agent must add a `coverage-report` job to the CI workflow and document the `CODECOV_TOKEN` secret in `local-dev-stack.md`.

---

## Approvals

### Approval 1: Three-service Docker Compose architecture

The Backend Lead's architecture (FastAPI + SQLite backend, Vite frontend, Ollama as a sidecar service) is well-suited to a Docker Compose setup. The port assignments (8000, 5173, 11434) are reasonable and do not conflict with common developer tools. I adopt these as defined and endorse keeping Ollama in Docker Compose as the default even though native-Ollama is recommended for Apple Silicon performance (both paths are valid and should be documented).

### Approval 2: Named Docker volumes for persistence

The Backend Lead's preference for persistent SQLite across container restarts (using a named Docker volume) aligns with good local development practice. The `make clean` target's use of `docker compose down -v` as the explicit "full reset" is the correct pattern. I endorse this and have already reflected it in `local-dev-stack.md`.

### Approval 3: `httpx.AsyncClient` as a shared lifespan-managed instance

The Backend Lead's recommendation to manage `httpx.AsyncClient` as a FastAPI lifespan resource (rather than creating one per request) is the correct approach. This has no direct DevOps implications but I note it is consistent with production readiness. The pattern also makes the service injectable for testing, which aligns with QA's transport-level mocking strategy.

### Approval 4: Pre-commit hook set (with exceptions noted in proposed changes)

The `black` + `ruff` + `mypy` + `eslint` + `prettier` hook set in `.pre-commit-config.yaml` is appropriate for this stack. The hooks are correctly scoped to their respective directories (`^backend/`, `^frontend/`). I endorse this configuration with the addition of an `openapi-spec-validator` hook (see Proposed Changes below).

### Approval 5: QA test pyramid structure

The QA Agent's three-tier structure (unit with Vitest/pytest, integration with httpx/MSW, E2E with Playwright) is sound and matches ADR-001's testing stack selection. The separation of unit tests (every push) from E2E tests (PR to main only) is the correct tradeoff between fast feedback and thorough validation. I endorse this and will reflect it in the CI workflow.

### Approval 6: Frontend Lead's cursor-based pagination requirement

The Frontend Lead's insistence on cursor-based pagination from day one is the right call. From a DevOps perspective, this prevents a breaking API change that would require coordinated deployment. I note this requires no additional infrastructure but should be verified in the OpenAPI spec.

### Approval 7: OpenAPI-first approach

The Frontend Lead's recommendation to define `docs/openapi.yaml` before writing backend code and generate the TypeScript client from it is sound engineering practice. From a DevOps perspective, this enables an `openapi-spec-validator` pre-commit hook and a CI step that verifies the generated client is current. I fully endorse this approach and will add supporting infrastructure.

---

## Proposed Changes to Your Own Documents

### Changes to `monorepo-layout.md`

1. **Add `backend/app/adapters/` directory**:
   ```
   │   │   ├── adapters/               # External service boundary (Ollama HTTP client)
   │   │   │   ├── __init__.py
   │   │   │   ├── ollama_client.py    # httpx streaming client for /api/chat, /api/generate
   │   │   │   └── ollama_exceptions.py # OllamaError hierarchy (ConnectionError, TimeoutError, etc.)
   ```

2. **Add `backend/alembic/` directory**:
   ```
   │   ├── alembic/                    # Alembic migration scripts
   │   │   ├── env.py                  # Migration environment (imports all SQLModel models)
   │   │   ├── script.py.mako          # Migration file template
   │   │   └── versions/               # Auto-generated migration revision files
   │   ├── alembic.ini                 # Alembic configuration (DB URL, script location)
   ```

3. **Add `backend/app/config.py`**:
   ```
   │   │   ├── config.py               # pydantic-settings Settings class (APP_ prefix)
   ```
   (This was referenced in backend-spike.md but absent from the layout.)

4. **Update `backend/tests/` to use `unit/` and `integration/` sub-directories** per QA spec.

5. **Add `frontend/e2e/` directory** with `pages/`, `fixtures/`, `flows/`, `global.setup.ts`, `global.teardown.ts`.

6. **Add `frontend/playwright.config.ts`** to the frontend root listing.

7. **Add `frontend/src/tests/` directory** with `mocks/`, `components/`, `hooks/`, `lib/`, `setup.ts`.

8. **Add `frontend/src/api/` directory**:
   ```
   │   │   ├── api/                    # Generated API client
   │   │   │   ├── schema.d.ts         # Generated TypeScript types from openapi.yaml (do not edit)
   │   │   │   └── client.ts           # Thin wrapper around openapi-fetch
   ```

9. **Add `docs/openapi.yaml`** to the `docs/` listing.

10. **Add `ADR/003-streaming.md`** to the ADR listing.

11. **Add `backend/.env.example` and `frontend/.env.example`** to root-level listing.

12. **Correct the generated SQLite database path**: Currently listed as `backend/app.db` but sqlite-schema.md and local-dev-stack.md both point to a volume-mounted path. Clarify that `local.db` lives at the backend root (or in the Docker volume) and `test.db` is created by pytest in the working directory.

---

### Changes to `local-dev-stack.md`

1. **Correct all environment variable names** to use the `APP_` prefix as defined by `config.py` in backend-spike.md. Add missing variables: `APP_OLLAMA_CONNECT_TIMEOUT`, `APP_OLLAMA_READ_TIMEOUT`, `APP_DEFAULT_TEMPERATURE`, `APP_DEFAULT_NUM_CTX`, `APP_DB_ECHO`, `TESTING`.

2. **Add `make dev-db`, `make db-migrate`, `make db-downgrade`, `make e2e`, `make e2e-ui`, `make test-integration`, `make test-all`, `make generate-client` targets** to the Makefile sketch and target table.

3. **Expand the CI workflow** to match QA's five-job structure: separate `backend-unit-tests` and `backend-integration-tests` jobs with different trigger conditions (all pushes vs. PR to main only), add the `e2e-tests` job (PR to main only), add a `coverage-report` job with Codecov upload.

4. **Add Playwright browser installation step** to the E2E CI job.

5. **Add a CI environment variables section** documenting all variables the CI workflow injects (DATABASE_URL, OLLAMA_BASE_URL, TESTING, CODECOV_TOKEN, CI).

6. **Add `docker-compose.gpu.yml` override documentation** and a `make dev-gpu` target for NVIDIA GPU users.

7. **Document Apple Silicon GPU behaviour**: recommend running `ollama serve` natively on macOS and setting `APP_OLLAMA_BASE_URL=http://host.docker.internal:11434` in `backend/.env`.

8. **Resolve `npm` vs `pnpm`** after confirming with Frontend Lead. Update all CI commands and Makefile commands consistently.

9. **Add an `openapi-spec-validator` pre-commit hook** to the `.pre-commit-config.yaml` section:
   ```yaml
   - repo: https://github.com/python-openapi/openapi-spec-validator
     rev: 0.7.1
     hooks:
       - id: openapi-spec-validator
         files: ^docs/openapi\.yaml$
   ```

10. **Update the README quick start** to include the `.env` copy step (see Conflict 11).

---

### Changes to `README.md`

1. **Add `.env` copy step** to the Quick Start section between `pre-commit install` and `make dev`.

2. **Add `make e2e` to the Available Make Targets table**.

3. **Add a note about GPU acceleration** with a link to `docs/local-dev-stack.md` for the GPU setup instructions.

4. **Add `docs/openapi.yaml`** to the Documentation table.

---

## Proposed Changes to ARCHITECTURE.md

### 1. Update the data model section to reflect Backend Lead's five-table schema

The current ARCHITECTURE.md data model section shows three tables (Agent, Session, Message) with parameters directly on Agent. The Backend Lead's sqlite-schema.md defines five tables with `model_config` extracted and a `session_agent` join table. ARCHITECTURE.md should be updated to match whichever schema the Architect approves (this is a Level 2 decision). At minimum, add a note: "Data model expanded in sqlite-schema.md — see that document for the authoritative Phase 1 schema."

### 2. Update the Component Breakdown to include `adapters/`

The backend section lists `Services (app/services/)` as the home for `ollama.py`. The Backend Lead has placed this in `app/adapters/` instead, reserving `services/` for higher-level orchestration. Update the Component Breakdown:

- Under `Services (app/services/)`: remove `ollama.py`, retain `agent_engine.py`
- Add new entry: `Adapters (app/adapters/)`: `ollama_client.py` (Ollama HTTP streaming adapter), `ollama_exceptions.py` (error hierarchy)

### 3. Add note on Alembic adoption in Phase 1

ADR-002 deferred Alembic to Phase 2, but the Backend Lead's sqlite-schema.md adopts it in Phase 1. ARCHITECTURE.md's "Key Constraints" section or the data model section should acknowledge this change: "Phase 1 uses Alembic for schema migrations (bootstrapped from SQLModel metadata). `SQLModel.metadata.create_all()` is not used in production — Alembic is the sole migration path."

### 4. Clarify WebSocket event type names

The streaming architecture diagram uses `type: "token"`, `type: "done"`, `type: "error"` (ADR-003 naming). The Frontend Lead defines `stream_token`, `stream_end`, `stream_error` (more specific names). ARCHITECTURE.md should be updated to use the agreed canonical names once the Architect resolves the naming conflict (see Conflict 10). The event type names should match the discriminated union in the TypeScript client to avoid confusion.

### 5. Add `adapters/` to the directory sketch

The ASCII block diagram of the backend component in ARCHITECTURE.md does not show the adapters layer. It should be updated to show:
```
│  ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
│  │  REST    │ │    WS    │ │  Agent      │  │
│  │  Routers │ │ Endpoint │ │  Engine     │  │
│  └──────────┘ └──────────┘ └──────┬──────┘  │
│  ┌──────────────────────────────┐  │         │
│  │  Adapters (Ollama httpx)     │◄─┘         │
│  └──────────────────────────────┘            │
│  ┌──────────────────────────────┐            │
│  │      SQLite (SQLModel)       │            │
│  └──────────────────────────────┘            │
```
