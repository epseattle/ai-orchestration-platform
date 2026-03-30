# Backend Lead Cross-Review

**Author**: Backend Lead
**Phase**: 0 — Architecture
**Date**: 2026-03-30
**Status**: Final (Cross-agent review round)

---

## Conflicts Found

### Conflict 1: `model_config` Table — ARCHITECTURE.md vs. sqlite-schema.md

**ARCHITECTURE.md says** (Data Model summary, line ~68):

The Agent entity stores model configuration directly as inline columns:
```
Agent
  model: str          -- Ollama model name, e.g. "llama3"
  temperature: float  -- default 0.7
  context_length: int -- default 4096
```

No `model_config` table is mentioned anywhere in ARCHITECTURE.md. ADR-002 explicitly rejected a separate `AgentConfig` table with the note: "Rejected: over-normalization. Config (temperature, model, context_length) belongs on Agent directly for Phase 1 simplicity."

**sqlite-schema.md says**:

The schema introduces a separate `model_config` table with an FK from `agent.model_config_id`. Agents do not carry `model`, `temperature`, or `context_length` directly; instead they carry `option_overrides` (a JSON blob) that are merged on top of `model_config.options` at runtime.

The Agent SQLModel class has no `model`, `temperature`, or `context_length` columns — it has `model_config_id` (FK) and `option_overrides` (JSON).

**Why the conflict exists**: My sqlite-schema.md was designed after deeper analysis of the reuse problem (multiple agents sharing the same base model config). That design diverges from the ADR-002 decision to keep configuration on the Agent directly.

**Proposed resolution**: This is a genuine design disagreement with the ADR. Two options exist:

- **Option A (Adopt ADR-002 as-is)**: Collapse `model_config` back into `Agent` directly. Add `model: str`, `temperature: float`, `context_length: int`, `top_p: float` as direct Agent columns per ADR-002. Drop the `model_config` table. This is simpler, the ADR is correct that it avoids over-normalization for Phase 1.
- **Option B (Extend ADR with new decision)**: Write ADR-004 that supersedes the rejected `AgentConfig` decision, documenting why the `model_config` table is worth the complexity (preset sharing, UI management panel).

**My recommendation**: Adopt Option A for Phase 1. The ADR rationale is sound. The Frontend Lead's api-contract-feedback.md uses flat `temperature`, `context_length`, `top_p`, `top_k`, `repeat_penalty` fields directly on the Agent API response, which fits the flat-columns model cleanly. The `model_config` preset concept is better deferred to Phase 2 where multi-user and preset management are properly scoped. Update ARCHITECTURE.md to add `top_p` (already in ADR-002 Agent model but missing from ARCHITECTURE.md summary), and add `top_k` and `repeat_penalty` (requested by Frontend Lead in api-contract-feedback.md).

---

### Conflict 2: Session.agent_id Cardinality — ARCHITECTURE.md vs. sqlite-schema.md

**ARCHITECTURE.md says**:

```
Session
  agent_id: UUID FK → Agent
```

A Session has exactly one `agent_id` FK directly on the Session table (1:1 session-to-agent relationship).

**sqlite-schema.md says**:

Session has no `agent_id` column. Instead, the `session_agent` join table implements a many-to-many relationship between Session and Agent, with a `pipeline_order` integer for ordered multi-agent pipelines.

**Why the conflict exists**: My schema anticipated multi-agent pipeline support in Phase 1 (the schema document explicitly says "Phase 1 supports simple pipelines"). ADR-002 and ARCHITECTURE.md define a simpler 1:N (Agent → Sessions) model with no multi-agent concept.

