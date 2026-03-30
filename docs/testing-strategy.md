# Testing Strategy — AI Orchestration Platform

**Document owner**: QA Agent
**Phase**: 0 (Architecture)
**Last updated**: 2026-03-30
**Status**: Updated — fully consistent with ARCHITECTURE.md v1.0 (post cross-review)

---

## Table of Contents

1. [Test Pyramid](#1-test-pyramid)
2. [Backend Test Plan](#2-backend-test-plan)
3. [Frontend Test Plan](#3-frontend-test-plan)
4. [E2E Test Plan](#4-e2e-test-plan)
5. [CI Integration](#5-ci-integration)
6. [QA Agent Operating Procedure](#6-qa-agent-operating-procedure)

---

## 1. Test Pyramid

The testing strategy follows a classic pyramid shape: many fast, isolated unit tests at the base; fewer, slower integration tests in the middle; and a small, targeted suite of E2E tests at the top.

```
         /\
        /  \
       / E2E\          Playwright — critical user flows only
      /------\
     /Integra-\        pytest + httpx — API endpoints, DB, adapters
    /  tion    \
   /------------\
  /  Unit Tests  \     pytest (backend) + Vitest (frontend) — logic, components
 /________________\
```

### Rationale

| Layer | Count target | Speed | Cost | Confidence |
|---|---|---|---|---|
| Unit | ~200 | < 5 s total | Low | Catches logic errors fast |
| Integration | ~60 | < 30 s total | Medium | Catches contract and DB wiring |
| E2E | ~15 | < 3 min total | High | Catches regression in critical paths |

- Unit tests run on every file save during development and on every push.
- Integration tests run on every push and every PR.
- E2E tests run only on PRs targeting `main` and on manual dispatch, to keep CI fast.

### Tool Summary

| Layer | Backend | Frontend |
|---|---|---|
| Unit | pytest 8.x | Vitest 1.x |
| Integration | pytest + httpx AsyncClient | Vitest + MSW 2.x |
| E2E | Playwright 1.x | Playwright 1.x |
| Coverage | pytest-cov (lcov + term) | Vitest --coverage (v8) |
| Async support | pytest-asyncio (auto mode) | — |

---

## 2. Backend Test Plan

### 2.1 Scope

The backend test suite covers all Python code under `backend/`. The following domains must each reach or exceed **80% line coverage** before the Phase 1 gate.

The data model is the 3-table schema from ARCHITECTURE.md: `Agent`, `Session`, `Message`. There is no `model_config` table and no `session_agent` table in Phase 1. Agent has flat `model`, `temperature`, `top_p`, `top_k`, `repeat_penalty`, and `context_length` fields. Session has a direct `agent_id` FK. Hard deletes only — no soft deletes, no `is_deleted`/`deleted_at` columns. Schema is managed by `create_all()` on startup; no Alembic in Phase 1.

| Domain | Module path (target) | Priority |
|---|---|---|
| Agent CRUD | `backend/app/routers/agents.py`, `backend/app/services/agent_engine.py` | P0 |
| Session management | `backend/app/routers/sessions.py`, `backend/app/services/agent_engine.py` | P0 |
| Message persistence | `backend/app/routers/messages.py` | P0 |
| Ollama adapter | `backend/app/services/ollama.py` | P0 |
| WebSocket streaming | `backend/app/routers/ws.py` | P1 |
| Agent engine (context building) | `backend/app/services/agent_engine.py` | P1 |
| SQLite models | `backend/app/models/` | P0 |
| Models endpoint | `backend/app/routers/models.py` | P1 |
| Health endpoint | `backend/app/routers/health.py` | P1 |
| FastAPI app factory | `backend/app/main.py` | P1 |

### 2.2 What to Test per Domain

#### Agent CRUD

- `POST /api/v1/agents` — creates agent with valid payload (name, model, system_prompt); returns 201 with `id`.
- `POST /api/v1/agents` — rejects missing required fields; returns 422.
- `POST /api/v1/agents` — rejects duplicate `name`; returns 409.
- `GET /api/v1/agents` — returns list with cursor pagination; empty list when no agents exist.
- `GET /api/v1/agents/{id}` — returns correct agent with all flat fields (`model`, `temperature`, `top_p`, `top_k`, `repeat_penalty`, `context_length`); 404 for unknown id.
- `PATCH /api/v1/agents/{id}` — partial update; only sends changed fields; returns 200 with updated agent.
- `PATCH /api/v1/agents/{id}` — 409 when name conflicts with an existing agent.
- `PATCH /api/v1/agents/{id}` — 404 for unknown id.
- `DELETE /api/v1/agents/{id}` — hard deletes agent row; subsequent GET returns 404.
- `DELETE /api/v1/agents/{id}` — returns 409 when active sessions exist for the agent.
- `GET /api/v1/agents/{id}/sessions` — returns only sessions belonging to that agent.

#### Test Fixtures — Agent

```python
# backend/tests/conftest.py (shared fixture)
import uuid

def make_agent(**overrides):
    """Return a dict suitable for POST /api/v1/agents."""
    defaults = {
        "name": f"Agent-{uuid.uuid4().hex[:6]}",
        "description": None,
        "system_prompt": "You are a helpful assistant.",
        "model": "llama3",
        "temperature": 0.7,
        "top_p": 0.95,
        "top_k": 40,
        "repeat_penalty": 1.1,
        "context_length": 4096,
        "avatar_url": None,
    }
    return {**defaults, **overrides}
```

#### Session Management

- `POST /api/v1/sessions` — creates session with valid `agent_id`; returns 201 with `agent_id`, `agent_name` (snapshot), `agent_model` (snapshot), `title: null`.
- `POST /api/v1/sessions` — returns 404 when `agent_id` references non-existent agent.
- `GET /api/v1/sessions` — returns list sorted by `updated_at` descending with cursor pagination.
- `GET /api/v1/sessions/{id}` — returns session with embedded messages list.
- `PATCH /api/v1/sessions/{id}` — updates `title` field; returns 200 with updated session.
- `PATCH /api/v1/sessions/{id}` — 404 for unknown session id.
- `DELETE /api/v1/sessions/{id}` — hard deletes session and all associated messages; subsequent GET returns 404.
- `POST /api/v1/sessions/{id}/export` — with `{"format": "json"}` returns JSON file with session + messages.
- `POST /api/v1/sessions/{id}/export` — with `{"format": "markdown"}` returns `text/markdown` with correct `Content-Disposition` header.

#### Test Fixtures — Session

```python
def make_session(agent_id: str, **overrides):
    """Return a dict suitable for POST /api/v1/sessions."""
    defaults = {"agent_id": agent_id}
    return {**defaults, **overrides}
```

#### Messages

- `POST /api/v1/sessions/{id}/messages` — returns 201 with both `user_message_id` and `assistant_message_id`.
- `POST /api/v1/sessions/{id}/messages` — user message is persisted in the DB with `role="user"` and correct `position`.
- `POST /api/v1/sessions/{id}/messages` — response body contains `user_message_id` matching the persisted user message row and `assistant_message_id` matching the pre-allocated assistant message row.
- `POST /api/v1/sessions/{id}/messages` — 404 for unknown session id.
- `GET /api/v1/sessions/{id}/messages` — returns paginated message history ordered by `position` ASC.
- `GET /api/v1/sessions/{id}/messages` — messages are ordered by `position` ASC (not `created_at`).
- `DELETE /api/v1/sessions/{id}/messages` — hard deletes all messages in session; returns 204.
- `POST /api/v1/sessions/{id}/messages/{msg_id}/regenerate` — triggers re-generation of the last assistant response; returns 200 with new `assistant_message_id`.
- `GET /api/v1/sessions/{id}/token-count` — returns `{"total_tokens": N, "context_limit": M, "pct_used": P}`.
- `token_count` on an assistant message is backfilled from Ollama's done chunk after stream completes.

#### Ollama Adapter

- `stream_chat()` — yields tokens when mock transport returns NDJSON `/api/chat` chunks.
- `stream_chat()` — raises `OllamaUnavailableError` when transport raises `httpx.ConnectError`.
- `stream_chat()` — raises `OllamaModelNotFoundError` when transport returns HTTP 404.
- `stream_chat()` — raises `OllamaTimeoutError` when transport raises `httpx.ReadTimeout`.
- `stream_chat()` — raises `OllamaStreamError` on malformed NDJSON line in response.
- `get_models()` — parses `/api/tags` model list response correctly.
- Token stream is assembled into a complete string in correct order.

#### WebSocket Streaming

- Client connects to `ws://…/ws/sessions/{id}` — handshake succeeds.
- POST `POST /api/v1/sessions/{id}/messages` triggers streaming tokens over the open WS connection.
- First WS event is `{"type": "stream_start", "message_id": "...", "session_id": "..."}`.
- The `message_id` in the `stream_start` event matches the `assistant_message_id` returned by the REST endpoint.
- Subsequent events are `{"type": "stream_token", "message_id": "...", "content": "..."}` — one per token.
- Final streaming event is `{"type": "stream_end", "message_id": "...", "token_count": N, "finish_reason": "stop"}`.
- Error from Ollama adapter produces `{"type": "stream_error", "message_id": "...", "error": "OLLAMA_UNAVAILABLE", "message": "..."}` then server closes.
- After the first message in a session, a `{"type": "session_updated", "session_id": "...", "title": "..."}` event arrives with an auto-generated title.
- A `{"type": "ping"}` event is handled silently (no state change).
- Disconnecting mid-stream does not raise an unhandled exception on the server.
- WS close code `4004` is sent when session is not found.

#### Context Window and Position Ordering

- Messages retrieved by session are ordered by `position` ASC.
- Context window trimmer excludes oldest messages (by `position`) when `token_count` sum exceeds `context_length`.
- System prompt message is never trimmed regardless of context overflow.
- `token_count` on the assistant message is backfilled after `stream_end`.

#### Models Endpoints

- `GET /api/v1/models` — returns list from Ollama `/api/tags`; correct response shape.
- `GET /api/v1/models` — returns error shape `{"error": "...", "message": "..."}` when Ollama is unreachable.
- `GET /api/v1/models/{model_id}` — returns full model detail from Ollama `/api/show`.
- `GET /api/v1/models/default` — returns current default model id.
- `PUT /api/v1/models/default` — sets default; subsequent GET returns updated id.

#### Health Endpoint

- `GET /api/v1/health` — returns `{"status": "ok", "ollama_connected": true, "version": "..."}` when Ollama is reachable.
- `GET /api/v1/health` — returns `{"status": "degraded", "ollama_connected": false, "version": "..."}` when Ollama is unreachable.
- `GET /api/v1/health` — always returns HTTP 200, never 503.

### 2.3 Fixtures

All backend tests share a fixture module at `backend/tests/conftest.py`.

#### In-Memory SQLite Database

```python
# backend/tests/conftest.py
import pytest
from sqlmodel import SQLModel, create_engine, Session
from sqlmodel.pool import StaticPool

@pytest.fixture(name="engine", scope="session")
def engine_fixture():
    engine = create_engine(
        "sqlite://",
        connect_args={"check_same_thread": False},
        poolclass=StaticPool,
    )
    SQLModel.metadata.create_all(engine)
    return engine

@pytest.fixture(name="db")
def db_fixture(engine):
    with Session(engine) as session:
        yield session
        session.rollback()  # isolate each test
```

The `scope="session"` engine is created once; individual test isolation is achieved by rolling back after each test rather than recreating the schema. The schema contains exactly 3 tables: `Agent`, `Session`, `Message`.

#### AsyncClient for HTTP Tests

```python
# backend/tests/conftest.py
import pytest
from httpx import AsyncClient, ASGITransport
from backend.app.main import app
from backend.app.db.session import get_db

@pytest.fixture
async def client(engine):
    # override DB dependency to use test engine
    app.dependency_overrides[get_db] = lambda: Session(engine)
    async with AsyncClient(
        transport=ASGITransport(app=app), base_url="http://test"
    ) as ac:
        yield ac
    app.dependency_overrides.clear()
```

#### Mock Ollama Transport (FakeTransport — primary approach)

The Ollama adapter accepts a custom `httpx.AsyncClient` to enable transport injection. The primary mocking strategy for unit tests is `httpx.AsyncBaseTransport` (FakeTransport), as established by the backend spike. This targets `/api/chat` — the primary streaming endpoint.

```python
# backend/tests/unit/conftest.py
import httpx
import pytest

# NDJSON stream matching Ollama /api/chat response format
FAKE_CHAT_STREAM = b"\n".join([
    b'{"message":{"role":"assistant","content":"Hello"},"done":false}',
    b'{"message":{"role":"assistant","content":" world"},"done":false}',
    b'{"message":{"role":"assistant","content":""},"done":true,"eval_count":2}',
])

class FakeChatTransport(httpx.AsyncBaseTransport):
    async def handle_async_request(self, request: httpx.Request) -> httpx.Response:
        return httpx.Response(200, content=FAKE_CHAT_STREAM)

@pytest.fixture
def mock_ollama_client():
    """Inject into stream_chat() via its client parameter."""
    return httpx.AsyncClient(transport=FakeChatTransport())

# For testing error paths:
class FakeConnectErrorTransport(httpx.AsyncBaseTransport):
    async def handle_async_request(self, request: httpx.Request) -> httpx.Response:
        raise httpx.ConnectError("Ollama unreachable")

class FakeNotFoundTransport(httpx.AsyncBaseTransport):
    async def handle_async_request(self, request: httpx.Request) -> httpx.Response:
        return httpx.Response(404, json={"error": "model not found"})

class FakeTimeoutTransport(httpx.AsyncBaseTransport):
    async def handle_async_request(self, request: httpx.Request) -> httpx.Response:
        raise httpx.ReadTimeout("Read timed out")

class FakeMalformedStreamTransport(httpx.AsyncBaseTransport):
    async def handle_async_request(self, request: httpx.Request) -> httpx.Response:
        return httpx.Response(200, content=b"not-valid-json\n")

# Utility transport for /api/generate (title generation, not primary chat)
FAKE_GENERATE_STREAM = b"\n".join([
    b'{"response":"The","done":false}',
    b'{"response":" title","done":false}',
    b'{"response":"","done":true,"eval_count":2}',
])

class FakeGenerateTransport(httpx.AsyncBaseTransport):
    async def handle_async_request(self, request: httpx.Request) -> httpx.Response:
        return httpx.Response(200, content=FAKE_GENERATE_STREAM)
```

#### WebSocket Test Helper

```python
# backend/tests/integration/conftest.py
from starlette.testclient import TestClient
from backend.app.main import app
from backend.app.db.session import get_db

@pytest.fixture
def ws_client(engine):
    app.dependency_overrides[get_db] = lambda: Session(engine)
    with TestClient(app) as client:
        yield client
    app.dependency_overrides.clear()
```

### 2.4 Coverage Target

- **Minimum**: 80% line coverage across all `backend/` source files.
- **Enforcement**: `pytest-cov` is configured with `--cov-fail-under=80` in `pyproject.toml`.
- **Reports**: `--cov-report=term-missing` in local runs; `--cov-report=lcov` in CI for upload to Codecov.

`pyproject.toml` excerpt:

```toml
[tool.pytest.ini_options]
asyncio_mode = "auto"
testpaths = ["backend/tests"]

[tool.coverage.run]
source = ["backend"]
omit = ["backend/tests/*"]

[tool.coverage.report]
fail_under = 80
show_missing = true
```

### 2.5 Test File Naming Convention

```
backend/
  tests/
    unit/
      test_agent_service.py
      test_session_service.py
      test_message_service.py
      test_ollama_adapter.py
      test_context_builder.py
    integration/
      test_agents_router.py
      test_sessions_router.py
      test_messages_router.py
      test_models_router.py
      test_health_router.py
      test_ws_streaming.py
    conftest.py
```

---

## 3. Frontend Test Plan

### 3.1 Scope

The frontend test suite covers all TypeScript/React code under `frontend/src/`. The coverage target is **70% line coverage** before the Phase 1 gate.

| Domain | Target files | Priority |
|---|---|---|
| Chat component | `components/chat/ChatWindow.tsx`, `components/chat/MessageBubble.tsx`, `components/chat/StreamingIndicator.tsx` | P0 |
| Persona panel | `components/agents/AgentCard.tsx`, `components/agents/PersonaForm.tsx`, `components/agents/ModelPicker.tsx` | P0 |
| Model config panel | `pages/settings.tsx` | P1 |
| WebSocket client hook | `hooks/useWebSocket.ts` | P0 |
| Session hook | `hooks/useSession.ts` | P0 |
| Chat hook | `hooks/useChat.ts` | P0 |
| API client | `lib/api.ts` | P1 |
| WebSocket client | `lib/ws.ts` | P1 |
| Utility functions | `lib/utils.ts` | P1 |

### 3.2 What to Test per Domain

#### Chat Component

- Renders an empty message list when `messages` prop is empty.
- Renders user and assistant messages with correct styling.
- Input textarea is disabled while a response is streaming.
- Submitting the form calls `onSend` callback with the trimmed message text.
- Pressing Enter (without Shift) submits the form.
- Pressing Shift+Enter inserts a newline instead of submitting.
- Streaming tokens are appended incrementally to the assistant bubble.
- "Stop" button appears during streaming and calls `onStop` when clicked.

#### PersonaPanel / Agent Components

- Renders the list of existing agents returned from the API.
- "New Agent" button opens the creation form.
- Creation form validates: name is required, model is required.
- Submitting a valid form calls the create API and closes the form.
- Clicking an agent in the list selects it (calls `onSelect` callback).
- Delete button shows a confirmation dialog before calling the delete API.
- Agent card shows flat model/temperature/top_p values.

#### Model Config Panel

- Renders temperature slider with correct min/max (0.0–2.0).
- Renders context length input.
- Renders top_p and top_k sliders.
- Renders repeat_penalty input.
- Value changes are reflected in component state.
- Dirty state triggers the "Save" button becoming active.
- Saving calls `PATCH /api/v1/agents/{id}` with only the changed fields.
- Model picker displays the list of available models from `GET /api/v1/models`.
- Setting a default model calls `PUT /api/v1/models/default`.

#### WebSocket Hook (`useWebSocket.ts`)

- Hook connects to the correct URL `ws://{host}/ws/sessions/{id}` on mount.
- Incoming `{"type": "stream_start", "message_id": "...", "session_id": "..."}` creates a new assistant message entry and shows the streaming indicator.
- The `message_id` from `stream_start` matches the `assistant_message_id` returned by the preceding REST call.
- Incoming `{"type": "stream_token", "message_id": "...", "content": "x"}` frames are appended to the token buffer.
- Incoming `{"type": "stream_end", "message_id": "...", "token_count": N, "finish_reason": "stop"}` sets `isStreaming` to `false`.
- Incoming `{"type": "stream_error", "message_id": "...", "error": "...", "message": "..."}` sets `error` state.
- Incoming `{"type": "session_updated", "session_id": "...", "title": "..."}` updates the session title in state.
- Incoming `{"type": "ping"}` is silently ignored (no state change).
- Hook disconnects cleanly on component unmount.
- Reconnection attempt is made after unexpected close.
- No messages are sent from the client over the WS connection (receive-only).

#### Session Hook (`useSession.ts`)

- Fetches session from API on mount with provided `sessionId`.
- Returns `isLoading: true` while the request is in-flight.
- Returns messages array populated from API response, ordered by `position` ASC.
- Sends user message via `POST /api/v1/sessions/{id}/messages` (REST) and receives `user_message_id` + `assistant_message_id` in response.
- Optimistically appends user message bubble immediately after REST call.
- Stores `assistant_message_id` for correlation with incoming `stream_start` WS event.

### 3.3 Tools

| Tool | Version | Purpose |
|---|---|---|
| Vitest | 1.x | Test runner and assertion library |
| React Testing Library | 14.x | Component rendering and user interaction |
| @testing-library/user-event | 14.x | Realistic browser event simulation |
| MSW (Mock Service Worker) | 2.x | Intercept API calls in tests |
| jsdom | 24.x | DOM environment for Vitest |
| @vitest/coverage-v8 | 1.x | Coverage instrumentation |

### 3.4 MSW Setup

MSW handlers are defined once and shared across all tests. Handlers reflect the 3-table schema and PATCH-based agent update.

```typescript
// frontend/src/tests/mocks/handlers.ts
import { http, HttpResponse } from "msw";

export const handlers = [
  // Agents
  http.get("/api/v1/agents", () =>
    HttpResponse.json([
      {
        id: "agent-1",
        name: "Coder",
        model: "codellama",
        temperature: 0.7,
        top_p: 0.95,
        top_k: 40,
        repeat_penalty: 1.1,
        context_length: 4096,
        system_prompt: "You are a coding assistant.",
        avatar_url: null,
        created_at: "2026-03-30T00:00:00Z",
        updated_at: "2026-03-30T00:00:00Z",
      },
    ])
  ),
  http.post("/api/v1/agents", async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json(
      { id: "agent-2", ...body, created_at: "2026-03-30T00:00:00Z", updated_at: "2026-03-30T00:00:00Z" },
      { status: 201 }
    );
  }),
  http.patch("/api/v1/agents/:agentId", async ({ params, request }) => {
    const body = await request.json();
    return HttpResponse.json({ id: params.agentId, ...body });
  }),
  http.delete("/api/v1/agents/:agentId", () => new HttpResponse(null, { status: 204 })),

  // Sessions
  http.get("/api/v1/sessions/:id", ({ params }) =>
    HttpResponse.json({
      id: params.id,
      agent_id: "agent-1",
      agent_name: "Coder",
      agent_model: "codellama",
      title: null,
      messages: [],
      created_at: "2026-03-30T00:00:00Z",
      updated_at: "2026-03-30T00:00:00Z",
    })
  ),

  // Messages — REST send, WS receive model
  http.post("/api/v1/sessions/:id/messages", async ({ params }) =>
    HttpResponse.json(
      { user_message_id: "msg-user-1", assistant_message_id: "msg-asst-1" },
      { status: 201 }
    )
  ),

  // Models
  http.get("/api/v1/models", () =>
    HttpResponse.json([{ name: "llama3", size: 4000000000 }])
  ),
  http.get("/api/v1/models/default", () =>
    HttpResponse.json({ model_id: "llama3" })
  ),
  http.put("/api/v1/models/default", async ({ request }) => {
    const body = await request.json();
    return HttpResponse.json({ model_id: body.model_id });
  }),

  // Health
  http.get("/api/v1/health", () =>
    HttpResponse.json({ status: "ok", ollama_connected: true, version: "0.1.0" })
  ),
];
```

```typescript
// frontend/src/tests/setup.ts
import { beforeAll, afterEach, afterAll } from "vitest";
import { server } from "./mocks/server";

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => server.resetHandlers());
afterAll(() => server.close());
```

The `onUnhandledRequest: "error"` setting ensures no test silently hits an unhandled route, preventing false positives.

### 3.5 Coverage Target

- **Minimum**: 70% line coverage across `frontend/src/`.
- **Enforcement**: `vitest --coverage --coverage.thresholds.lines=70` in CI.
- **Reports**: JSON for CI badge; HTML locally via `vitest --coverage --coverage.reporter=html`.

`vitest.config.ts` excerpt:

```typescript
export default defineConfig({
  test: {
    environment: "jsdom",
    setupFiles: ["./src/tests/setup.ts"],
    coverage: {
      provider: "v8",
      reporter: ["text", "lcov", "html"],
      thresholds: { lines: 70, functions: 70, branches: 65 },
      exclude: [
        "src/tests/**",
        "src/main.tsx",
        "src/vite-env.d.ts",
        "**/*.d.ts",
      ],
    },
  },
});
```

### 3.6 Test File Naming Convention

```
frontend/
  src/
    tests/
      components/
        ChatWindow.test.tsx
        MessageBubble.test.tsx
        StreamingIndicator.test.tsx
        AgentCard.test.tsx
        PersonaForm.test.tsx
        ModelPicker.test.tsx
      hooks/
        useWebSocket.test.ts
        useSession.test.ts
        useChat.test.ts
      lib/
        api.test.ts
        ws.test.ts
        utils.test.ts
      mocks/
        handlers.ts
        server.ts
      setup.ts
  e2e/
    pages/
      AppPage.ts
      PersonaFormPage.ts
      ChatPage.ts
      SessionSidebar.ts
      ModelConfigPage.ts
    fixtures/
      testFixtures.ts
    flows/
      E2E-01.spec.ts
      E2E-02.spec.ts
      E2E-03.spec.ts
      E2E-04.spec.ts
      E2E-05.spec.ts
      E2E-06.spec.ts
      E2E-07.spec.ts
      E2E-08.spec.ts
      E2E-09.spec.ts
    global.setup.ts
    global.teardown.ts
```

---

## 4. E2E Test Plan

### 4.1 Critical User Flows

The E2E suite focuses exclusively on flows that cannot be verified by unit or integration tests — flows that cross the full stack (browser → FastAPI → SQLite → Ollama adapter).

| Flow ID | Description | Priority |
|---|---|---|
| E2E-01 | Create agent → start chat → receive streamed response | P0 |
| E2E-02 | Reload page → session history persists | P0 |
| E2E-03 | Edit agent (name, system prompt, model, temperature) | P1 |
| E2E-04 | Delete agent with associated sessions | P1 |
| E2E-05 | Start multiple sessions for the same agent | P1 |
| E2E-06 | Export session (JSON and Markdown) via session export flow | P2 |
| E2E-07 | Model Config Panel: list models, set default, verify badge | P1 |
| E2E-08 | Welcome/empty state screen: CTAs navigate correctly | P1 |
| E2E-09 | Session sidebar dropdown: rename session, verify title updates | P1 |

#### E2E-01: Create Agent → Chat → Streamed Response (detailed)

This flow exercises the REST-send / WS-receive model:

1. Navigate to `/`.
2. Click "New Agent".
3. Fill in name ("Test Bot"), model ("llama3"), system prompt ("You are a test bot.").
4. Click "Create". Assert agent appears in sidebar.
5. Click agent → assert chat view opens and WS connection to `ws://.../ws/sessions/{id}` is established.
6. Type "Hello" in message input. Press Enter.
7. Assert `POST /api/v1/sessions/{id}/messages` is called and returns `{user_message_id, assistant_message_id}`.
8. Assert user bubble with "Hello" appears immediately (optimistic render).
9. Assert streaming indicator appears.
10. Assert WS receives `stream_start` event with `message_id` matching the `assistant_message_id` from the REST response.
11. Assert assistant bubble appears and text accumulates as `stream_token` events arrive.
12. Assert streaming indicator disappears after `stream_end` event is received.
13. Assert assistant message is non-empty.
14. Assert a `session_updated` WS event arrives with an auto-generated `title` (session in sidebar now shows the title).

#### E2E-02: Session Persistence

1. Complete E2E-01 (or seed data — see section 4.3).
2. Note the URL path (e.g., `/sessions/abc123`).
3. Reload the page (`page.reload()`).
4. Assert the same messages are visible without re-sending anything.
5. Assert the agent name in the header matches.

#### E2E-06: Session Export Flow

1. Open an existing session with messages.
2. Open the session's `[...]` dropdown in the sidebar.
3. Click "Export (JSON)".
4. Assert a JSON file is downloaded containing the session and messages.
5. Repeat: click "Export (Markdown)".
6. Assert a Markdown file is downloaded with correct content.

#### E2E-07: Model Config Panel

1. Navigate to `/settings` (or the settings/models page).
2. Assert the list of available models loads (sourced from `GET /api/v1/models`).
3. Click a model that is not currently the default.
4. Assert "Set as Default" button is enabled; click it.
5. Assert `PUT /api/v1/models/default` is called.
6. Assert a "Default" badge appears on the selected model.

#### E2E-08: Welcome/Empty State Screen

1. Start with no sessions seeded (clean state).
2. Navigate to `/`.
3. Assert the welcome/empty state screen renders (no session list, CTA visible).
4. Assert "New Session" CTA button is visible.
5. Assert "Create Agent" CTA navigates to `/agents`.
6. Navigate back to `/`. Assert "New Session" CTA navigates to the agent selection flow.

#### E2E-09: Session Sidebar Dropdown — Rename

1. Open an existing session in the sidebar.
2. Hover over the session item to reveal the `[...]` dropdown button.
3. Click the `[...]` dropdown button.
4. Click "Rename".
5. Assert an inline input or modal appears with the current title pre-filled.
6. Clear and type a new name ("Renamed Session").
7. Confirm (press Enter or click "Save").
8. Assert `PATCH /api/v1/sessions/{id}` is called with `{"title": "Renamed Session"}`.
9. Assert the sidebar session item now displays "Renamed Session".

### 4.2 Playwright Page Object Model

Each logical UI surface has its own Page Object. Page Objects own all locators and expose semantic action methods. Tests never contain raw `page.locator()` calls.

```
frontend/e2e/
  pages/
    AppPage.ts          # top-level navigation, sidebar
    PersonaFormPage.ts  # create/edit agent modal
    ChatPage.ts         # chat view, message input, bubbles
    SessionSidebar.ts   # session list, session selection, dropdown actions
    ModelConfigPage.ts  # model list, default model controls
  fixtures/
    testFixtures.ts     # extends Playwright test with shared page objects
  flows/
    E2E-01.spec.ts
    E2E-02.spec.ts
    E2E-03.spec.ts
    E2E-04.spec.ts
    E2E-05.spec.ts
    E2E-06.spec.ts
    E2E-07.spec.ts
    E2E-08.spec.ts
    E2E-09.spec.ts
  global.setup.ts       # seed data or health-check before suite
  global.teardown.ts    # clean up test data
```

Example Page Object:

```typescript
// frontend/e2e/pages/PersonaFormPage.ts
import { type Page, type Locator } from "@playwright/test";

export class PersonaFormPage {
  readonly nameInput: Locator;
  readonly modelSelect: Locator;
  readonly systemPromptInput: Locator;
  readonly submitButton: Locator;

  constructor(private page: Page) {
    this.nameInput = page.getByLabel("Agent name");
    this.modelSelect = page.getByLabel("Model");
    this.systemPromptInput = page.getByLabel("System prompt");
    this.submitButton = page.getByRole("button", { name: "Create" });
  }

  async fill(name: string, model: string, systemPrompt: string) {
    await this.nameInput.fill(name);
    await this.modelSelect.selectOption(model);
    await this.systemPromptInput.fill(systemPrompt);
  }

  async submit() {
    await this.submitButton.click();
    await this.page.waitForURL(/\/sessions\//);
  }
}
```

Example test — E2E-01 covering REST-send / WS-receive flow:

```typescript
// frontend/e2e/flows/E2E-01.spec.ts
import { test, expect } from "../fixtures/testFixtures";

test("create agent and receive streamed response via REST+WS", async ({
  appPage,
  personaForm,
  chat,
}) => {
  await appPage.goto();
  await appPage.clickNewAgent();
  await personaForm.fill("Test Bot", "llama3", "You are a test bot.");
  await personaForm.submit();

  // Verify WS connection is established on session open
  // (WS is receive-only; user messages go via REST)
  await chat.sendMessage("Hello"); // triggers POST /sessions/{id}/messages
  await expect(chat.lastUserBubble).toHaveText("Hello");
  await expect(chat.streamingIndicator).toBeVisible();
  // stream_start → stream_token(s) → stream_end
  await expect(chat.streamingIndicator).not.toBeVisible({ timeout: 15_000 });
  await expect(chat.lastAssistantBubble).not.toBeEmpty();
  // session_updated event auto-generates title
  await expect(chat.sessionTitle).not.toBeEmpty();
});
```

### 4.3 Test Data Strategy

Two strategies are used depending on the test flow:

| Strategy | When to use | Implementation |
|---|---|---|
| **Seed via API** | Flows that require pre-existing data (E2E-02, E2E-05) | `global.setup.ts` calls `POST /api/v1/agents` and `POST /api/v1/sessions` directly |
| **UI creation** | Flows that test the creation UI itself (E2E-01, E2E-03) | Performed within the test via Page Objects |

`global.setup.ts` seeds a "CI Seed Agent" and one session so that persistence tests do not depend on E2E-01 completing first. This removes ordering dependencies between tests.

```typescript
// frontend/e2e/global.setup.ts
import { request } from "@playwright/test";

async function globalSetup() {
  const api = await request.newContext({ baseURL: "http://localhost:8000" });

  // Create seed agent using 3-table schema flat fields
  const agent = await api.post("/api/v1/agents", {
    data: {
      name: "CI Seed Agent",
      model: "llama3",
      system_prompt: "Seed.",
      temperature: 0.7,
      top_p: 0.95,
      top_k: 40,
      repeat_penalty: 1.1,
      context_length: 4096,
    },
  });
  const agentData = await agent.json();

  // Session uses direct agent_id FK
  await api.post("/api/v1/sessions", {
    data: { agent_id: agentData.id },
  });
  await api.dispose();
}

export default globalSetup;
```

Test data teardown calls `DELETE /api/v1/agents/{id}` in `global.teardown.ts` to hard-delete all seeded data after the suite (no cascade parameter needed — hard deletes are the only delete type in Phase 1).

### 4.4 Browser Targets

| Environment | Browsers | Rationale |
|---|---|---|
| CI (every PR to `main`) | Chromium only | Speed; Chromium covers ~70% of real users |
| Local development | Chromium, Firefox, WebKit | Full cross-browser confidence before PR |

`playwright.config.ts` excerpt:

```typescript
import { defineConfig, devices } from "@playwright/test";

const isCI = !!process.env.CI;

export default defineConfig({
  testDir: "./e2e/flows",
  fullyParallel: true,
  forbidOnly: isCI,
  retries: isCI ? 2 : 0,
  workers: isCI ? 2 : undefined,
  reporter: isCI ? "github" : "html",
  globalSetup: "./e2e/global.setup.ts",
  globalTeardown: "./e2e/global.teardown.ts",
  use: {
    baseURL: "http://localhost:5173",
    trace: "on-first-retry",
    screenshot: "only-on-failure",
    video: "retain-on-failure",
  },
  projects: isCI
    ? [{ name: "chromium", use: { ...devices["Desktop Chrome"] } }]
    : [
        { name: "chromium", use: { ...devices["Desktop Chrome"] } },
        { name: "firefox", use: { ...devices["Desktop Firefox"] } },
        { name: "webkit", use: { ...devices["Desktop Safari"] } },
      ],
  webServer: {
    command: "make dev",
    url: "http://localhost:5173",
    reuseExistingServer: !isCI,
    timeout: 60_000,
  },
});
```

### 4.5 Ollama in E2E

In CI, Ollama is replaced by a lightweight stub server (a simple HTTP server returning deterministic NDJSON) started by `global.setup.ts`. The stub is toggled via `TESTING=true` env var in the backend, which swaps the real `OllamaAdapter` for `StubOllamaAdapter`. This eliminates network dependency, flakiness from model latency, and CI storage costs from pulling LLM model weights.

The stub must respond to both:
- `POST /api/chat` — returns a deterministic NDJSON stream (primary endpoint).
- `POST /api/generate` — returns a deterministic NDJSON stream (utility: title generation).
- `GET /api/tags` — returns a fixed model list.

---

## 5. CI Integration

### 5.1 Workflow Structure

The GitHub Actions CI is defined in `.github/workflows/ci.yml` (owned by DevOps Agent). The CI structure is as agreed in ARCHITECTURE.md after cross-review:

```
On every push (all branches):
  backend-lint     ─┐
  backend-unit     ─┤ parallel (no needs: dependencies)
  frontend-lint    ─┤
  frontend-unit    ─┘

On PR to main (additionally, after the above pass):
  backend-integration  (sequential — after backend-unit passes)
  frontend-e2e         (Playwright, Chromium only)
  coverage-upload      (after all tests pass)
```

### 5.2 What Runs on Every Push

All four jobs run in parallel with no ordering dependencies between them.

| Job | Command | Timeout | Fail policy |
|---|---|---|---|
| backend-lint | `ruff check backend/ && mypy backend/` | 2 min | Fail fast |
| backend-unit | `pytest backend/tests/unit/ --cov=backend --cov-report=term-missing` | 5 min | Fail fast |
| frontend-lint | `pnpm --filter frontend lint && pnpm --filter frontend tsc --noEmit` | 2 min | Fail fast |
| frontend-unit | `pnpm --filter frontend test --run --coverage` | 5 min | Fail fast |

### 5.3 What Runs Only on PR to `main`

| Job | Command | Timeout | Fail policy |
|---|---|---|---|
| backend-integration | `pytest backend/tests/integration/ --cov=backend --cov-append` | 10 min | Fail fast |
| frontend-e2e | `playwright test --project=chromium` | 10 min | Collect all (retries=2) |
| coverage-upload | `codecov --token=$CODECOV_TOKEN` | 2 min | Fail if delta > -5% |

### 5.4 Fail-Fast vs. Collect-All Policy

- **Unit and integration tests**: Fail fast (`-x` flag for pytest, default for Vitest). The first failure stops the run. This keeps feedback loops short during active development.
- **E2E tests**: Collect all failures (`--reporter=github` in Playwright) with `retries: 2`. This is because E2E failures are sometimes infrastructure-related and retrying surfaces true flakiness vs. real failures. All failures are reported together so the PR author sees the full picture.

### 5.5 Flakiness Handling

1. **Playwright retries**: `retries: 2` in CI. A test that passes on the second or third attempt is marked as "flaky" (not "failed") by Playwright's GitHub reporter.
2. **Flakiness quarantine**: Any test that fails more than 2 times in 5 consecutive CI runs is moved to `e2e/flows/quarantine/` and tagged `@quarantine`. It no longer blocks CI but still runs, and its failures are reported as warnings.
3. **Flakiness resolution SLA**: Quarantined tests must be fixed or deleted within 2 sprints. The QA Agent is responsible for filing a bug report (see section 6.4) for each quarantined test.
4. **Deterministic waits**: All Playwright tests use `expect(locator).toBeVisible()` and `waitForURL()` instead of `page.waitForTimeout()`. Fixed `sleep` calls in tests are prohibited.
5. **Network isolation**: E2E tests in CI use the stub Ollama adapter (section 4.5) to eliminate flakiness from model response latency.

### 5.6 CI Environment Variables

| Variable | Set by | Purpose |
|---|---|---|
| `DATABASE_URL` | CI job env | `sqlite:///./test.db` (file-based for E2E, in-memory for unit/integration) |
| `OLLAMA_BASE_URL` | CI job env | Points to stub server in E2E; transport-mocked in unit tests |
| `TESTING` | CI job env | `true` — enables stub adapter swap in backend |
| `CODECOV_TOKEN` | GitHub secret | Coverage upload |
| `CI` | GitHub Actions default | Enables Playwright CI mode |

---

## 6. QA Agent Operating Procedure

### 6.1 Integration Test Schedule

Integration tests are written by the QA Agent after each Backend Lead deliverable is merged to `main`.

| Trigger | QA action | Branch naming |
|---|---|---|
| Backend D2 merged (SQLite models) | Write DB-layer integration tests | `phase1/qa/integration-models` |
| Backend D3 merged (Ollama adapter) | Write Ollama adapter integration tests | `phase1/qa/integration-ollama` |
| Backend D4 merged (Agent engine) | Write context-building integration tests | `phase1/qa/integration-engine` |
| Backend D5 merged (REST + WS API) | Write full API integration tests | `phase1/qa/integration-api` |
| Backend D6 merged (pytest suite) | Review Backend Lead's own tests, fill gaps | `phase1/qa/integration-gap-fill` |

Each QA branch is a PR targeting `main` and must pass the full CI suite before requesting Architect review.

### 6.2 E2E Test Schedule

E2E tests are written after **Frontend Lead D4** (Chat UI with streaming) is merged, because that is the earliest point at which the full create-agent → chat → stream flow is usable in a browser.

| Trigger | QA action | Branch |
|---|---|---|
| Frontend D4 merged | Implement E2E-01, E2E-02 (P0 flows) | `phase1/qa/e2e-core` |
| Frontend D5 merged (Persona/Agent panel) | Implement E2E-03, E2E-04 | `phase1/qa/e2e-persona` |
| Frontend D6 merged (Model Config Panel) | Implement E2E-07 | `phase1/qa/e2e-models` |
| Frontend D7 merged (Session sidebar) | Implement E2E-05, E2E-08, E2E-09 | `phase1/qa/e2e-sessions` |
| Phase 1 gate | Run full suite locally (all browsers), produce phase report | — |

### 6.3 Phase 1 Completion Report

Before the Phase 1 human review gate, the QA Agent produces `docs/phase1-qa-report.md` containing:

- Total test count (unit / integration / E2E) and pass rate.
- Coverage summary (backend % / frontend %).
- List of quarantined tests with justification.
- List of known gaps (untested code paths with rationale).
- Sign-off statement: "All P0 flows are green in Chromium CI."

### 6.4 Bug Report Format

All bugs found during QA work are filed as GitHub Issues with the label `bug` and `qa`. The standard format is:

```markdown
## Bug Report

**ID**: BUG-{YYYYMMDD}-{N}
**Severity**: P0 / P1 / P2
**Found by**: QA Agent (automated test / exploratory)
**Phase deliverable**: Backend D{N} / Frontend D{N}

### Summary
One-sentence description.

### Steps to Reproduce
1. ...
2. ...
3. ...

### Expected Behavior
What should happen.

### Actual Behavior
What actually happens. Include error message, stack trace, or screenshot.

### Test that Caught This
Link to test file and line number, or "Exploratory — no automated test yet."

### Proposed Fix
Optional: hypothesis about root cause.

### Acceptance Criteria for Fix
- [ ] The test `test_name_here` passes.
- [ ] No regression in related tests.
```

**Severity definitions**:

| Severity | Definition | Resolution SLA |
|---|---|---|
| P0 | Blocks a critical user flow (E2E-01 or E2E-02) | Must fix before merge to `main` |
| P1 | Degrades functionality but workaround exists | Must fix before Phase 1 gate |
| P2 | Minor / cosmetic / edge case | Fix in next sprint or accept as known |

### 6.5 Signaling Test Failures to Architect

The QA Agent signals failures through the following escalation path:

1. **CI failure on a PR**: The PR is automatically blocked (CI required status check). The QA Agent leaves a PR review comment tagging `@Architect` with the test name, failure message, and severity assessment.

2. **Unexpected regression on `main`**: The QA Agent files a P0 bug report immediately and opens a draft PR with the subject `[phase1/qa] REGRESSION: {brief description}`, tagging the Architect and the Backend or Frontend Lead whose deliverable introduced the regression.

3. **Systemic flakiness** (>3 tests quarantined simultaneously): The QA Agent writes `BLOCKER: Systemic flakiness in E2E suite — [description]` to the Architect. This is a Level 2 issue (Architect decides on remediation strategy).

4. **Coverage drop below minimum**: If a new PR drops backend coverage below 80% or frontend below 70%, the QA Agent blocks the PR review and posts: `COVERAGE GATE FAILED: backend {X}% (min 80%) / frontend {Y}% (min 70%). Do not merge until fixed.`

5. **Level 3 blockers**: Any issue requiring a product behavior decision (e.g., "the API contract is ambiguous about session ownership semantics") is escalated with `BLOCKER: [description]` to stdout, which stops the QA Agent and requires human input before proceeding.

---

## Appendix A: Quick Reference Commands

```bash
# Run all backend tests with coverage
cd backend && pytest --cov=backend --cov-report=term-missing -v

# Run backend unit tests only (fast)
cd backend && pytest tests/unit/ -v

# Run backend integration tests only
cd backend && pytest tests/integration/ -v

# Run frontend tests with coverage
cd frontend && pnpm test --run --coverage

# Run frontend tests in watch mode
cd frontend && pnpm test

# Run E2E tests (Chromium, CI mode)
cd frontend && pnpm exec playwright test --project=chromium

# Run E2E tests (all browsers, local)
cd frontend && pnpm exec playwright test

# Open Playwright UI mode (local debugging)
cd frontend && pnpm exec playwright test --ui

# Show Playwright HTML report
cd frontend && pnpm exec playwright show-report
```

---

## Appendix B: Dependency Versions (pinned at Phase 0)

| Package | Version |
|---|---|
| pytest | 8.x |
| pytest-asyncio | 0.23.x |
| pytest-cov | 5.x |
| httpx | 0.27.x |
| vitest | 1.x |
| @testing-library/react | 14.x |
| @testing-library/user-event | 14.x |
| msw | 2.x |
| @playwright/test | 1.44.x |
| @vitest/coverage-v8 | 1.x |

Versions are locked in `backend/requirements-dev.txt` and `frontend/package.json`. The DevOps Agent is responsible for keeping these in sync with the base Docker image.

Note: `respx` and `pytest-httpserver` have been removed from the dependency list. The primary Ollama mocking strategy is `httpx.AsyncBaseTransport` (FakeTransport), which requires no additional library beyond `httpx` itself.
