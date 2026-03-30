# Frontend Lead Cross-Review

**Author**: Frontend Lead
**Date**: 2026-03-30
**Phase**: 0 — Architecture gate review
**Status**: For Architect review

---

## Conflicts Found

### CONFLICT-01: WebSocket URL path mismatch (Critical)

**What ADR-003 and ARCHITECTURE.md say**:
```
WS /ws/sessions/{session_id}/chat
```

**What api-contract-feedback.md (my document) says**:
```
ws://localhost:8000/ws/sessions/:sessionId
```
No `/chat` suffix.

**What backend-spike.md (Backend Lead) implements**:
```python
@router.websocket("/ws/chat/{session_id}")
```
Different structure entirely — `/ws/chat/{session_id}` with the resource name before the ID.

Three documents give three different WebSocket URL patterns:
- ADR-003: `/ws/sessions/{session_id}/chat`
- My api-contract-feedback.md: `/ws/sessions/{sessionId}`
- backend-spike.md: `/ws/chat/{session_id}`

**Impact**: The frontend `useWebSocket.ts` hook will connect to the wrong endpoint unless this is resolved before implementation begins.

**Proposed resolution**: Standardize on `/ws/sessions/{session_id}` (my contract document's version). This keeps the session as the primary resource, is RESTful-consistent, and omits the redundant `/chat` suffix. Backend Lead must update `backend-spike.md` and `ws.py` to match. ADR-003 must be updated by the Architect.

---

### CONFLICT-02: WebSocket event type names — "token"/"done" vs "stream_token"/"stream_end"/"stream_start" (Critical)

**What ADR-003 and ARCHITECTURE.md say**:
```json
{ "type": "token", "content": "..." }
{ "type": "done", "message_id": "..." }
{ "type": "error", "message": "..." }
```

**What backend-spike.md implements**:
```json
{ "type": "stream_start" }
{ "type": "token", "content": "..." }
{ "type": "stream_end" }
{ "type": "error", "code": "...", "detail": "..." }
```
The Backend Lead added `stream_start` and renamed `done` to `stream_end`.

**What api-contract-feedback.md (my document) defines**:
```json
{ "type": "stream_start", ... }
{ "type": "stream_token", ... }   // note: "stream_token" not "token"
{ "type": "stream_end", ... }
{ "type": "stream_error", ... }   // note: "stream_error" not "error"
{ "type": "ping", ... }
```
My document uses `stream_token` and `stream_error`, not `token` and `error`.

**Three-way inconsistency**:

| Event | ADR-003 / ARCHITECTURE.md | backend-spike.md | api-contract-feedback.md (mine) |
|---|---|---|---|
| Per-token | `token` | `token` | `stream_token` |
| Stream start | (absent) | `stream_start` | `stream_start` |
| Stream complete | `done` | `stream_end` | `stream_end` |
| Error | `error` | `error` | `stream_error` |

**Impact**: The frontend state machine in `useWebSocket.ts` will be coded against one set of type strings. If the backend emits different type strings, the entire chat stream will be silently broken — tokens will be ignored, streaming indicator will never clear, send button will never re-enable.

**Proposed resolution**: Adopt my api-contract-feedback.md naming as canonical: `stream_start`, `stream_token`, `stream_end`, `stream_error`. This is more descriptive and unambiguous. ADR-003 and ARCHITECTURE.md must be updated. The backend-spike.md `stream_end` is already aligned on the compound name; the Backend Lead only needs to rename `token` → `stream_token` and `error` → `stream_error` in the implementation.

---

### CONFLICT-03: Error event field name — "message" vs "detail" (Moderate)

**What ADR-003 and ARCHITECTURE.md say**:
```json
{ "type": "error", "message": "..." }
```

**What backend-spike.md implements**:
```json
{ "type": "error", "code": "ollama_unavailable", "detail": str(exc) }
```
Uses `detail` not `message`.

**What api-contract-feedback.md (my document) says**:
```json
{ "type": "stream_error", "error_code": "...", "message": "..." }
```
Uses `message` not `detail`, and uses `error_code` not `code`.

**Impact**: Frontend error handler reads `event.message` (my contract) or `event.error_code` (my contract), but backend sends `event.detail` and `event.code`. Error display in the chat UI will fail silently.

**Proposed resolution**: Use `error_code` (snake_case, explicit) and `message` (consistent with REST error envelope in §7 of api-contract-feedback.md). Backend Lead updates `ws.py` to match.

---

### CONFLICT-04: WebSocket is receive-only vs. bidirectional (Moderate)

**What ADR-003 says**:
```json
Client → Server: { "type": "message", "content": "user text here" }
```
ADR-003 defines client-to-server messages as part of the WS protocol.

**What api-contract-feedback.md (my document) says**:
"The frontend currently sends no messages over WebSocket (REST is used for actions)."

My contract fundamentally changed the interaction model: user messages go via REST POST, the WebSocket is receive-only (server pushes tokens). ADR-003's original design sends user messages over the WebSocket.

**What backend-spike.md implements**:
```python
raw = await websocket.receive_text()
request = json.loads(raw)
model: str = request["model"]
messages: list[dict] = request["messages"]
```
The Backend Lead implemented the ADR-003 model — the client sends the full message history and model over WebSocket. This is a major structural divergence from my api-contract-feedback.md design.

**Impact**: The frontend hook, the REST client, and the WS state machine are all designed around my REST-first model. The backend has implemented an entirely different message-passing model that also requires the frontend to send `model` and `messages` (the full history) over the socket — a responsibility my contract assigns to the backend's agent engine.

**Proposed resolution**: This is a significant architectural decision that requires Architect resolution (flagged in my Open Question #3). My recommendation remains the REST-first model for the reasons stated in api-contract-feedback.md §3.1: reliable persistence confirmation via HTTP 201, no ordering ambiguity, simpler error handling. The Backend Lead's WS implementation must be revised accordingly. This must be decided before Phase 1 D5 begins.

---

### CONFLICT-05: Data model — Agent no longer has inline model/temperature fields (Critical)

**What ARCHITECTURE.md and ADR-002 say**:
```
Agent
  model: str          -- Ollama model name, e.g. "llama3"
  temperature: float  -- default 0.7
  context_length: int -- default 4096
```
The Agent table stores model configuration fields directly (flat structure, ADR-002 explicitly rejected a separate AgentConfig table).

**What sqlite-schema.md (Backend Lead) implements**:
The Backend Lead introduced a new `model_config` table and changed Agent to hold a `model_config_id` FK instead of inline `model`, `temperature`, `context_length`. The Agent table no longer has these columns directly.

**What api-contract-feedback.md (my document) defines**:
My API shapes expose an Agent object like:
```json
{
  "model_id": "mistral:latest",
  "temperature": 0.7,
  "context_length": 4096,
  "top_p": 0.9,
  "top_k": 40,
  "repeat_penalty": 1.1
}
```
My agent response shape is flat — all parameters directly on the agent object. There is no `model_config_id` field and no separate model config endpoint in my API contract.

**Impact**:
1. My Create/Edit Agent form (`ui-wireframe.md §5`) directly binds temperature, top_p, top_k, repeat_penalty, context_length fields to the agent object. If the backend normalizes these into a `model_config` join, the form submission and the API contract break.
2. My `GET /agents` response shape does not include `model_config_id`. The frontend would need to make a second request to `GET /model-configs/:id` to get model parameters — which is not in my API contract at all.
3. The Session sidebar shows "agent_name · model" (from the denormalized session response). The `model_id` field I defined on the agent response requires a join through `model_config` on the backend before serialization.

**Note**: ADR-002 explicitly rejected this design ("Separate AgentConfig table: Rejected — over-normalization. Config belongs on Agent directly for Phase 1 simplicity."). The Backend Lead's sqlite-schema.md overrides an accepted ADR without creating a new ADR. This is a process violation as well as a technical conflict.

**Proposed resolution**: One of two paths (Architect decides):
- **Path A (recommended for Phase 1)**: Revert to ADR-002's flat Agent schema. The Backend Lead removes `model_config` and restores inline fields. My API contract remains valid.
- **Path B**: Accept the Backend Lead's schema but create ADR-004 superseding ADR-002, and update my API contract to expose `model_config` as a first-class resource (`GET/POST/PATCH /model-configs`). My Agent form would need a model-config picker or inline creation. This adds significant scope to Phase 1.

---

### CONFLICT-06: Session data model — `agent_id` FK vs. `session_agent` join table (Critical)

**What ARCHITECTURE.md, ADR-002, and my api-contract-feedback.md say**:
```
Session
  agent_id: UUID FK → Agent
```
One session belongs to exactly one agent. My API contract reflects this:
```json
POST /sessions  →  { "agent_id": "..." }
GET /sessions   →  items[].agent_id, items[].agent_name
```

**What sqlite-schema.md (Backend Lead) implements**:
The session table has no `agent_id` column. Instead, a `session_agent` join table links sessions to one or more agents with a `pipeline_order` column. A session can have multiple agents.

**Impact**:
1. `POST /sessions` body sends `{"agent_id": "..."}` per my contract, but the backend schema has no agent_id on session. The backend would need to create a `session_agent` row instead — this is not documented anywhere in the API contract.
2. `GET /sessions` response must include `agent_name` and `model_id` (denormalized per my contract, §2.2). With a join table this becomes more complex — which agent's name and model do you denormalize for a multi-agent session?
3. The New Session flow in `ui-wireframe.md §3` has a single "Select agent" dropdown — it assumes one agent per session.
4. The Chat header in `ui-wireframe.md §4` shows a single agent name and model — also single-agent assumed.

**Proposed resolution**: This is an architectural scope change (multi-agent sessions in Phase 1 vs. Phase 2). ADR-002 and ARCHITECTURE.md do not mention multi-agent sessions as a Phase 1 requirement. The Backend Lead appears to have added this capability speculatively. Recommend the Architect decide: if multi-agent sessions are Phase 1 scope, new ADR needed, my API contract needs a major revision, and the UI needs to be redesigned. If they are Phase 2 scope, the Backend Lead should revert to a simple `agent_id` FK on session as ADR-002 specifies.

---

### CONFLICT-07: Migration strategy — create_all vs. Alembic (Minor)

**What ADR-002 says**:
"Phase 1: `SQLModel.metadata.create_all(engine)` on startup (create-if-not-exists). Phase 2: Introduce Alembic."

**What sqlite-schema.md (Backend Lead) implements**:
Alembic is used from Phase 1. The backend schema doc shows full Alembic `env.py` and `alembic revision --autogenerate` workflow.

**Impact**: Minimal functional impact on the frontend. However, `make dev-db` (Alembic) vs. auto-create at startup changes the developer workflow. The DevOps `local-dev-stack.md` does not mention `make dev-db` — this target is missing from the Makefile definition.

**Proposed resolution**: Accept Alembic in Phase 1 (it is a better practice and the Backend Lead's rationale is sound), but:
1. Create ADR-004 or amend ADR-002 to reflect the Alembic decision.
2. DevOps Agent must add `make dev-db` (runs `alembic upgrade head`) to the Makefile and document it in `local-dev-stack.md`.

---

### CONFLICT-08: HTTP method — PUT vs. PATCH for agent/session updates (Minor)

**What ARCHITECTURE.md says**:
```
PUT /api/v1/agents/{id}  → update agent
```

**What api-contract-feedback.md (my document) says**:
```
PATCH /agents/:agentId   -- partial update (not PUT)
PATCH /sessions/:sessionId
```
My contract explicitly requests PATCH over PUT and provides rationale (partial updates, no overwrite of concurrent fields).

**Impact**: If the backend implements PUT (full replacement), the frontend PATCH calls will fail with 405 Method Not Allowed.

**Proposed resolution**: Backend Lead implements PATCH, not PUT. ARCHITECTURE.md is updated to reflect PATCH. My rationale in api-contract-feedback.md §2.1 stands.

---

### CONFLICT-09: Database env var name mismatch (Minor)

**What local-dev-stack.md (DevOps) says**:
```
DATABASE_URL  →  sqlite:////app/data/app.db
```

**What sqlite-schema.md (Backend Lead) says**:
```
APP_DATABASE_URL  →  sqlite+aiosqlite:///./local.db
```
Two different env var names (`DATABASE_URL` vs `APP_DATABASE_URL`) and two different default paths (`/app/data/app.db` vs `./local.db`). Also, the backend-spike config uses `APP_` prefix for all env vars (e.g., `APP_OLLAMA_BASE_URL`) but DevOps uses `OLLAMA_BASE_URL` without the prefix.

**Impact**: The backend container will fail to find the database if the env var name does not match what `pydantic-settings` expects. This is a day-one runtime breakage.

**Proposed resolution**: Standardize on `APP_` prefix as defined in backend-spike.md (this matches pydantic-settings `env_prefix = "APP_"`). DevOps Agent must update `local-dev-stack.md` to use `APP_DATABASE_URL`, `APP_OLLAMA_BASE_URL`, etc.

---

## Gaps Found

### GAP-01: `model_config` has no API surface (from my perspective)

The Backend Lead introduced a `model_config` table, but neither ARCHITECTURE.md nor my api-contract-feedback.md defines any REST endpoints for it (`GET /model-configs`, `POST /model-configs`, etc.). The Model Config Panel in `ui-wireframe.md §6` is designed around listing Ollama models, not managing named presets. If the Backend Lead's `model_config` table is kept, the frontend needs:

- `GET /model-configs` — list all presets
- `POST /model-configs` — create preset
- `PATCH /model-configs/:id` — update preset
- `DELETE /model-configs/:id` — delete preset

These endpoints are absent from my api-contract-feedback.md and from ARCHITECTURE.md. This is a blocking gap if Path B of CONFLICT-05 is chosen.

---

### GAP-02: MSW handlers in testing-strategy.md are incomplete

The QA Agent's MSW handler setup (`testing-strategy.md §3.4`) covers only:
```
GET  /api/agents
POST /api/agents
GET  /api/sessions/:id
```

Missing from MSW handlers (all required by my api-contract-feedback.md):
- `GET /api/v1/agents/:id`
- `PATCH /api/v1/agents/:id`
- `DELETE /api/v1/agents/:id`
- `GET /api/v1/sessions` (list)
- `POST /api/v1/sessions`
- `PATCH /api/v1/sessions/:id`
- `DELETE /api/v1/sessions/:id`
- `GET /api/v1/sessions/:id/messages`
- `POST /api/v1/sessions/:id/messages`
- `GET /api/v1/models`
- `GET /api/v1/models/:modelId`
- `GET /api/v1/models/default`
- `PUT /api/v1/models/default`
- `DELETE /api/v1/models/default`
- `GET /api/v1/health`
- `POST /api/v1/sessions/:id/export`
- `POST /api/v1/sessions/:id/messages/:messageId/regenerate`
- `DELETE /api/v1/sessions/:id/messages` (clear history)
- `GET /api/v1/sessions/:id/token-count`

Also, the MSW handlers use `/api/agents` (no version prefix) while my contract specifies `/api/v1/agents`. With `onUnhandledRequest: "error"`, any test exercising a versioned endpoint will fail immediately.

Additionally, the MSW handlers do not set up a WebSocket mock. The frontend's `useWebSocket` hook cannot be unit-tested without a WS mock handler (MSW 2.x supports WebSocket interception via `ws()` handler). This gap means the `useWebSocket.test.ts` tests listed in the QA strategy will likely require a real or mocked WS server beyond what is currently planned.

---

### GAP-03: No `ws.ts` WebSocket client file in monorepo-layout.md

ARCHITECTURE.md lists `src/lib/ws.ts` as a required frontend file:
```
Lib (src/lib/): api.ts (REST client), ws.ts (WebSocket client), types.ts
```

But `monorepo-layout.md` defines:
```
frontend/src/lib/
  api.ts
  types.ts
  utils.ts
```
`ws.ts` is absent from the monorepo layout. The WebSocket client is a significant piece of code (connection management, reconnect logic, event parsing, the discriminated union state machine). It should be a separate `ws.ts` module, not embedded inside the `useWebSocket.ts` hook.

---

### GAP-04: No `useChat` or `usePersonas` hooks in monorepo-layout.md

ARCHITECTURE.md lists these hooks:
```
Hooks (src/hooks/): useChat, useWebSocket, usePersonas, useSessions
```

But `monorepo-layout.md` defines only:
```
frontend/src/hooks/
  useWebSocket.ts
  useAgent.ts
  useSession.ts
```

Gaps:
- `useChat` is absent (ARCHITECTURE.md lists it; it is the primary hook composing WebSocket state + session messages for the Chat View).
- `usePersonas` is listed in ARCHITECTURE.md but renamed to `useAgent.ts` in monorepo-layout.md — minor, acceptable if consistent.
- `useSessions` (plural, matches `useSession.ts`) — minor name difference, acceptable.

The missing `useChat` hook is significant. The Chat View (`ui-wireframe.md §4`) requires a hook that combines: WebSocket stream state, message list, send action, streaming indicator state, and reconnect logic. This cannot cleanly live inside a page component. `useChat` must be added to the monorepo layout.

---

### GAP-05: No `VITE_API_VERSION` or path prefix env var

My API contract specifies a `/api/v1` base path. The `VITE_API_BASE_URL` env var in `local-dev-stack.md` is defined as `http://localhost:8000` with no version suffix. The frontend API client (`lib/api.ts`) will need to know the version prefix. Either:
- The env var value should be `http://localhost:8000/api/v1`, or
- A separate `VITE_API_VERSION=v1` env var should be defined.

Currently, if a developer sets `VITE_API_BASE_URL=http://localhost:8000` and the client appends `/agents`, the request goes to `http://localhost:8000/agents` (404). The version segment must be baked in somewhere consistently.

---

### GAP-06: No `session_updated` WebSocket event for title auto-generation

My api-contract-feedback.md Open Question #5 asks how session titles are generated. The backend-spike.md and sqlite-schema.md suggest the backend auto-generates a title from the first user message (sqlite-schema.md mentions this in the session title description). However, there is no WebSocket event defined for notifying the frontend when a session's title has been updated asynchronously.

Without a `session_updated` event (or similar mechanism), the session sidebar will display "New Session" for all sessions until the user manually refreshes. This is a poor UX. The Backend Lead and Architect must define either:
- A `session_updated` WS event type (my recommendation), or
- A polling strategy (e.g., frontend re-fetches `GET /sessions/:id` after `stream_end`).

---

### GAP-07: UI screens with no backing API endpoint

The following UI surfaces in `ui-wireframe.md` have interactions that lack a defined backend endpoint:

| UI Surface | Action | Missing endpoint |
|---|---|---|
| Session sidebar `[Export]` footer button | Export session | `POST /sessions/:id/export` — I defined this in §4.1 of api-contract-feedback.md but it is absent from ARCHITECTURE.md |
| Session sidebar `[Prune]` footer button | Delete old sessions in bulk | No endpoint defined anywhere |
| Chat message `[↩]` regenerate button | Regenerate assistant response | `POST /sessions/:id/messages/:messageId/regenerate` — I defined this in §4.4 but absent from ARCHITECTURE.md |
| Chat message clear all | Clear all messages | `DELETE /sessions/:id/messages` — I defined this in §4.5 but absent from ARCHITECTURE.md |
| Model Config Panel `[Set as Default]` button | Set default model | `PUT /models/default` — I defined this in §2.3 but absent from ARCHITECTURE.md |
| Model Config Panel `[Details]` button | Get full model metadata | `GET /models/:modelId` — I defined this in §2.3, absent from ARCHITECTURE.md |
| Chat session token counter | Get token usage | `GET /sessions/:id/token-count` — I defined this in §4.6, absent from ARCHITECTURE.md |
| Session sidebar `[Rename]` dropdown item | Rename session | `PATCH /sessions/:id` — absent from ARCHITECTURE.md, present only in my contract |

---

### GAP-08: No `AppShell`, `SessionItem`, `AgentCard`, or `ModelCard` components in monorepo-layout.md

My `ui-wireframe.md §7` (Component Inventory) lists 25+ components. The `monorepo-layout.md` frontend component structure is very high-level:

```
components/
  ui/              (shadcn primitives)
  chat/            (ChatWindow, MessageBubble, StreamingIndicator)
  agents/          (AgentCard, PersonaForm, ModelPicker)
  layout/          (AppShell, Sidebar, Header)
```

Components from my wireframe that are missing from the layout:
- `SessionItem` (sidebar session card — listed in wireframe, not in `layout/`)
- `SessionSidebar` (the full sidebar — ARCHITECTURE.md lists it, monorepo-layout.md puts it under `layout/` as just "Sidebar")
- `ModelList` and `ModelCard` (the models panel — no `models/` subdirectory defined)
- `EmptyState` (generic empty state — no home for it)
- `StreamCursor` and `TypingIndicator` (listed under `chat/` as "StreamingIndicator" only, but these are two distinct components)
- `ChatHeader` (distinct from the app-level `Header`)

A `models/` subdirectory should be added to `frontend/src/components/` for `ModelList`, `ModelCard`, and the model details sheet.

---

### GAP-09: `frontend/src/api/` directory not in monorepo-layout.md

My api-contract-feedback.md §6 defines a specific file location for OpenAPI-generated types:
```
frontend/src/api/
  schema.d.ts    (generated from OpenAPI spec)
  client.ts      (thin wrapper around openapi-fetch)
```

The monorepo-layout.md places the generated client at `frontend/src/lib/api.ts`. These are different conventions. If `openapi-typescript` is used to generate `schema.d.ts`, it should live in a separate `api/` directory away from hand-authored `lib/` files — generated files should not be co-mingled with manually maintained utilities.

The monorepo-layout.md "Generated Files" table also lists `frontend/src/lib/api.ts` as generated (by openapi-generator), which confirms this needs clarification.

---

### GAP-10: No `useAutoResize` hook in monorepo-layout.md

My `ui-wireframe.md §7` references a `useAutoResize` hook for the chat input textarea. This is not in the hooks directory defined by monorepo-layout.md. It is a small but real piece of logic that needs a home.

---

### GAP-11: Testing-strategy.md references wrong component file paths

The QA Agent's test plan references component files using paths that do not match monorepo-layout.md:

| testing-strategy.md reference | Actual path per monorepo-layout.md |
|---|---|
| `components/Chat.tsx` | `components/chat/` (directory, not a single file) |
| `components/PersonaPanel.tsx` | `components/agents/PersonaForm` (approximately) |
| `components/ModelConfig.tsx` | No equivalent defined |
| `lib/apiClient.ts` | `lib/api.ts` |
| `hooks/useSession.ts` | `hooks/useSession.ts` (matches) |

The QA Agent needs to align test target file paths with the actual component structure before writing tests, or those tests will fail to resolve their imports.

---

### GAP-12: No `e2e/` directory in monorepo-layout.md

The QA Agent's testing-strategy.md defines a full E2E directory:
```
frontend/e2e/
  pages/
  fixtures/
  flows/
  global.setup.ts
  global.teardown.ts
```

The monorepo-layout.md does not include `frontend/e2e/` at all. The DevOps Agent must add this to the layout doc, and the `vite.config.ts` / `playwright.config.ts` files must be listed.

---

## Approvals

### APPROVAL-01: Vite dev proxy setup

`local-dev-stack.md` states: "The Vite dev server proxies `/api` and `/ws` to `http://backend:8000` so the frontend never makes cross-origin requests during development." This is exactly the right approach. The proxy means `VITE_API_BASE_URL` and `VITE_WS_BASE_URL` are used only in production builds; in dev, all calls go through the Vite proxy. I approve this and adopt it. The `vite.config.ts` proxy configuration should be the canonical reference for dev-mode routing.

### APPROVAL-02: VITE_ env var names

`local-dev-stack.md` defines `VITE_API_BASE_URL` and `VITE_WS_BASE_URL`. These are the exact two env vars I need in `lib/api.ts` and `lib/ws.ts`. The naming is clear and follows Vite's required `VITE_` prefix convention. Approved and adopted.

### APPROVAL-03: Alembic for migrations (with caveats from CONFLICT-07)

Even though this conflicts with ADR-002, the Backend Lead's decision to use Alembic from Phase 1 is the correct engineering call. Auto-creating tables at startup is fragile once the schema needs any evolution. I support adopting Alembic as the canonical migration tool, subject to the process note in CONFLICT-07 (new ADR required).

### APPROVAL-04: Shared httpx AsyncClient lifecycle in backend-spike.md

The lifespan-managed shared `httpx.AsyncClient` pattern in backend-spike.md is clean and correct. It means Ollama connection latency is not paid on every request. This is transparent to the frontend but good for overall app responsiveness — approved.

### APPROVAL-05: MSW `onUnhandledRequest: "error"` setting

The QA Agent's choice to set `onUnhandledRequest: "error"` in MSW setup is the right default. It will catch any frontend code that calls an endpoint not yet mocked, preventing silent test false-positives. I approve this and note that GAP-02 must be resolved to make this setting workable (all my endpoints need handlers).

### APPROVAL-06: OpenAPI-first workflow

I approve the DevOps monorepo-layout.md's placement of `docs/openapi.yaml` as the spec source of truth, and the generated `frontend/src/lib/api.ts` pattern. This is consistent with my api-contract-feedback.md §6 recommendation. The workflow (spec → generate → implement) is the right order.

### APPROVAL-07: React Query + optimistic updates pattern

The QA Agent's testing-strategy.md implicitly assumes React Query (the session hook tests reference `isLoading`, optimistic append). My api-contract-feedback.md §8.4 also assumes React Query for `onMutate`/`onError` optimistic rollback. Both documents align. React Query should be listed as a frontend dependency in `package.json`. Approved and adopted.

### APPROVAL-08: Soft delete in sqlite-schema.md

The Backend Lead's `is_deleted` / `deleted_at` pattern is better than the hard-delete model in ADR-002 for session history preservation. The UI `[Delete]` confirmation dialog in `ui-wireframe.md §5` notes "Sessions using this agent will be archived" — soft delete is the correct implementation of this. Approved.

### APPROVAL-09: `position` field on Message table

The Backend Lead added a `position: int` column to the Message table for explicit ordering. This is strictly better than relying on `created_at` or `rowid` ordering for context window assembly. The frontend does not care about this directly, but it makes the message history API more reliable (correct ordering even if two messages have the same millisecond timestamp). Approved.

### APPROVAL-10: Error code hierarchy (OllamaConnectionError, OllamaModelNotFoundError, etc.)

The Backend Lead's custom exception hierarchy in backend-spike.md maps cleanly to the `error_code` values I defined in api-contract-feedback.md §3.2:
- `OllamaConnectionError` → `"ollama_unavailable"`
- `OllamaModelNotFoundError` → `"model_not_found"`
- `OllamaStreamError` → `"generation_failed"`
- `OllamaTimeoutError` → `"generation_failed"` (or a new `"ollama_timeout"` code)

The mapping is clean once `error_code` naming is aligned (see CONFLICT-03). Approved pending that fix.

---

## Proposed Changes to ARCHITECTURE.md

### Change 1: Update WebSocket URL

Replace:
```
WS /ws/sessions/{session_id}/chat
```
With:
```
WS /ws/sessions/{session_id}
```

### Change 2: Update WebSocket event type names

Replace the current event type table under "WebSocket Endpoint":
```
{ "type": "token", "content": "..." }
{ "type": "done", "message_id": "..." }
{ "type": "error", "message": "..." }
```
With:
```
Server → Client:
  { "type": "stream_start", "session_id": "...", "message_id": "...", "agent_id": "...", "model_id": "...", "timestamp": "..." }
  { "type": "stream_token", "session_id": "...", "message_id": "...", "token": "...", "timestamp": "..." }
  { "type": "stream_end",   "session_id": "...", "message_id": "...", "content": "...", "tokens_used": N, "finish_reason": "stop|length|cancelled", "timestamp": "..." }
  { "type": "stream_error", "session_id": "...", "message_id": "...", "error_code": "...", "message": "...", "timestamp": "..." }
  { "type": "ping",         "timestamp": "..." }

Client → Server (Phase 2 only):
  { "type": "cancel_stream", "session_id": "...", "message_id": "..." }
```

### Change 3: Update HTTP method from PUT to PATCH for agents/sessions

Replace:
```
PUT /api/v1/agents/{id}   → update agent
```
With:
```
PATCH /api/v1/agents/{id}    → partial update agent
PATCH /api/v1/sessions/{id}  → update session (e.g., rename)
```

### Change 4: Add missing REST endpoints to the API Contract section

Add the following endpoints that are in my api-contract-feedback.md but absent from ARCHITECTURE.md:

```
GET    /api/v1/models/{id}                          → full model metadata (for Details sheet)
GET    /api/v1/models/default                        → get system default model
PUT    /api/v1/models/default                        → set system default model
DELETE /api/v1/models/default                        → clear system default model
POST   /api/v1/sessions/{id}/messages               → send user message (triggers WS stream)
DELETE /api/v1/sessions/{id}/messages               → clear all messages in session
POST   /api/v1/sessions/{id}/export                 → export session as JSON or Markdown
POST   /api/v1/sessions/{id}/messages/{msgId}/regenerate  → regenerate assistant response
GET    /api/v1/sessions/{id}/token-count            → total token usage for session
GET    /api/v1/health                               → health check with Ollama status
```

### Change 5: Update Data Model section to resolve CONFLICT-05 and CONFLICT-06

If Path A (flat Agent schema) is chosen: no change to the data model section needed beyond confirming it matches the Backend Lead's implementation.

If Path B (model_config table) is chosen: update the Data Model section to include:

```
ModelConfig
  id: UUID PK
  name: str (unique)
  model_name: str
  options: JSON  { temperature, num_ctx, top_p, top_k, repeat_penalty }
  description: str | null
  created_at: datetime
  updated_at: datetime

Agent
  ...
  model_config_id: UUID FK → ModelConfig  (replaces model, temperature, context_length)
  option_overrides: JSON   (agent-level overrides merged over model_config.options)
  ...
```

And either resolve the session → agent relationship to a direct FK (single-agent Phase 1) or document the `session_agent` join table and the multi-agent pipeline design as Phase 1 scope.

### Change 6: Update Response Shapes to match api-contract-feedback.md

Replace the current sparse response shapes with the full shapes from my contract:

```typescript
// Agent (current ARCHITECTURE.md shape is missing: description, top_p, top_k, repeat_penalty)
{ id, name, description, system_prompt, model_id, temperature, context_length,
  top_p, top_k, repeat_penalty, created_at, updated_at }

// Session (current shape is missing: agent_name, model_id — needed for sidebar without extra request)
{ id, agent_id, agent_name, model_id, title, message_count, created_at, updated_at }

// Message (current shape is missing: tokens_used, model_id for assistant messages)
{ id, session_id, role, content, created_at, tokens_used?, model_id? }

// Model (current shape is minimal — expand)
{ id, name, tag, size_bytes, quantization, family, parameter_count, context_length,
  modified_at, is_loaded }
```

### Change 7: Add api-contract-feedback.md and ui-wireframe.md references to ARCHITECTURE.md

Add a "Design Documents" section pointing to the Frontend Lead's documents so the API contract section is not the only reference:

```
## Design Documents

Full API contract details: docs/api-contract-feedback.md (Frontend Lead)
UI wireframes: docs/ui-wireframe.md (Frontend Lead)
Backend schema: docs/sqlite-schema.md (Backend Lead)
Ollama integration: docs/backend-spike.md (Backend Lead)
```

### Change 8: Add a note about WebSocket interaction model

The ARCHITECTURE.md Streaming Architecture section describes a model where the client sends a message over WebSocket. This should be updated to reflect the REST-first model (once Architect resolves CONFLICT-04):

```
Updated flow (REST-first):
Browser
  1. POST /api/v1/sessions/{id}/messages  → persist user message, receive 201
  2. Backend triggers agent engine (same request cycle or task queue)
  3. WS /ws/sessions/{id}  ← receives stream_start, stream_token*, stream_end
```

---

*End of Frontend Lead Cross-Review*
