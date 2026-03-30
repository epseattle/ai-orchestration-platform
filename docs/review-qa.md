# QA Agent Cross-Review

**Author**: QA Agent
**Phase**: 0 — Architecture Gate Review
**Date**: 2026-03-30
**Status**: Final — for Architect review

This document records every conflict, gap, and inconsistency discovered during a cross-agent review of all Phase 0 deliverables against `testing-strategy.md`. All referenced documents were read in full before writing.

---

## Conflicts Found

### CONFLICT-01: WebSocket event type names clash between testing-strategy.md and api-contract-feedback.md / backend-spike.md

**What testing-strategy.md says**:
Section 2.2 (WebSocket Streaming) tests for these server-to-client frames:
```
{"type": "token", "content": "..."}
{"type": "done"}
{"type": "error", "detail": "..."}
```
Section 3.2 (useWebSocket hook tests) also refers to `{"type":"token"}` and `{"type":"done"}`.

**What api-contract-feedback.md says** (§3.2, the agreed protocol):
```
{"type": "stream_start", ...}
{"type": "stream_token", "token": "...", ...}
{"type": "stream_end", "content": "...", "tokens_used": N, ...}
{"type": "stream_error", "error_code": "...", "message": "...", ...}
{"type": "ping", ...}
```

**What backend-spike.md says** (§3.3, the actual router implementation):
The router emits `stream_start` and `stream_end` (matching the Frontend Lead's contract). The token event uses `{"type": "token", "content": token}` which partially conflicts with the Frontend Lead's `stream_token` name.

**Impact**: Integration tests and frontend hook tests written against `token`/`done` will fail against the real backend. All three documents use different type names for the same events, meaning no two documents fully agree.

**Proposed resolution**: The authoritative event names must be settled before Phase 1 implementation. Recommendation: adopt api-contract-feedback.md's five-type discriminated union (`stream_start`, `stream_token`, `stream_end`, `stream_error`, `ping`) as the canonical contract, since it was the most complete and was written as an explicit API contract review. backend-spike.md's router code must be updated, and testing-strategy.md must update all test assertions to match. An ADR covering the final WS protocol should be created (ADR-004).

---

### CONFLICT-02: testing-strategy.md mocks /api/generate but backend-spike.md uses /api/chat as primary endpoint

**What testing-strategy.md says** (§2.3, Mock Ollama Server):
```python
respx_mock.post("http://localhost:11434/api/generate").mock(...)
```
The Ollama unit test fixture mocks `/api/generate` exclusively and calls the function `stream_completion()`.

**What backend-spike.md says** (§1.2 and §7):
`/api/chat` is the primary endpoint for this project. `/api/generate` is retained only for one-shot utility calls (title generation, summarization). The main streaming function is named `stream_chat()`, not `stream_completion()`. The Backend Lead explicitly documents that `/api/generate` is NOT used for the chat adapter.

**Impact**: The mock Ollama fixture in testing-strategy.md targets the wrong HTTP path. A unit test written with `respx_mock.post(".../api/generate")` will not intercept calls made by `stream_chat()`, which POSTs to `/api/chat`. Tests would either fail (if `respx` raises on unmatched requests) or silently not intercept the call.

**Proposed resolution**: Update testing-strategy.md to change the mock target from `/api/generate` to `/api/chat`. Update the function name reference from `stream_completion()` to `stream_chat()`. The `/api/generate` mock should still be added as a separate fixture for utility call tests, but it must not be the primary adapter fixture. See "Proposed Changes to testing-strategy.md" section.

---

### CONFLICT-03: testing-strategy.md uses respx transport mocking; backend-spike.md uses httpx.AsyncBaseTransport

**What testing-strategy.md says** (§2.3):
Uses `respx` library (`respx_mock` pytest fixture) as the "preferred" approach for unit tests of the adapter.

**What backend-spike.md says** (§5, testing pattern):
The Backend Lead chose `httpx.AsyncBaseTransport` (a `FakeTransport` class pattern) as the testing approach. The spike document explicitly labels this the "Testing pattern" in its summary table: "httpx.AsyncBaseTransport mock — No real Ollama needed in unit tests." The spike provides the concrete `FakeTransport` class with a FAKE_STREAM byte string.

**Why this matters**: The Backend Lead will implement their own tests using `FakeTransport`. If the QA Agent writes adapter tests using `respx`, the two test suites use different interception mechanisms. `respx` and `httpx.AsyncBaseTransport` are not interchangeable — `respx` wraps the httpx transport layer via its own mock, while the `FakeTransport` pattern injects a real custom transport. Tests using `respx` may interfere with or not intercept calls made through a custom `AsyncClient(transport=FakeTransport())`.

**Proposed resolution**: Align on a single mocking strategy. Adopt the `httpx.AsyncBaseTransport` (FakeTransport) pattern specified by the Backend Lead, since the adapter is already designed to accept a `client` parameter specifically to enable this pattern. Retire `respx` from the adapter unit tests; it may still be useful in router-level integration tests where the full HTTP call stack is less important.

---

### CONFLICT-04: testing-strategy.md uses PUT for agent update; api-contract-feedback.md specifies PATCH

**What testing-strategy.md says** (§2.2, Agent CRUD):
```
PUT /agents/{id} — updates mutable fields; ignores unknown fields.
```

**What api-contract-feedback.md says** (§2.1):
```
PATCH /agents/:agentId — Partial update (not PUT). Frontend sends only changed fields.
```
The Frontend Lead explicitly explains why PATCH is required over PUT: partial updates, avoid overwriting concurrent edits in Phase 2, and per-field blur saves in the UX.

**What ARCHITECTURE.md says**:
```
PUT    /api/v1/agents/{id}               → update agent
```
ARCHITECTURE.md also specifies PUT, conflicting with the Frontend Lead's request.

**Impact**: If the backend implements PUT but the frontend sends PATCH, every agent update will 405. This is a blocking incompatibility.

**Proposed resolution**: The Architect must decide: PATCH or PUT. The Frontend Lead's case for PATCH is technically stronger (partial update semantics, Phase 2 safety). Recommendation is to adopt PATCH. ARCHITECTURE.md must be updated to reflect the decision. testing-strategy.md must be updated to test `PATCH /agents/{id}`.

---

### CONFLICT-05: Data model in testing-strategy.md conflicts with the richer schema in sqlite-schema.md

**What testing-strategy.md assumes**:
- `Session` has an `agent_id` foreign key directly (§2.2: "creates session linked to a valid agent").
- `Agent` has flat `model` and `temperature` fields tested directly.
- The `GET /agents/{id}/sessions` endpoint is mentioned as a test case.

**What sqlite-schema.md defines**:
- `Session` has NO `agent_id` column. Instead, there is a `session_agent` join table with `session_id`, `agent_id`, and `pipeline_order`.
- `Agent` no longer has inline `model` or `temperature` fields. It has a `model_config_id` FK pointing to a separate `model_config` table, plus `option_overrides`.
- All primary tables have `is_deleted` and `deleted_at` soft-delete columns (no hard deletes).
- `Message` has a `position` integer column for ordering (not `created_at`-based ordering).

**What ARCHITECTURE.md says**:
ARCHITECTURE.md still shows the original simple schema (Agent with `model`, `temperature`; Session with `agent_id`). The Backend Lead's sqlite-schema.md supersedes this with a significantly different design.

**Impact**: Every test fixture that creates an `Agent` with inline model/temperature or a `Session` with `agent_id` will fail. The conftest.py SQLModel fixture will produce the wrong schema. Tests for cascading deletion will be wrong (soft delete changes behavior). Tests for session listing that assume `session.agent_id` will fail.

**Proposed resolution**: testing-strategy.md must be updated to account for the `session_agent` join table and `model_config` table. New test domains must be added for `model_config` CRUD and `session_agent` integrity. ARCHITECTURE.md data model summary must be updated to match sqlite-schema.md.

---

### CONFLICT-06: CI workflow in local-dev-stack.md runs tests in wrong order and lacks E2E job

**What testing-strategy.md says** (§5.1):
The QA Agent requires a specific CI job graph:
```
Every push:
  lint → backend-unit-tests → (parallel) frontend-unit-tests
         → backend-integration-tests (needs: backend-unit-tests)

PR to main (additionally):
  e2e-tests (needs: backend-integration-tests AND frontend-unit-tests)
  coverage-report
```
The unit → integration → E2E ordering is explicit and enforced via `needs:` declarations.

**What local-dev-stack.md says** (GitHub Actions CI workflow):
All four jobs (`backend-lint`, `backend-test`, `frontend-lint`, `frontend-test`) run in parallel with NO `needs:` dependencies. The single `backend-test` job runs `pytest tests/ -v` with no separation of unit from integration tests. There is NO E2E job. There is NO coverage upload job. The testing-strategy.md's five-tier job structure is entirely missing.

**Impact**: This is a significant structural gap. Integration tests will run in parallel with unit tests, meaning a broken unit under test could produce confusing integration failures. E2E tests are never run in CI at all, meaning the P0 flows (E2E-01, E2E-02) are never validated automatically. Coverage gates (80% backend / 70% frontend) are never enforced.

**Proposed resolution**: The DevOps Agent must update `local-dev-stack.md` and the actual `.github/workflows/ci.yml` to implement the job graph specified in testing-strategy.md §5.1–5.3. The backend-test job must be split into `backend-unit-tests` and `backend-integration-tests` with the integration job having `needs: [backend-unit-tests]`. An `e2e-tests` job must be added, triggered only on PRs to `main`, with `needs: [backend-integration-tests, frontend-unit-tests]`. A `coverage-report` job must be added. See "Proposed Changes to ARCHITECTURE.md" section.

---

### CONFLICT-07: monorepo-layout.md does not include the test directories required by testing-strategy.md

**What testing-strategy.md says** (§2.5, §3.6, §4.2):
Required directory structure:
```
backend/tests/
  unit/
    test_agent_service.py
    test_session_service.py
    ...
  integration/
    test_agents_router.py
    test_sessions_router.py
    test_ws_streaming.py
  conftest.py

frontend/src/tests/
  components/
  hooks/
  lib/
  mocks/
  setup.ts

frontend/e2e/
  pages/
  fixtures/
  flows/
  global.setup.ts
  global.teardown.ts
```

**What monorepo-layout.md says**:
`backend/tests/` exists but is shown as a flat directory with `conftest.py, test_agents.py, test_sessions.py, test_messages.py, test_ollama.py` — no `unit/` or `integration/` subdirectories.

The frontend section shows `src/` with `components/`, `hooks/`, `lib/`, `pages/` — no `tests/` subdirectory at all.

There is no `e2e/` directory anywhere in the monorepo tree.

The `frontend/e2e/` directory referenced in testing-strategy.md's `playwright.config.ts` (`testDir: "./e2e/flows"`) does not appear in the monorepo layout.

**Impact**: Developers building Phase 1 will create the wrong directory structure. The pytest `testpaths = ["backend/tests"]` configured in testing-strategy.md's `pyproject.toml` excerpt will work, but the unit/integration split (`pytest backend/tests/unit/` vs `pytest backend/tests/integration/`) implied by the CI commands will not work without the subdirectory structure. The Playwright `testDir` will not resolve.

**Proposed resolution**: The DevOps Agent must update monorepo-layout.md to include the test directory structures specified in testing-strategy.md. The QA Agent will add the subdirectory layout to the "Proposed Changes to testing-strategy.md" section to make the directory tree more explicit.

---

### CONFLICT-08: ARCHITECTURE.md data model does not include session_agent or model_config tables

**What ARCHITECTURE.md says** (Data Model summary):
Shows only three tables: Agent (with inline `model`, `temperature`, `context_length`), Session (with `agent_id` FK), and Message.

**What sqlite-schema.md says** (Backend Lead, Final):
Defines five tables: `model_config`, `agent` (with `model_config_id` FK), `session` (no `agent_id`), `message` (with `position` and nullable `agent_id`), and `session_agent` (join table). The Backend Lead explicitly uses Alembic (not `create_all()`) as the migration strategy, which also conflicts with ARCHITECTURE.md's note "Phase 1: `SQLModel.metadata.create_all(engine)` on startup."

**Impact**: ARCHITECTURE.md is the stated "System Design Source of Truth" but it describes a schema that the Backend Lead has already superseded with a more complex design. Any agent reading ARCHITECTURE.md as the authoritative source will build against the wrong schema.

**Proposed resolution**: ARCHITECTURE.md must be updated by the Architect to reflect the actual schema from sqlite-schema.md. The migration strategy note should be updated from `create_all()` to Alembic. This is listed under "Proposed Changes to ARCHITECTURE.md" below.

---

### CONFLICT-09: WebSocket URL path differs between backend-spike.md and api-contract-feedback.md

**What backend-spike.md says** (§3.3, router decorator):
```python
@router.websocket("/ws/chat/{session_id}")
```
Path: `/ws/chat/{session_id}`

**What api-contract-feedback.md says** (§3.1):
```
ws://localhost:8000/ws/sessions/:sessionId
```
Path: `/ws/sessions/:sessionId`

**What ARCHITECTURE.md says**:
```
WS /ws/sessions/{session_id}/chat
```
Path: `/ws/sessions/{session_id}/chat`

Three documents, three different paths. testing-strategy.md uses (§2.2): `ws://…/ws/sessions/{id}` (matching the Frontend Lead).

**Impact**: If the backend implements `/ws/chat/{session_id}` (backend-spike.md) but the frontend connects to `/ws/sessions/:sessionId` (api-contract-feedback.md), all WebSocket connections will 404.

**Proposed resolution**: The Architect must canonicalize the WebSocket path in an ADR or ARCHITECTURE.md update. Recommendation: use `/ws/sessions/{session_id}` as proposed by the Frontend Lead's api-contract-feedback.md and matching testing-strategy.md. backend-spike.md router code must be corrected. ARCHITECTURE.md must be updated from `/ws/sessions/{session_id}/chat` to `/ws/sessions/{session_id}`.

---

## Gaps Found

### GAP-01: No test coverage for `stream_start` and `ping` WebSocket events

testing-strategy.md WebSocket tests (§2.2) cover: token streaming, `done` frame, `error` frame, disconnect handling. They do NOT cover:

- `stream_start` — the event that initializes the UI message bubble. If this event is malformed or missing, the frontend will not create the assistant message entry.
- `ping` — the keepalive event. If the backend sends a `ping` and the frontend's message handler does not ignore it gracefully, it could cause an error in the consumer state machine.

**Resolution**: Add two backend integration test cases to `test_ws_streaming.py`: one asserting a `stream_start` frame is emitted before the first token, and one asserting a `ping` frame is handled without side effects.

---

### GAP-02: No test coverage for the `model_config` table and related CRUD

sqlite-schema.md introduces a `model_config` table as a first-class entity. There are no tests in testing-strategy.md for:
- Creating a `ModelConfig` record
- Referencing a `ModelConfig` from an `Agent`
- Updating `model_config.options` and verifying the merge semantics (`{**model_config.options, **agent.option_overrides}`)
- Deleting a `ModelConfig` that is referenced by one or more agents (FK constraint behavior)
- Soft-deleting a `ModelConfig` (`is_deleted=True`)

**Resolution**: Add a `test_model_config.py` file to `backend/tests/unit/` and integration test cases in `backend/tests/integration/test_agents_router.py` covering model config creation and the option merge path.

---

### GAP-03: No test coverage for the `session_agent` join table

sqlite-schema.md's `session_agent` table has two `UniqueConstraint` declarations:
- `(session_id, agent_id)` — an agent appears at most once per session
- `(session_id, pipeline_order)` — pipeline positions are unique per session

There are no tests in testing-strategy.md for:
- Adding an agent to a session (creates a `session_agent` row)
- Attempting to add the same agent twice to one session (should raise a constraint error → 409)
- Attempting to assign two agents the same `pipeline_order` in one session (should raise → 409)
- Fetching a session and receiving the correct ordered list of agents

**Resolution**: Add `test_session_agent.py` to `backend/tests/unit/` and integration test cases in `test_sessions_router.py`.

---

### GAP-04: No test coverage for soft delete behavior

sqlite-schema.md specifies soft deletes on `agent`, `session`, and `model_config` using `is_deleted` and `deleted_at` fields. The schema description (§2.1 Design Principles, point 4) is explicit: "All primary tables have an `is_deleted` flag... rather than hard `DELETE`."

testing-strategy.md (§2.2) describes DELETE tests as:
```
DELETE /agents/{id} — removes agent; subsequent GET returns 404.
DELETE /sessions/{id} — cascades deletion of associated messages.
```
These assume hard deletion. If the backend implements soft delete, a subsequent GET would not return 404 unless the router filters `is_deleted=True` rows. The cascade test is also wrong: messages are explicitly NOT soft-deleted individually per sqlite-schema.md §2.4 ("Messages are never soft-deleted individually; the parent session is soft-deleted").

**Resolution**: Update the DELETE test cases in testing-strategy.md to verify soft delete semantics: after DELETE, the row still exists in the DB with `is_deleted=True`, but the GET endpoint returns 404 (confirming the router applies the filter). Remove the message cascade deletion test (or replace it with a test confirming messages are still in the DB after session soft-delete, but not returned by the messages endpoint).

---

### GAP-05: No test coverage for Model Config Panel (GET /models, GET /models/:modelId, GET /models/default, PUT /models/default, DELETE /models/default, GET /health)

api-contract-feedback.md defines 5 model endpoints and 1 health endpoint. testing-strategy.md has no tests for:
- `GET /models` — list Ollama models (the backend-spike.md `check_model_available()` function uses `/api/tags`)
- `GET /models/:modelId` — single model detail
- `GET /models/default` — system-wide default model
- `PUT /models/default` — set default model
- `DELETE /models/default` — clear default
- `GET /health` — health/status check including `ollama_connected`

The Frontend Lead explicitly calls these required for Phase 1 (§4 Missing Endpoints). The Model Config Panel in ui-wireframe.md (§6) depends entirely on these endpoints. Without them tested, the Model Config Panel has no test coverage at any layer.

**Resolution**: Add `test_models_router.py` to `backend/tests/integration/` covering all model endpoints. Add a `GET /health` test to a `test_health.py` file covering both the `ok` and `degraded` states.

---

### GAP-06: No test coverage for POST /sessions/:id/messages REST endpoint

api-contract-feedback.md (§2.2) defines `POST /sessions/:sessionId/messages` as the trigger for persisting the user message and beginning the WebSocket stream. testing-strategy.md has no integration test for this REST endpoint. The tests reference WebSocket behavior but the two-step flow (REST POST → WS stream) is not exercised as an integrated sequence.

**Resolution**: Add integration test cases in `test_sessions_router.py` for `POST /sessions/:id/messages`: verify 201 response with correct message object, verify user message is persisted in DB, verify that the backend begins streaming over the WebSocket connection after the REST call.

---

### GAP-07: No test coverage for PATCH /sessions/:id (session rename) and DELETE /sessions/:id/messages/:messageId

api-contract-feedback.md defines these as required endpoints:
- `PATCH /sessions/:id` with body `{"title": "New name"}` for sidebar rename
- `DELETE /sessions/:id/messages/:messageId` for "undo send"

Neither appears in testing-strategy.md's test cases.

**Resolution**: Add these two test cases to `test_sessions_router.py`.

---

### GAP-08: No E2E coverage for the Model Config Panel screen (/models)

testing-strategy.md E2E flows (E2E-01 through E2E-06) do not include any flow exercising the Model Config Panel at `/models`. This screen includes:
- Listing available Ollama models
- Setting/clearing the default model
- Viewing model details via the Details sheet
- Displaying the Ollama disconnected state

These are all P1 features per the wireframe and involve a distinct UI surface with no coverage in any E2E flow.

**Resolution**: Add E2E-07: "Navigate to /models, verify model list loads, set a default model, verify default badge appears." Tag as P1.

---

### GAP-09: No E2E coverage for the Welcome/Empty screen (/)

ui-wireframe.md (§4) defines an explicit empty state at route `/` with a "New Session" CTA and a "Create Agent" CTA. testing-strategy.md has no E2E test asserting the welcome screen renders correctly when no sessions exist, or that the CTAs navigate to the correct routes.

**Resolution**: Add E2E-08: "Navigate to / with no sessions seeded, verify welcome screen renders, click 'Create Agent' navigates to /agents." Tag as P1.

---

### GAP-10: No E2E coverage for session sidebar actions (Rename, Export Markdown, Export JSON from dropdown)

ui-wireframe.md (§3) specifies that each session item's `[···]` dropdown includes: Rename, Export (JSON), Export (Markdown), Delete. E2E-06 covers export but is tagged P2 and described as "Export session as JSON" from a dedicated button, not the sidebar dropdown. No test covers:
- Rename from the sidebar dropdown
- Export as Markdown from the sidebar dropdown
- The delete confirmation dialog from the sidebar dropdown

**Resolution**: Add E2E-09: "In session sidebar, open session dropdown, rename session, verify title updates in sidebar." Tag as P1. The export/delete tests can be P2 alongside E2E-06.

---

### GAP-11: No test coverage for agent pipeline (session_agent pipeline_order orchestration)

PROJECT.md states as a core feature: "Users can chain agents: output of agent A becomes input to agent B. Simple pipeline graphs in Phase 1." The `session_agent` table has `pipeline_order` specifically for this. testing-strategy.md has no test coverage for:
- Creating a session with two agents at pipeline_order 0 and 1
- Verifying agent 1 receives agent 0's output as its input
- Pipeline ordering enforcement

This is explicitly a Phase 1 feature per PROJECT.md, not Phase 2.

**Resolution**: Add `test_agent_pipeline.py` to `backend/tests/integration/` covering multi-agent session creation and pipeline execution order. Add E2E-10 (P2): "Create two-agent pipeline, verify agent B's response follows agent A's output."

---

### GAP-12: frontend/src/tests/ directory does not exist in monorepo-layout.md; no __tests__ structure defined

testing-strategy.md (§3.6) defines the frontend test structure at `frontend/src/tests/`. The monorepo-layout.md does not include this directory. There is also no `e2e/` root under `frontend/`. The Playwright `playwright.config.ts` references `testDir: "./e2e/flows"` from the frontend root, but the monorepo layout shows no `e2e/` at all.

**Resolution**: monorepo-layout.md must be updated by the DevOps Agent to include `frontend/src/tests/` and `frontend/e2e/` with their subdirectory structure as defined in testing-strategy.md.

---

### GAP-13: No coverage enforcement for model_config or session_agent in coverage targets

testing-strategy.md (§2.4) sets an 80% coverage target for `backend/` but the `[tool.coverage.run] source = ["backend"]` configuration will include all backend modules. However, since model_config and session_agent have no tests written, the overall coverage percentage will be dragged below 80% once these modules are implemented. The QA Agent has not planned sufficient tests to maintain the 80% floor across the expanded schema.

**Resolution**: Ensure the test additions in GAP-01 through GAP-07 are enough to maintain 80% coverage. Add model_config and session_agent to the explicit coverage domains table in testing-strategy.md §2.1.

---

### GAP-14: No test for context_length / token counting behavior using position-based ordering

sqlite-schema.md §2.4 specifies that messages are ordered by `position ASC` (not `created_at`). The context window management logic (described in ADR-002 and sqlite-schema.md §2.4) trims oldest messages by `position`. testing-strategy.md has no test for:
- Context window trimming when `token_count` sum exceeds `num_ctx`
- Correct ordering of messages by `position` when passed to Ollama
- Backfilling of `token_count` from Ollama's `eval_count` field in the `done` chunk

**Resolution**: Add `test_context_builder.py` to `backend/tests/unit/` (already listed in testing-strategy.md §2.5 but the test cases are not described). Add specific test cases for position-ordered message assembly and context trimming.

---

## Approvals

### APPROVAL-01: Test pyramid structure and count targets

The three-layer pyramid (Unit ~200, Integration ~60, E2E ~15) is well-reasoned and the count targets are realistic for a Phase 1 system of this scope. The rationale table (speed, cost, confidence) is adopted as written.

### APPROVAL-02: In-memory SQLite engine fixture pattern

The `conftest.py` pattern using `StaticPool` and `session.rollback()` for test isolation is correct and adopted. This is the standard SQLModel test isolation pattern and will prevent cross-test state leakage.

### APPROVAL-03: httpx AsyncClient with ASGITransport for HTTP tests

The `AsyncClient(transport=ASGITransport(app=app))` pattern is the correct FastAPI testing approach. This is also consistent with what httpx and FastAPI documentation recommend. Adopted as written.

### APPROVAL-04: MSW 2.x for frontend API mocking

Using MSW (Mock Service Worker) 2.x with `onUnhandledRequest: "error"` is the best-practice approach for React integration tests. The handler definitions in §3.4 are well-structured. Adopted as written.

### APPROVAL-05: Playwright Page Object Model

The Page Object pattern in §4.2, with Page Objects owning all locators and exposing semantic methods, is the correct Playwright architecture for maintainability. The prohibition on raw `page.locator()` in test files is explicitly approved and adopted.

### APPROVAL-06: Stub Ollama adapter for E2E in CI

The strategy in §4.5 of using a stub Ollama server (toggled via `TESTING=true` env var, swapping `StubOllamaAdapter`) rather than pulling real model weights in CI is the correct tradeoff. This eliminates network dependency, flakiness from model latency, and CI storage costs. Adopted as written.

### APPROVAL-07: Flakiness quarantine procedure

The quarantine procedure (§5.5) — move to `e2e/flows/quarantine/` after 2 failures in 5 consecutive runs, 2-sprint resolution SLA — is practical and prevents flaky tests from blocking merges while keeping visibility. Adopted as written.

### APPROVAL-08: E2E test data strategy (seed via API vs. UI creation)

The two-strategy approach (§4.3) for test data — seed via API for tests requiring pre-existing data, UI creation for tests that exercise the creation UI itself — correctly eliminates ordering dependencies between tests. Adopted as written.

### APPROVAL-09: Coverage thresholds (80% backend / 70% frontend)

These thresholds are appropriate for Phase 1: high enough to catch regressions, low enough not to require exhaustive coverage of generated code and configuration files. The exclusion list (tests/, migrations/, main.tsx, vite-env.d.ts) is correct. Adopted as written.

### APPROVAL-10: Frontend Unit testing tool choices (Vitest, RTL, @testing-library/user-event)

The frontend test tooling matches ADR-001's choices. Vitest + React Testing Library + user-event is the correct stack for a React 18 + Vite project. Adopted as written.

---

## Proposed Changes to testing-strategy.md

The following specific changes must be made to `testing-strategy.md` before it is used as a Phase 1 implementation guide:

### CHANGE-01: Update all WebSocket test assertions to use the canonical event type names

In §2.2 (WebSocket Streaming), replace:
- `{"type": "token", "content": "..."}` → `{"type": "stream_token", "token": "..."}`
- `{"type": "done"}` → `{"type": "stream_end", "message_id": "...", "content": "...", "tokens_used": N}`
- `{"type": "error", "detail": "..."}` → `{"type": "stream_error", "error_code": "...", "message": "..."}`

In §3.2 (useWebSocket hook tests), update the same references. Add two new test cases:
- `stream_start` event creates a new assistant message entry and shows the streaming indicator.
- `ping` event is silently ignored (no state change).

### CHANGE-02: Update the Ollama adapter mock to target /api/chat with FakeTransport

In §2.3 (Mock Ollama Server), replace the `respx` fixture with a `FakeTransport` class matching the pattern in backend-spike.md §5:

```python
FAKE_CHAT_STREAM = b'\n'.join([
    b'{"message":{"role":"assistant","content":"Hello"},"done":false}',
    b'{"message":{"role":"assistant","content":"!"},"done":false}',
    b'{"message":{"role":"assistant","content":""},"done":true,"eval_count":2}',
])

class FakeChatTransport(httpx.AsyncBaseTransport):
    async def handle_async_request(self, request):
        return httpx.Response(200, content=FAKE_CHAT_STREAM)

@pytest.fixture
def mock_ollama_client():
    return httpx.AsyncClient(transport=FakeChatTransport())
```

Retain `respx` only as an optional secondary strategy for router-level integration tests, with a note that the primary adapter unit test strategy is `httpx.AsyncBaseTransport`.

Update the Ollama adapter function name reference from `stream_completion()` to `stream_chat()`.

Add a second `FakeGenerateTransport` targeting the `/api/generate` NDJSON format (using `response` field instead of `message.content`) for utility call tests.

### CHANGE-03: Add /api/chat mock fixture to cover all error paths

The error fixtures must target `/api/chat` as the primary path and cover:
- `OllamaConnectionError` (mock returns `httpx.ConnectError`)
- `OllamaModelNotFoundError` (mock returns HTTP 404)
- `OllamaTimeoutError` (mock returns `httpx.ReadTimeout`)
- `OllamaStreamError` (mock returns malformed NDJSON line)

### CHANGE-04: Update Agent CRUD test cases to use PATCH instead of PUT

In §2.2 (Agent CRUD), change:
```
PUT /agents/{id} — updates mutable fields; ignores unknown fields.
```
to:
```
PATCH /agents/{id} — partial update; only sends changed fields; returns updated agent.
PATCH /agents/{id} — 409 when name conflicts with an existing agent.
```

### CHANGE-05: Add model_config and session_agent to the coverage domains table

In §2.1 (Scope), add two new rows to the domain table:

| Domain | Module path | Priority |
|---|---|---|
| Model config CRUD | `backend/routers/model_configs.py`, `backend/models/model_config.py` | P0 |
| Session agent join table | `backend/models/session_agent.py`, `backend/services/session_service.py` | P0 |

### CHANGE-06: Add test cases for model_config, session_agent, soft delete, pipeline, and missing endpoints

Add the following test case groups:

**In §2.2 — new sections:**

```
#### model_config CRUD
- POST /model-configs — creates config with name, model_name, options; returns 201.
- GET /model-configs — returns list.
- GET /model-configs/{id} — returns correct config; 404 for unknown.
- PATCH /model-configs/{id} — updates options; verifies merge semantics.
- DELETE /model-configs/{id} — soft-deletes (is_deleted=True, deleted_at set); GET returns 404.
- Cannot delete model_config referenced by an agent (FK constraint → 409).

#### session_agent (multi-agent sessions)
- Adding an agent to a session creates a session_agent row with pipeline_order=0.
- Adding a second agent to a session creates a row with pipeline_order=1.
- Adding the same agent twice to one session returns 409 (unique constraint).
- Assigning duplicate pipeline_order within one session returns 409.
- Fetching session agents returns them ordered by pipeline_order.

#### Soft Delete Behavior
- DELETE /agents/{id} — sets is_deleted=True, deleted_at is set; row remains in DB.
- GET /agents/{id} after soft delete returns 404.
- GET /agents list does not include soft-deleted agents.
- Soft-deleting a session does not remove message rows.
- Messages endpoint for a soft-deleted session returns 404.

#### Models Endpoints
- GET /models — returns list from Ollama /api/tags; correct shape.
- GET /models — returns error shape when Ollama unreachable.
- GET /models/{id} — returns full model detail.
- GET /models/default — returns default_model_id; 204 when none set.
- PUT /models/default — sets default; subsequent GET returns updated id.
- DELETE /models/default — clears default; subsequent GET returns 204.

#### Health Endpoint
- GET /health — returns {"status": "ok", ...} when Ollama connected.
- GET /health — returns {"status": "degraded", "ollama_connected": false} when Ollama unreachable.
- GET /health always returns HTTP 200 (never 503).

#### Missing Session Endpoints
- POST /sessions/{id}/messages — returns 201 with user message; message persisted in DB.
- PATCH /sessions/{id} — updates title; returns 200 with updated session.
- DELETE /sessions/{id}/messages/{msg_id} — returns 204; message soft-deleted or removed.
- POST /sessions/{id}/export?format=json — returns JSON with session + messages.
- POST /sessions/{id}/export?format=markdown — returns text/markdown with correct Content-Disposition.
- GET /sessions/{id}/token-count — returns total_tokens, context_limit, pct_used.

#### Context Window and Position Ordering
- Messages retrieved by session are ordered by position ASC.
- Context window trimmer excludes messages when token_count sum exceeds num_ctx.
- System prompt message is never trimmed regardless of context overflow.
- token_count is backfilled on the assistant message after stream_end.
```

### CHANGE-07: Add E2E-07 and E2E-08 (Model Config Panel and Welcome Screen)

In §4.1, add:

| Flow ID | Description | Priority |
|---|---|---|
| E2E-07 | Navigate to /models, verify model list loads, set default model, verify badge | P1 |
| E2E-08 | Navigate to / with no sessions, verify welcome screen, click CTAs navigate correctly | P1 |
| E2E-09 | In session sidebar, rename session from dropdown, verify title updates | P1 |
| E2E-10 | Create two-agent pipeline session, verify pipeline_order execution | P2 |

### CHANGE-08: Update the directory structure to match monorepo-layout.md gaps

Ensure §2.5 explicitly shows the `unit/` and `integration/` subdirectory split under `backend/tests/`. Add the `backend/tests/unit/test_model_config.py`, `backend/tests/unit/test_session_agent.py`, and `backend/tests/integration/test_models_router.py` and `test_health.py` entries.

Ensure §3.6 explicitly shows `frontend/src/tests/` as the test root. Add the `e2e/` directory reference to §4.2 with a note that it lives at `frontend/e2e/` relative to the frontend package root.

### CHANGE-09: Add PATCH /sessions/:id test to Session Management section

In §2.2 (Session Management), add:
```
PATCH /sessions/{id} — updates title field; returns 200 with updated session.
PATCH /sessions/{id} — 404 for unknown session id.
```

---

## Proposed Changes to ARCHITECTURE.md

### ARCH-CHANGE-01: Update Data Model section to match sqlite-schema.md

The current data model summary in ARCHITECTURE.md is outdated and conflicts with the Backend Lead's approved `sqlite-schema.md`. Replace the Data Model section with:

```
model_config
  id: UUID PK (TEXT)
  name: str (indexed)
  model_name: str
  options: JSON (temperature, num_ctx, top_p, etc.)
  description: str | null
  created_at: str (ISO-8601 UTC)
  updated_at: str
  is_deleted: bool
  deleted_at: str | null

agent
  id: UUID PK (TEXT)
  name: str (indexed)
  description: str | null
  system_prompt: text
  model_config_id: UUID FK → model_config (NOT NULL)
  option_overrides: JSON (shallow-merged over model_config.options)
  avatar_url: str | null
  created_at: str
  updated_at: str
  is_deleted: bool
  deleted_at: str | null

session
  id: UUID PK (TEXT)
  title: str | null
  created_at: str (indexed)
  updated_at: str (indexed)
  is_deleted: bool
  deleted_at: str | null

session_agent (join table)
  id: UUID PK (TEXT)
  session_id: UUID FK → session
  agent_id: UUID FK → agent
  pipeline_order: int (0-based; unique per session)
  added_at: str

message
  id: UUID PK (TEXT)
  session_id: UUID FK → session
  agent_id: UUID FK → agent | null (null for user/system messages)
  role: str (system | user | assistant)
  content: text
  position: int (0-based, unique per session; composite index with session_id)
  token_count: int | null
  created_at: str (indexed)
```

### ARCH-CHANGE-02: Update REST Endpoints to add all missing endpoints

The current API contract section in ARCHITECTURE.md lists 11 endpoints. The Frontend Lead's api-contract-feedback.md requires additional endpoints. Update the API Contract section to include:

```
# Already listed (update PUT → PATCH for agents):
PATCH  /api/v1/agents/{id}               → partial update agent

# Add missing endpoints:
PATCH  /api/v1/sessions/{id}             → update session title
POST   /api/v1/sessions/{id}/messages    → send user message (triggers WS stream)
DELETE /api/v1/sessions/{id}/messages/{msg_id}  → delete individual message
POST   /api/v1/sessions/{id}/export      → export session (JSON or Markdown)
GET    /api/v1/sessions/{id}/token-count → context usage stats
GET    /api/v1/models/{id}               → single model detail
GET    /api/v1/models/default            → get default model
PUT    /api/v1/models/default            → set default model
DELETE /api/v1/models/default            → clear default model
GET    /api/v1/health                    → health and Ollama status
```

### ARCH-CHANGE-03: Canonicalize the WebSocket path

Update the WebSocket Endpoint section:
```
WS /ws/sessions/{session_id}   # canonical path (was /ws/sessions/{session_id}/chat)
```

### ARCH-CHANGE-04: Update WebSocket protocol to 5-event type system

Update the server-to-client events in the WebSocket section to match api-contract-feedback.md:
```
Server → Client:
  { "type": "stream_start", "session_id": "...", "message_id": "...", "agent_id": "...", "model_id": "..." }
  { "type": "stream_token", "session_id": "...", "message_id": "...", "token": "..." }
  { "type": "stream_end",   "session_id": "...", "message_id": "...", "content": "...", "tokens_used": N, "finish_reason": "stop|length|cancelled" }
  { "type": "stream_error", "session_id": "...", "message_id": "...", "error_code": "...", "message": "..." }
  { "type": "ping", "timestamp": "..." }
```

### ARCH-CHANGE-05: Update migration strategy note

In Key Constraints section, update:
```
SQLite only: ... Use SQLModel + aiosqlite for async. Schema managed by Alembic (not create_all).
```

### ARCH-CHANGE-06: Register ADR-003 and require ADR-004

Add `ADR/003-streaming.md` to the ADR list (it exists but is not referenced from ARCHITECTURE.md). Create `ADR/004-ws-protocol.md` to formally record the canonical WebSocket URL path and event type name decisions before Phase 1 implementation begins.

---

*Review completed by QA Agent on 2026-03-30. All source documents read in full before writing.*