**Proposed resolution**: The ARCHITECTURE.md / ADR-002 definition should be authoritative for Phase 1. The `session_agent` join table and multi-agent pipeline design go beyond what has been approved. The correct Phase 1 schema keeps `agent_id` as a direct FK on Session. The join table can be reserved for Phase 2 when agent orchestration/chaining is explicitly scoped (see ARCHITECTURE.md Open Question #1).

**Action required**: Revert the Session model in sqlite-schema.md to add `agent_id: UUID FK → Agent` directly, and remove the `session_agent` table entirely for Phase 1.

---

### Conflict 3: WebSocket URL Pattern — backend-spike.md vs. ADR-003 vs. api-contract-feedback.md

**ADR-003 says**:
```
WS /ws/sessions/{session_id}/chat
```

**ARCHITECTURE.md says**:
```
WS /ws/sessions/{session_id}/chat
```

**backend-spike.md says** (section 3.3, router decorator):
```python
@router.websocket("/ws/chat/{session_id}")
```
The path is `/ws/chat/{session_id}` — note `chat` precedes `session_id`, and there is no `/sessions/` segment.

**api-contract-feedback.md says**:
```
ws://localhost:8000/ws/sessions/:sessionId
```
No `/chat` suffix at all.

**Summary of the three-way disagreement**:
- ADR-003 + ARCHITECTURE.md: `/ws/sessions/{id}/chat`
- backend-spike.md code example: `/ws/chat/{id}`
- api-contract-feedback.md: `/ws/sessions/{id}` (no `/chat`)

**Proposed resolution**: The Frontend Lead's contract (`/ws/sessions/{id}`) is the cleanest and most RESTful. The `/chat` suffix is redundant — WebSocket on a session URL implies chat. The ADR should be updated to use `/ws/sessions/{id}` (drop `/chat`). The backend-spike.md code example had a typo/inconsistency and will be corrected in implementation. The proposed canonical URL is:
```
WS /ws/sessions/{session_id}
```

---

### Conflict 4: WebSocket Event Type Names — ADR-003 vs. backend-spike.md vs. api-contract-feedback.md

**ADR-003 Server → Client message types**:
- `token`, `done`, `error`, `pong`

**backend-spike.md code example** (section 3.3):
- `stream_start`, `token`, `stream_end`, `error`

**api-contract-feedback.md required event types**:
- `stream_start`, `stream_token`, `stream_end`, `stream_error`, `ping`

**Specific differences**:

| Aspect | ADR-003 | backend-spike.md | api-contract-feedback.md |
|---|---|---|---|
| Token event | `"type":"token"` | `"type":"token"` | `"type":"stream_token"` |
| Stream start | (not specified) | `"type":"stream_start"` | `"type":"stream_start"` |
| Stream end | `"type":"done"` | `"type":"stream_end"` | `"type":"stream_end"` |
| Error event | `"type":"error"` | `"type":"error"` | `"type":"stream_error"` |
| Keepalive | `"type":"pong"` | (not specified) | `"type":"ping"` (server sends) |
| `done` payload | `message_id`, `token_count` | (just `stream_end`) | `content`, `tokens_used`, `finish_reason`, `message_id`, `session_id` |

**Proposed resolution**: Adopt the api-contract-feedback.md event taxonomy. It is the most complete and was designed specifically for the frontend state machine. The ADR-003 event names (`done`, `error`) are too terse and conflict with JavaScript reserved words and common patterns. The canonical event types should be:

- Server → Client: `stream_start`, `stream_token`, `stream_end`, `stream_error`, `ping`
- Client → Server: `cancel_stream` (Phase 2 only, per api-contract-feedback.md §3.3; no client-originated messages needed in Phase 1 since REST handles message sending)

The ADR-003 client message types (`message`, `ping`, `cancel`) should also be revised: Phase 1 drops client-to-server WS messages entirely (REST handles sends), Phase 2 adds `cancel_stream`.

---

### Conflict 5: Migration Strategy — ADR-002 vs. sqlite-schema.md

**ADR-002 says**:

> Phase 1: `SQLModel.metadata.create_all(engine)` on startup (create-if-not-exists)
> Phase 2: Introduce Alembic when the schema needs evolution

**sqlite-schema.md says** (Section 4):

Phase 1 already uses Alembic, bootstrapped from SQLModel metadata. Includes `alembic revision --autogenerate` and `alembic upgrade head` as the standard workflow.

**Proposed resolution**: The ADR-002 decision is to defer Alembic to Phase 2. My sqlite-schema.md was ahead of the approved plan. For Phase 1, revert to `SQLModel.metadata.create_all(engine)` on startup. This is simpler, avoids the Alembic dependency and migration directory in Phase 1, and matches what the Architect approved. Alembic setup remains a Phase 2 action.

---

### Conflict 6: Soft Deletes — sqlite-schema.md vs. ARCHITECTURE.md and ADR-002

**ARCHITECTURE.md / ADR-002 say**:

> No soft delete in Phase 1 (hard delete only) — acceptable for local use

ADR-002 explicitly lists "No soft delete in Phase 1 (hard delete only)" under Consequences / Negative as a known and accepted trade-off.

**sqlite-schema.md says** (Design Principle #4):

All primary tables have `is_deleted: bool` and `deleted_at: str | null` soft-delete columns. This is presented as a design principle, not a Phase 2 feature.

**Proposed resolution**: Remove `is_deleted` and `deleted_at` from all tables in the Phase 1 schema. The ADR decision was explicit. Hard deletes are correct for Phase 1 local use. This also simplifies every query (no need to filter `WHERE is_deleted = false`) and keeps the ORM models leaner. If export/undo is needed, that is a Phase 2 feature with a proper design.

---

### Conflict 7: DB Path and Environment Variable Naming — backend-spike.md vs. local-dev-stack.md

**backend-spike.md** (Section 6) defines:

```python
class Settings(BaseSettings):
    class Config:
        env_prefix = "APP_"  # e.g. APP_OLLAMA_BASE_URL
```

The env var prefix is `APP_`, so the database URL variable would be `APP_DATABASE_URL`.

**local-dev-stack.md** defines these env vars (no `APP_` prefix):

```
DATABASE_URL      sqlite:////app/data/app.db
OLLAMA_BASE_URL   http://ollama:11434
```

**Additionally**, sqlite-schema.md (Section 5) says the env var is `APP_DATABASE_URL`, consistent with the `APP_` prefix from backend-spike.md.

**Proposed resolution**: The env var names must be agreed before implementation. The DevOps document (local-dev-stack.md) uses unprefixed names. My backend-spike.md uses `APP_` prefix. I will adopt the DevOps naming (no prefix) to keep `.env` files simple and consistent with Docker Compose convention. The pydantic-settings `env_prefix` will be removed or set to `""`. The canonical env vars are:
```
DATABASE_URL
OLLAMA_BASE_URL
OLLAMA_DEFAULT_MODEL
LOG_LEVEL
CORS_ORIGINS
```
Note: `local-dev-stack.md` is missing `OLLAMA_CONNECT_TIMEOUT` and `OLLAMA_READ_TIMEOUT` — those need to be added (see Gaps section below).

---

### Conflict 8: Adapter Module Location — backend-spike.md vs. monorepo-layout.md

**backend-spike.md** (section 3.1 file header):
```python
# backend/app/adapters/ollama_client.py
```
And the exception file:
```python
# backend/app/adapters/ollama_exceptions.py
```
The spike places Ollama integration in `app/adapters/`.

**monorepo-layout.md** defines this structure:
```
backend/app/
  services/
    ollama.py           # Ollama HTTP client + streaming adapter
    agent_engine.py
    export.py
```
No `adapters/` directory exists in the monorepo layout. The Ollama adapter is expected at `app/services/ollama.py`.

**ARCHITECTURE.md** confirms:
```
Services (app/services/): ollama.py (Ollama adapter), agent_engine.py
```

**Proposed resolution**: Use `app/services/ollama.py` and `app/services/ollama_exceptions.py` to match the agreed monorepo layout. The distinction between `adapters/` and `services/` is a naming choice that has already been decided by the Architect (ARCHITECTURE.md) and documented by DevOps (monorepo-layout.md). I will rename the module in implementation.

---

### Conflict 9: WebSocket Router File Location — backend-spike.md vs. monorepo-layout.md

**backend-spike.md** (section 3.3 file header):
```python
# backend/app/routers/chat.py
```

**monorepo-layout.md** defines:
```
backend/app/routers/
  ws.py               # WebSocket streaming endpoint
```

**ARCHITECTURE.md** lists routers as: `agents.py`, `sessions.py`, `messages.py`, `models.py` — with no explicit WS router file named, but the WS endpoint is described separately.

**Proposed resolution**: Use `app/routers/ws.py` per monorepo-layout.md. The `chat.py` name in my spike was a placeholder; `ws.py` is clearer and matches DevOps's layout.

---

### Conflict 10: UUID Type — ADR-002 vs. sqlite-schema.md

**ADR-002 says**:

```python
id: UUID = Field(default_factory=uuid4, primary_key=True)
```
Uses Python `UUID` objects as the SQLModel type.

**sqlite-schema.md says**:

```python
id: str = Field(
    default_factory=new_uuid,
    primary_key=True,
    sa_column=Column(Text, primary_key=True),
)
```
Uses `str` with a custom `new_uuid()` factory that returns `str(uuid4())`.

**Proposed resolution**: The `str`-based approach in sqlite-schema.md is the correct implementation for SQLite, which has no native UUID type. SQLite stores UUIDs as TEXT. Using Python's `UUID` type with SQLModel on SQLite requires extra coercion; using `str` from the start avoids that. However, the API response shape must still present UUIDs in standard format (`"01HXXXXX"` or `"550e8400-..."`). This implementation detail is sound and should be kept. ADR-002 should be noted as specifying the *logical* type; the implementation uses `str` as the storage type per SQLite constraints.

---

## Gaps Found

### Gap 1: PATCH vs. PUT on Agents — ARCHITECTURE.md specifies PUT, Frontend Lead requires PATCH

**ARCHITECTURE.md API contract**:
```
PUT /api/v1/agents/{id}       → update agent
```

**api-contract-feedback.md §2.1** explicitly requests `PATCH /agents/:agentId` (partial update, not PUT), and explains why: "The persona form saves individual field changes on blur in some UX patterns, and sending the full object on every keystroke is wasteful. PATCH also avoids overwriting concurrent edits in Phase 2."

**My backend-spike.md** does not define the agent router, so this gap is in my work.

**Required action**: Implement `PATCH /api/v1/agents/{id}` (partial update semantics) alongside or instead of `PUT`. FastAPI supports both; implementing PATCH with Pydantic's `model.model_copy(update=patch_data)` pattern is straightforward. I agree with the Frontend Lead's rationale and will implement PATCH. The ARCHITECTURE.md API contract table should be updated to reflect PATCH.

Similarly for sessions: `PATCH /api/v1/sessions/{id}` for title rename, not PUT.

---

### Gap 2: `POST /sessions/:sessionId/messages` Endpoint — Not in my backend-spike.md

**api-contract-feedback.md §2.2** defines a `POST /sessions/:sessionId/messages` endpoint that:
1. Persists the user message immediately (returns 201 with user message object).
2. Triggers the Ollama streaming response over the WebSocket.
3. Returns before the stream completes.

**My backend-spike.md** only describes the WebSocket endpoint for streaming. It doesn't define how the user message is submitted (the spike assumed the WS client sends the message).

**api-contract-feedback.md** explains the dual-path design: REST for reliable user message persistence (with HTTP 201 confirmation), WebSocket for streaming the assistant response only. This is a better pattern than sending user messages over WebSocket.

**Required action**: Implement `POST /api/v1/sessions/{session_id}/messages` in the messages router. On receipt: (1) validate session exists; (2) persist user Message to DB; (3) trigger async Ollama stream → forward tokens over WebSocket; (4) return 201 with persisted user message immediately. The WS must be treated as a push-only (server → client) channel in Phase 1.

---

### Gap 3: `POST /sessions/:sessionId/export` — Not defined in my documents

**api-contract-feedback.md §4.1** requires a session export endpoint returning JSON or Markdown with appropriate `Content-Disposition` headers for browser download.

**monorepo-layout.md** already anticipates this: `app/services/export.py` is listed in the services layer.

**My backend-spike.md and sqlite-schema.md** do not define this endpoint or its behavior.

**Required action**: Define `POST /api/v1/sessions/{session_id}/export` with `{"format": "json" | "markdown"}` body. Implement in `app/services/export.py` (already planned in monorepo layout). This is a Phase 1 requirement per the Frontend Lead.

---

### Gap 4: `GET /models/:modelId` and `/models/default` Endpoints — Not in ARCHITECTURE.md

**ARCHITECTURE.md** defines only:
```
GET /api/v1/models       → list available Ollama models
```

**api-contract-feedback.md §2.3** requires:
- `GET /models/:modelId` — full model metadata (from Ollama `/api/show`)
- `GET /models/default` — return system-wide default model
- `PUT /models/default` — set default model
- `DELETE /models/default` — clear default

**My documents** only address the list endpoint (via `check_model_available()` in backend-spike.md).

**Required action**: Implement `GET /api/v1/models/{model_id}` (proxies to Ollama `/api/show`), and the default model endpoints. The default model preference needs a storage mechanism — since it's a single scalar system preference, it can be stored in a simple `settings` key-value table or as an env var override. For Phase 1 simplicity, store it as a `OLLAMA_DEFAULT_MODEL` env var that can be overridden by a write to a `settings` SQLite table (single row, upsert pattern). This avoids introducing a full preferences system.

**Note on model ID encoding**: The Frontend Lead correctly flags that `mistral:latest` contains a colon which needs URL encoding. The route must accept `{model_id}` and the backend must handle `%3A` decoding. FastAPI's path parameter decodes this automatically with `path` type: `GET /models/{model_id:path}` is not needed since FastAPI URL-decodes path params; standard `{model_id}` works as long as the frontend encodes the colon.

---

### Gap 5: `GET /health` Endpoint — Not in my documents or ARCHITECTURE.md

**api-contract-feedback.md §2.4** requires a `GET /health` endpoint returning Ollama connectivity status, DB status, version, and Ollama URL. Critically, it must always return HTTP 200 (not 503 for degraded state), using the `status: "degraded"` field instead.

**ARCHITECTURE.md** does not define a health endpoint. My backend-spike.md does not define one either (though `check_model_available()` is the right building block).

**Required action**: Implement `GET /health` (not versioned — no `/api/v1` prefix, per convention) returning the shape from api-contract-feedback.md. The Ollama connectivity check reuses `check_model_available()` logic from backend-spike.md. DB connectivity can be checked with a simple `SELECT 1` via the async session.

---

### Gap 6: `DELETE /sessions/:sessionId/messages` (Clear History) — Not defined

**api-contract-feedback.md §4.5** requires `DELETE /sessions/{session_id}/messages` to clear all messages from a session without deleting the session itself. This supports the "Clear chat" action.

**My documents** do not define this endpoint.

**Required action**: Implement as a bulk-delete operation: `DELETE FROM message WHERE session_id = ?`. Return 204. This is distinct from `DELETE /sessions/{session_id}` which deletes the session and all its messages.

---

### Gap 7: `GET /sessions/:sessionId/token-count` — Not defined

**api-contract-feedback.md §4.6** requires an endpoint returning total tokens used in a session: `{"total_tokens": 3421, "context_limit": 32768, "pct_used": 10.4}`.

**My documents** do not define this endpoint.

**Required action**: Implement `GET /api/v1/sessions/{session_id}/token-count`. The `total_tokens` is `SUM(token_count) FROM message WHERE session_id = ?` (skipping nulls for in-progress messages). The `context_limit` is the agent's `context_length` (or the model config's `num_ctx`). This is a straightforward aggregation query.

---

### Gap 8: `POST /sessions/:sessionId/messages/:messageId/regenerate` — Not defined

**api-contract-feedback.md §4.4** requests a regenerate endpoint that replays the preceding user message without creating a duplicate user message in history.

**My documents** do not define this endpoint.

**Required action**: Define `POST /api/v1/sessions/{session_id}/messages/{message_id}/regenerate`. The implementation: (1) find the assistant message with `{message_id}`; (2) find the preceding user message in the session by `position`; (3) delete the existing assistant message; (4) trigger a new Ollama stream using the same user message content; (5) return 201 with placeholder assistant message object (stream arrives over WS). This is a Phase 1 requirement given the `[↩]` regenerate button in the Chat UI wireframe.

---

### Gap 9: `agent_name` and `model_id` Denormalized on Session Responses — Not in my documents

**api-contract-feedback.md §2.2** requires that Session list and detail responses include `agent_name` and `model_id` as denormalized fields:
```json
{
  "id": "...",
  "agent_id": "...",
  "agent_name": "Llama3-Researcher",
  "model_id": "mistral:latest",
  "message_count": 12,
  ...
}
```

The Frontend Lead explains: "The sidebar must render agent name and model without a second request per session item." Also: "If an agent is deleted, these fields remain as historical strings (do not null out)."

**My sqlite-schema.md** does not store denormalized agent name or model on Session. The Session table only has `agent_id`.

**Required action**: The session router must JOIN with the agent (and model config if applicable) to compute `agent_name` and `model_id` for list responses. If an agent is deleted (hard delete, post-resolution of Conflict 6), the join will return NULL — this means we need a soft-delete or a snapshot strategy for sessions. The Frontend Lead's requirement that "these fields remain as historical strings" implies we must snapshot `agent_name` and `model_id` onto the Session row at creation time (or at each message).

**Recommended approach**: Add `agent_name: str` and `model_id: str` snapshot columns to the Session table, populated at `POST /sessions` creation time. These are denormalized for read performance and historical fidelity. This is a required addition to the sqlite-schema.md.

---

### Gap 10: `model_id` on Message Responses — Not in sqlite-schema.md

**api-contract-feedback.md §2.2** requires that assistant Message responses include `model_id` (the model that produced the response) and `tokens_used` (renamed from `token_count`):
```json
{
  "role": "assistant",
  "tokens_used": 142,
  "model_id": "mistral:latest"
}
```

**My sqlite-schema.md** has `token_count` but not `model_id` on the Message table.

**Required action**: Add `model_id: str | None` to the Message table. Null for user/system messages; set to the agent's model name for assistant messages at the time of generation. Also note the API field rename: the DB column is `token_count` but the API serializes it as `tokens_used` (the Frontend Lead uses this name in all response shapes).

---

### Gap 11: `409 Conflict` on `DELETE /agents/:agentId` with Active Sessions — Not defined

**api-contract-feedback.md §2.1** requests: "backend should return `409 Conflict` with `error: 'agent_has_active_sessions'` if any open sessions use this agent, rather than cascade-deleting silently."

**My documents** do not define this behavior.

**Required action**: Before deleting an agent, check if any non-deleted sessions reference that `agent_id`. If sessions exist, return 409 with the specified error code. The frontend will display a warning dialog before the user can confirm deletion.

---

### Gap 12: Cursor-Based Pagination — Not in my documents

**api-contract-feedback.md §2.1/2.2** requires cursor-based pagination on all list endpoints (`GET /agents`, `GET /sessions`, `GET /sessions/{id}/messages`) with `cursor`, `limit`, and `next_cursor` response fields.

**ARCHITECTURE.md** mentions `GET /api/v1/sessions/{id}/messages → paginated message history` but does not specify the pagination style.

**My backend-spike.md** does not address pagination at all.

**Required action**: Implement cursor-based pagination. For SQLite, the simplest approach is an opaque cursor encoding the last-seen `created_at` + `id` pair (to handle ties), base64-encoded. This avoids the duplicate-item problem of offset pagination when new records are inserted. The `total` count field (for "3 agents" label) requires a separate `COUNT(*)` query.

---

### Gap 13: `stream_start` Event with `message_id` — Not in ADR-003 or backend-spike.md

**api-contract-feedback.md §3.2** requires that the `stream_start` event include the pre-allocated `message_id` for the in-progress assistant message:
```json
{
  "type": "stream_start",
  "session_id": "...",
  "message_id": "...",
  "agent_id": "...",
  "model_id": "...",
  "timestamp": "..."
}
```

The frontend uses this `message_id` to associate subsequent `stream_token` events with the correct message bubble.

**ADR-003** does not include `stream_start`. **My backend-spike.md** includes `stream_start` in the code example but does not define its payload.

**Required action**: Before streaming begins, the backend must pre-allocate the assistant Message row in SQLite (with empty content, `token_count = null`), then emit `stream_start` with the pre-allocated `message_id`. This message row is updated with the final content and token count when `stream_end` is emitted.

---

### Gap 14: `session_updated` WebSocket Event for Title Auto-Generation — Open Question in api-contract-feedback.md

**api-contract-feedback.md Open Question #5**: "Backend generates title from first user message asynchronously and updates the session record. Frontend should poll or receive a `session_updated` WS event."

**My documents** mention session title auto-generation in the Session schema (`description` of the `title` field: "Auto-populated from the first user message via a /api/generate summarization call if left blank"), but do not define the notification mechanism.

**Required action**: Define whether title auto-generation uses a `session_updated` WS push event or requires polling. My recommendation: after the first assistant response completes (i.e., after `stream_end` is sent), the backend fires a background task to generate the title via `stream_generate()` (the single-shot utility function), then updates the Session row and emits a `session_updated` event over the WebSocket:
```json
{
  "type": "session_updated",
  "session_id": "...",
  "title": "What is the capital of France?"
}
```
This avoids polling and keeps the client in sync. This event type needs to be added to the WS protocol definition.

---

### Gap 15: CORS Origin Configuration — local-dev-stack.md vs. api-contract-feedback.md

**api-contract-feedback.md §8.1** states: "Do not use `*` even in dev — it prevents credentials from working in Phase 2 without a config change." The frontend origin is `http://localhost:5173`.

**local-dev-stack.md** correctly defines `CORS_ORIGINS=http://localhost:5173`.

**My backend-spike.md** does not mention CORS configuration at all.

**Required action**: The FastAPI app must configure CORSMiddleware with `allow_origins=settings.cors_origins` (from env), `allow_credentials=True`, `allow_methods=["GET","POST","PATCH","DELETE","PUT","OPTIONS"]`, `allow_headers=["Content-Type","Authorization","X-Request-ID"]`. I need to include `X-Request-ID` in `allow_headers` (per api-contract-feedback.md §8.2 request ID propagation).

---

### Gap 16: Request ID Propagation — Not in my documents

**api-contract-feedback.md §8.2** requires: backend echoes `X-Request-ID` header back in responses and includes it in error envelope `request_id` field.

**My documents** do not address this.

**Required action**: Add middleware that reads `X-Request-ID` from the incoming request (or generates one if absent) and adds it to the response headers. Pass it into the error handler for inclusion in error response envelopes.

---

### Gap 17: OpenAPI Spec File — Not in my documents

**api-contract-feedback.md §6** requires `docs/openapi.yaml` to be owned and maintained by the Backend Lead. FastAPI auto-generates OpenAPI JSON at `/openapi.json`, but the Frontend Lead wants a committed YAML file in `docs/` for TypeScript client generation.

**My documents** do not address this deliverable.

**Required action**: Add `docs/openapi.yaml` as a Backend Lead deliverable. This can be generated from the running app (`GET /openapi.json` → convert to YAML) and committed to `docs/`. The TypeScript client generation workflow (`openapi-typescript docs/openapi.yaml --output frontend/src/lib/api/schema.d.ts`) depends on this file existing.

---

### Gap 18: `OLLAMA_CONNECT_TIMEOUT` and `OLLAMA_READ_TIMEOUT` Missing from local-dev-stack.md

**backend-spike.md** (Section 4.4 and 6) defines configurable timeout env vars with the `APP_` prefix. After adopting the no-prefix convention (Conflict 7 resolution), these should be:
```
OLLAMA_CONNECT_TIMEOUT=5.0
OLLAMA_READ_TIMEOUT=180.0
```

**local-dev-stack.md** does not list these variables.

**Required action**: Request DevOps to add `OLLAMA_CONNECT_TIMEOUT` and `OLLAMA_READ_TIMEOUT` to the backend env var table in local-dev-stack.md (and to `.env.example`).

---

### Gap 19: Testing Strategy — Ollama Mock Uses Wrong Endpoint and Wrong Event Names

**testing-strategy.md §2.3** mock Ollama fixture (respx strategy):
```python
respx_mock.post("http://localhost:11434/api/generate").mock(...)
```

**My backend-spike.md** (Section 2, Decision): "This project uses `/api/chat` as the primary endpoint. `/api/generate` is retained only for single-shot utility calls."

The QA mock targets `/api/generate`, but the primary endpoint used in the WebSocket streaming path is `/api/chat`. Any integration test of the WebSocket streaming path needs a mock for `/api/chat`, not `/api/generate`.

**testing-strategy.md §2.3** WebSocket streaming assertions:
```python
# Each token arrives as:
{"type": "token", "content": "..."}
# Final frame:
{"type": "done"}
```

These use the old ADR-003 event type names (`token`, `done`). After adopting the Frontend Lead's event taxonomy (Conflict 4 resolution), the correct event types are `stream_token` and `stream_end`.

**Required action**: Notify QA Agent to:
1. Add a `/api/chat` mock alongside the `/api/generate` mock (both are needed for different code paths).
2. Update WS streaming test assertions to use `stream_token` and `stream_end` event types.
3. Update the `stream_completion()` function name reference (testing-strategy.md §2.3 calls it `stream_completion()`; my backend-spike.md defines it as `stream_chat()` for `/api/chat` and `stream_generate()` for `/api/generate`).

---

### Gap 20: Testing Strategy — Sync vs. Async DB Fixture

**testing-strategy.md §2.3** conftest uses synchronous SQLModel/Session:
```python
from sqlmodel import SQLModel, create_engine, Session
engine = create_engine("sqlite://", ...)
```

**sqlite-schema.md** and **ADR-001** use the async driver (`aiosqlite`) with `create_async_engine` and `AsyncSession`.

The sync test engine will work for basic model tests, but integration tests that exercise the actual async FastAPI app via `AsyncClient` will need an async-compatible engine override.

**Required action**: The conftest needs both:
- A sync engine/session for simple model unit tests (fine as-is).
- An async engine override for integration tests that use `AsyncClient` + the real FastAPI dependency injection chain. The `app.dependency_overrides[get_session]` must provide an `AsyncSession`, not a sync `Session`.

Notify QA Agent of this distinction to avoid false-passing tests that accidentally bypass the async path.

---

### Gap 21: monorepo-layout.md Missing `adapters/` Directory Consideration and `alembic/` Directory

**monorepo-layout.md** does not include an `alembic/` directory (consistent with ADR-002's Phase 1 decision to use `create_all`). After Conflict 5 resolution (revert to `create_all` for Phase 1), this is correct and no action needed.

However, if ADR is updated to introduce a `config.py` at `backend/app/config.py` (per ARCHITECTURE.md and backend-spike.md), monorepo-layout.md should include it. Currently the layout does not list `config.py`.

**Required action**: Request DevOps to add `backend/app/config.py` to the monorepo layout tree.

---

### Gap 22: `make dev-db` Target — Referenced in sqlite-schema.md but Not in Makefile

**sqlite-schema.md §4** references `make dev-db` as a target to apply migrations:
> For local development, `make dev-db` applies all pending migrations against `local.db`.

**local-dev-stack.md** does not include a `make dev-db` target. The Makefile defined there has: `dev`, `build`, `test`, `lint`, `clean`, `backend-shell`, `frontend-shell`, `logs`, `help`.

After Conflict 5 resolution (no Alembic in Phase 1), this target is moot since schema creation happens automatically on startup via `create_all`. Remove the `make dev-db` reference from sqlite-schema.md.

---

## Approvals

### Approval 1: Two-Path Message Architecture (REST + WebSocket)

I fully agree with and adopt the Frontend Lead's design from api-contract-feedback.md §3.1: user messages are sent via REST (`POST /sessions/{id}/messages`), and the WebSocket is receive-only (server-to-client) for streaming tokens. This is architecturally cleaner than bidirectional WS message sending. The REST 201 response gives a reliable user message ID before any streaming begins.

### Approval 2: Cursor-Based Pagination

I agree with the Frontend Lead's recommendation (api-contract-feedback.md §9, item 2) for cursor-based pagination over offset-based. Cursor pagination avoids duplicates when new sessions are inserted mid-browse. I will implement opaque cursors encoding `(created_at, id)` pairs.

### Approval 3: `httpx.AsyncBaseTransport` Mock Pattern for Ollama Tests

The testing strategy's use of `httpx.AsyncBaseTransport` transport mocking (from my backend-spike.md §5) is correct and superior to patching at higher levels. The QA Agent's `respx` approach is also acceptable as an alternative. Both are approved.

### Approval 4: OpenAPI-First Workflow

I agree with the Frontend Lead's OpenAPI-first approach (api-contract-feedback.md §6). FastAPI auto-generates OpenAPI 3.1 JSON; committing this as `docs/openapi.yaml` for TypeScript client generation is a sound workflow. I will own this file as a Backend Lead deliverable.

### Approval 5: Auth Middleware Stub

The auth middleware stub pattern from api-contract-feedback.md §5 is correct and I will implement it:
```python
async def get_current_user(authorization: Optional[str] = Header(None)) -> Optional[str]:
    return None  # Phase 1: anonymous
```
All endpoints that require auth in Phase 2 will accept this dependency from day one.

### Approval 6: WS Close Codes 4xxx for Domain Errors

I agree with api-contract-feedback.md §3.4 that domain errors should use 4000–4999 WS close codes (e.g., 4001 for session not found, 4003 for unauthorized). This is the correct use of the application close code range.

### Approval 7: `GET /health` Always Returns 200

I agree with the Frontend Lead's requirement that `GET /health` always returns HTTP 200, using the `status: "degraded"` field for Ollama connectivity issues rather than a 503. A 503 would complicate the frontend error handling path unnecessarily.

### Approval 8: `finish_reason` Field in `stream_end`

I agree with including `finish_reason` in the `stream_end` event (`"stop"`, `"length"`, `"cancelled"`). The backend can derive this: `"length"` when context limit is hit, `"stop"` for natural end (Ollama `done=true` without context truncation), `"cancelled"` for Phase 2 cancel support.

### Approval 9: monorepo-layout.md Directory Structure (with noted corrections)

The overall directory structure in monorepo-layout.md is correct and I adopt it. The backend will live under `backend/app/` with `models/`, `routers/`, `services/`, `db/` sub-packages as defined. The only correction needed is renaming `app/adapters/` (from my spike) to `app/services/` to match the approved layout.

### Approval 10: Pre-commit Hooks and CI Tooling

The pre-commit hook configuration and CI workflow from local-dev-stack.md are correct and match the tooling selected in ADR-001. Black + ruff + mypy for Python, eslint + prettier for TypeScript — all appropriate. The `make test` and `make lint` targets are correct.

### Approval 11: `X-Request-ID` Header Propagation

I agree with api-contract-feedback.md §8.2. Adding request ID propagation via middleware is a low-cost, high-value debugging aid. The backend will echo the frontend-provided `X-Request-ID` (or generate one if absent) in both the response header and error envelope `request_id` field.

### Approval 12: `DELETE /agents/:agentId` with 409 Guard

I agree with the Frontend Lead's request for a 409 Conflict response when deleting an agent that has active sessions, rather than cascade-deleting silently. This protects user data and provides a better UX (warning dialog before forced deletion).

---

## Proposed Changes to ARCHITECTURE.md

The following are specific changes to ARCHITECTURE.md that should be made to reflect the agreed design after this review round. All changes require Architect sign-off before Phase 1 implementation begins.

### Change 1: Data Model — Add `top_p`, remove `model` + LLM params, correct Agent shape

**Current text** (Data Model section, Agent):
```
Agent
  id: UUID PK
  name: str (unique)
  system_prompt: text
  model: str          -- Ollama model name, e.g. "llama3"
  temperature: float  -- default 0.7
  context_length: int -- default 4096
  created_at: datetime
  updated_at: datetime
```

**Proposed replacement** (adopts ADR-002 Agent model which already has `top_p`, plus adds fields from Frontend Lead's API contract):
```
Agent
  id: UUID PK
  name: str (unique, max 100)
  description: str | null
  system_prompt: text
  model: str              -- Ollama model name, e.g. "llama3:latest"
  temperature: float      -- default 0.7 (0.0–2.0)
  context_length: int     -- default 4096
  top_p: float            -- default 0.95 (0.0–1.0)
  top_k: int | null       -- default null (Ollama uses its own default)
  repeat_penalty: float | null  -- default null
  avatar_url: str | null  -- optional agent avatar
  created_at: datetime
  updated_at: datetime
  # Phase 2 slot:
  user_id: UUID | null FK → User
```

**Rationale**: `top_p` already exists in ADR-002 but was omitted from ARCHITECTURE.md. `top_k`, `repeat_penalty`, and `description` are required by the Frontend Lead's Create/Edit Agent form and API contract. `avatar_url` supports the agent avatar shown in chat UI.

---

### Change 2: Data Model — Add denormalized snapshot columns to Session

**Current text** (Session):
```
Session
  id: UUID PK
  agent_id: UUID FK → Agent
  title: str | null
  created_at: datetime
  updated_at: datetime
```

**Proposed replacement**:
```
Session
  id: UUID PK
  agent_id: UUID FK → Agent
  agent_name: str           -- snapshot at session creation; preserved if agent is deleted
  model_id: str             -- snapshot of model name at session creation
  title: str | null
  created_at: datetime
  updated_at: datetime
  # Phase 2 slots:
  user_id: UUID | null FK → User
  synced_at: datetime | null
```

**Rationale**: The Frontend Lead requires `agent_name` and `model_id` on session list items without requiring a join per item, and requires these to persist as historical strings even after the agent is deleted.

---

### Change 3: Data Model — Add `model_id` to Message

**Current text** (Message):
```
Message
  id: UUID PK
  session_id: UUID FK → Session
  role: enum(user, assistant, system)
  content: text
  token_count: int | null
  created_at: datetime
```

**Proposed replacement**:
```
Message
  id: UUID PK
  session_id: UUID FK → Session
  agent_id: UUID | null FK → Agent   -- null for user/system; set for assistant messages
  role: enum(user, assistant, system)
  content: text
  position: int                       -- zero-based ordinal within session; ordering key
  token_count: int | null             -- backfilled from Ollama eval_count on stream_end
  model_id: str | null                -- model used for assistant messages; null otherwise
  created_at: datetime
```

**Rationale**: `agent_id` on messages enables per-agent message attribution in multi-agent future. `position` is needed for reliable ordered retrieval independent of insertion timing. `model_id` records which model produced each assistant message (the agent's model may change over time, as noted by Frontend Lead).

---

### Change 4: API Contract — Update REST Endpoints Table

**Current text**:
```
GET    /api/v1/models                    → list available Ollama models
GET    /api/v1/agents                    → list agents
POST   /api/v1/agents                    → create agent
GET    /api/v1/agents/{id}               → get agent
PUT    /api/v1/agents/{id}               → update agent
DELETE /api/v1/agents/{id}               → delete agent
GET    /api/v1/sessions                  → list sessions (with agent info)
POST   /api/v1/sessions                  → create session
GET    /api/v1/sessions/{id}             → get session with messages
DELETE /api/v1/sessions/{id}             → delete session
GET    /api/v1/sessions/{id}/messages    → paginated message history
```

**Proposed replacement**:
```
GET    /health                                           → health check (Ollama status, DB status)
GET    /api/v1/models                                   → list Ollama models (with is_loaded status)
GET    /api/v1/models/{model_id}                        → single model detail (from Ollama /api/show)
GET    /api/v1/models/default                           → get system-wide default model
PUT    /api/v1/models/default                           → set system-wide default model
DELETE /api/v1/models/default                           → clear default model
GET    /api/v1/agents                                   → list agents (cursor paginated, search)
POST   /api/v1/agents                                   → create agent
GET    /api/v1/agents/{id}                              → get agent
PATCH  /api/v1/agents/{id}                              → partial update agent
DELETE /api/v1/agents/{id}                              → delete agent (409 if active sessions)
GET    /api/v1/sessions                                 → list sessions (cursor paginated)
POST   /api/v1/sessions                                 → create session
GET    /api/v1/sessions/{id}                            → get session metadata
PATCH  /api/v1/sessions/{id}                            → update session title
DELETE /api/v1/sessions/{id}                            → delete session + cascade messages
GET    /api/v1/sessions/{id}/messages                   → paginated message history
POST   /api/v1/sessions/{id}/messages                   → send user message + trigger WS stream
DELETE /api/v1/sessions/{id}/messages                   → clear all messages in session
GET    /api/v1/sessions/{id}/token-count                → token usage for context management
POST   /api/v1/sessions/{id}/export                     → export session as JSON or Markdown
POST   /api/v1/sessions/{id}/messages/{mid}/regenerate  → regenerate an assistant response
```

---

### Change 5: WebSocket Endpoint — Update URL and Protocol

**Current text**:
```
WS /ws/sessions/{session_id}/chat

Client → Server:
  { "type": "message", "content": "user text" }

Server → Client (streamed):
  { "type": "token", "content": "..." }      -- streamed tokens
  { "type": "done", "message_id": "..." }    -- stream complete
  { "type": "error", "message": "..." }      -- error event
```

**Proposed replacement**:
```
WS /ws/sessions/{session_id}

Client → Server: (Phase 1 — no client messages; WS is receive-only)
  { "type": "cancel_stream", "session_id": "...", "message_id": "..." }  -- Phase 2 only

Server → Client:
  { "type": "stream_start", "session_id": "...", "message_id": "...",
    "agent_id": "...", "model_id": "...", "timestamp": "..." }
  { "type": "stream_token", "session_id": "...", "message_id": "...",
    "token": "...", "timestamp": "..." }
  { "type": "stream_end", "session_id": "...", "message_id": "...",
    "content": "...", "tokens_used": 142, "finish_reason": "stop",
    "timestamp": "..." }
  { "type": "stream_error", "session_id": "...", "message_id": "...",
    "error_code": "ollama_unavailable", "message": "...", "timestamp": "..." }
  { "type": "session_updated", "session_id": "...", "title": "..." }
  { "type": "ping", "timestamp": "..." }
```

---

### Change 6: Backend Component Breakdown — Correct Services Path and Add config.py

**Current text** (Backend section):
```
Services (app/services/): ollama.py (Ollama adapter), agent_engine.py (session + context management)
```

**Proposed replacement**:
```
Services (app/services/): ollama.py (Ollama adapter + exception hierarchy),
  agent_engine.py (session + context management), export.py (JSON/Markdown export)
Config (app/config.py): pydantic-settings for env vars
  (DATABASE_URL, OLLAMA_BASE_URL, OLLAMA_DEFAULT_MODEL, OLLAMA_CONNECT_TIMEOUT,
   OLLAMA_READ_TIMEOUT, CORS_ORIGINS, LOG_LEVEL)
```

---

### Change 7: Key Constraints — Clarify Streaming Model

**Current text** (Key Constraints, item 4):
```
Streaming via WebSocket: Not SSE, not polling. One persistent WS connection per chat session.
```

**Proposed addition** (append to item 4):
```
The WebSocket is server-to-client only in Phase 1. User messages are submitted via
REST (POST /api/v1/sessions/{id}/messages), which triggers the streaming response
over the active WebSocket connection. This gives reliable HTTP-level confirmation
of user message persistence before streaming begins.
```

---

### Change 8: Phase 2 Extension Points Table — Update for Agreed Phase 1 Design

**Current text** (Phase 2 Extension Points):
```
| Auth | Authorization header slot on all requests; user_id column on Agent + Session (nullable in P1) |
| Cloud sync | Session + Message tables have synced_at column (nullable in P1) |
```

These columns are defined in ADR-002. Confirm they remain in scope for Phase 1 schema (as nullable placeholders). Also add:

```
| Agent orchestration | session_agent join table; pipeline_order on sessions (Phase 2 only — not in P1 schema) |
| Model presets | model_config table for shared parameter presets (Phase 2 — config stays on Agent in P1) |
| Stream cancellation | cancel_stream WS message type; cooperative cancellation of Ollama stream |
| Session title | Auto-generated from first user message via background /api/generate call; session_updated WS event |
```

---

*End of Backend Lead Cross-Review*
