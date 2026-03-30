# ARCHITECTURE.md — System Design Source of Truth

**Version**: 1.0 (Post cross-review — all agents agreed)
**Owner**: Architect
**Last updated**: Phase 0, cross-review round complete

---

## Overview

The AI Orchestration Platform is a local-first system for running, configuring, and coordinating AI agents backed by Ollama (local LLMs). The architecture is a monorepo with a Python/FastAPI backend and a React frontend, designed so that `make dev` starts everything in Docker Compose.

```
┌─────────────────────────────────────────────┐
│                   Browser                    │
│  ┌─────────────────────────────────────────┐ │
│  │         React Frontend (Vite)           │ │
│  │  Chat UI │ Persona Panel │ Session List │ │
│  └──────┬──────────────────────────┬───────┘ │
└─────────┼──────────────────────────┼─────────┘
          │ HTTP REST                │ WebSocket (receive-only)
          │ POST /sessions/{id}/messages     │ ws://.../ws/sessions/{id}
┌─────────▼──────────────────────────▼────────┐
│            FastAPI Backend                   │
│  ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
│  │  REST    │ │    WS    │ │  Agent      │  │
│  │  Routers │ │ Router   │ │  Engine     │  │
│  └──────────┘ └──────────┘ └──────┬──────┘  │
│  ┌──────────────────────────────┐  │         │
│  │      SQLite (SQLModel)       │  │         │
│  └──────────────────────────────┘  │         │
└───────────────────────────────────┼─────────┘
                                    │ HTTP
┌───────────────────────────────────▼─────────┐
│              Ollama (local)                  │
│   /api/chat (primary, streaming)             │
│   /api/generate (utility: title gen)         │
│   /api/tags (model list)                     │
└─────────────────────────────────────────────┘
```

---

## Streaming Interaction Model

**Agreed by all agents (cross-review resolution)**:

- User sends a message via **REST**: `POST /api/v1/sessions/{id}/messages`
- Response includes the pre-allocated `assistant_message_id` for correlation
- Streaming tokens arrive via **WebSocket**: `ws://host/ws/sessions/{session_id}`
- Frontend opens the WS on session start and keeps it open; WS is receive-only from the frontend's perspective (no messages sent over it)
- This separates commands (REST, reliable, has HTTP status codes) from streaming (WS, low-latency)

---

## Component Breakdown

### Backend (`backend/`)
- **`app/main.py`**: FastAPI app factory, lifespan (httpx client + DB), CORS, router registration
- **`app/routers/`**: `agents.py`, `sessions.py`, `messages.py`, `models.py`, `ws.py`, `health.py`
- **`app/services/`**: `ollama.py` (Ollama adapter + streaming), `agent_engine.py` (context building, session management)
- **`app/models/`**: SQLModel table definitions (`Agent`, `Session`, `Message`)
- **`app/db/`**: `engine.py` (async engine, `create_all()`), `session.py` (`get_db` dependency)
- **`app/config.py`**: `pydantic-settings` env vars (no prefix)

### Frontend (`frontend/`)
- **`src/pages/`**: `index.tsx`, `chat.tsx`, `agents.tsx`, `settings.tsx`
- **`src/components/`**: `ui/` (shadcn primitives), `chat/` (ChatWindow, MessageBubble, StreamingIndicator), `agents/` (AgentCard, PersonaForm, ModelPicker), `layout/` (AppShell, Sidebar, Header)
- **`src/hooks/`**: `useWebSocket.ts`, `useAgent.ts`, `useSession.ts`, `useChat.ts`
- **`src/lib/`**: `api.ts` (generated OpenAPI client), `ws.ts` (WebSocket client), `types.ts`, `utils.ts`

### Infrastructure
- **Docker Compose**: 3 services — `backend` (8000), `frontend` (5173), `ollama` (11434)
- **Makefile**: `dev`, `build`, `test`, `lint`, `e2e`, `clean`, `db-migrate`, `db-downgrade`
- **GitHub Actions**: 4 parallel jobs on every push; E2E + coverage gate on PR-to-main only

---

## Data Model

**Final schema — agreed after cross-review. 3 tables. No `model_config`. No `session_agent`. No soft deletes.**

```
Agent
  id: str (UUID4, PK)
  name: str (unique, indexed)
  description: str | null
  system_prompt: text
  model: str              -- Ollama model name, e.g. "llama3"
  temperature: float      -- default 0.7 (0.0–2.0)
  top_p: float            -- default 0.95
  top_k: int              -- default 40
  repeat_penalty: float   -- default 1.1
  context_length: int     -- default 4096
  avatar_url: str | null
  created_at: str (ISO-8601 UTC)
  updated_at: str (ISO-8601 UTC)

Session
  id: str (UUID4, PK)
  agent_id: str (FK → Agent, indexed)
  agent_name: str         -- snapshot: agent name at session creation (survives agent rename)
  agent_model: str        -- snapshot: model at session creation
  title: str | null       -- auto-generated from first message
  created_at: str (ISO-8601 UTC)
  updated_at: str (ISO-8601 UTC, indexed)

Message
  id: str (UUID4, PK)
  session_id: str (FK → Session, indexed)
  agent_id: str | null    -- null for user/system messages
  role: "user" | "assistant" | "system"
  content: text
  position: int           -- zero-based ordinal within session (composite index with session_id)
  model_id: str | null    -- Ollama model used for this response (null for user messages)
  token_count: int | null -- backfilled from Ollama done chunk
  created_at: str (ISO-8601 UTC)
```

**Indexes**: `Agent.name` (unique), `Session.agent_id`, `Session.updated_at`, `Message.session_id`, `Message.(session_id, position)` composite

**Notes**:
- PKs are `str` storing UUID4 values (correct for SQLite TEXT column)
- Hard deletes only in Phase 1
- `create_all()` on startup in Phase 1 (no Alembic until Phase 2)
- Phase 2 extension slots: nullable `user_id` on Agent + Session, nullable `synced_at` on Session

---

## REST API Contract

**Base path**: `/api/v1`
**Content-Type**: `application/json`
**Error envelope**:
```json
{ "error": "AGENT_NOT_FOUND", "message": "human-readable", "request_id": "uuid" }
```

### Agents
```
GET    /api/v1/agents                     → list agents (cursor pagination)
POST   /api/v1/agents                     → create agent
GET    /api/v1/agents/{id}                → get agent
PATCH  /api/v1/agents/{id}                → partial update agent
DELETE /api/v1/agents/{id}                → delete agent (409 if active sessions exist)
GET    /api/v1/agents/{id}/sessions       → list sessions for agent
```

### Sessions
```
GET    /api/v1/sessions                   → list sessions (cursor pagination, sorted by updated_at desc)
POST   /api/v1/sessions                   → create session {agent_id}
GET    /api/v1/sessions/{id}              → get session + messages
PATCH  /api/v1/sessions/{id}              → update title
DELETE /api/v1/sessions/{id}              → delete session + messages
POST   /api/v1/sessions/{id}/export       → export {format: "json"|"markdown"} → file
```

### Messages
```
GET    /api/v1/sessions/{id}/messages     → paginated message history
POST   /api/v1/sessions/{id}/messages     → send user message → {user_message_id, assistant_message_id}
DELETE /api/v1/sessions/{id}/messages     → clear all messages in session
POST   /api/v1/sessions/{id}/messages/{msg_id}/regenerate → regenerate last assistant response
GET    /api/v1/sessions/{id}/token-count  → total tokens used in session
```

### Models
```
GET    /api/v1/models                     → list available Ollama models
GET    /api/v1/models/{model_id}          → get model details (from Ollama /api/show)
GET    /api/v1/models/default             → get default model
PUT    /api/v1/models/default             → set default model {model_id}
```

### Health
```
GET    /api/v1/health                     → always HTTP 200, body: {status, ollama_connected, version}
```

### Headers (all requests)
```
X-Request-ID: <uuid>   (set by client; echoed in error responses; generated by server if absent)
Authorization: Bearer <token>   (no-op in Phase 1; validated in Phase 2)
```

---

## WebSocket Protocol

**Endpoint**: `ws://host/ws/sessions/{session_id}`

### Connection Lifecycle
1. Client opens WS when entering a chat session
2. Server validates session exists → keeps connection open
3. When `POST /api/v1/sessions/{id}/messages` returns, server begins streaming to WS
4. Client receives token events and assembles the message
5. Connection stays open (reusable for follow-up messages in the same session)
6. Client closes WS when navigating away

### Server → Client Event Types (discriminated union on `type`)

```json
{ "type": "stream_start",  "message_id": "uuid", "session_id": "uuid" }
{ "type": "stream_token",  "message_id": "uuid", "content": "..." }
{ "type": "stream_end",    "message_id": "uuid", "token_count": 42, "finish_reason": "stop" }
{ "type": "stream_error",  "message_id": "uuid", "error": "OLLAMA_UNAVAILABLE", "message": "..." }
{ "type": "session_updated", "session_id": "uuid", "title": "auto-generated title" }
{ "type": "ping" }
```

**No client → server messages** (WS is receive-only; all commands go via REST)

### WebSocket Close Codes
```
4000  internal server error
4004  session not found
4429  rate limited (Phase 2)
```

---

## Environment Variables

**No prefix convention** (agreed: DevOps + Backend Lead)

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `sqlite+aiosqlite:///./app.db` | SQLite connection string |
| `OLLAMA_BASE_URL` | `http://ollama:11434` | Ollama service URL |
| `OLLAMA_DEFAULT_MODEL` | `llama3` | Default model for new agents |
| `OLLAMA_READ_TIMEOUT` | `180.0` | Generous timeout for cold model loads |
| `LOG_LEVEL` | `info` | uvicorn log level |
| `CORS_ORIGINS` | `http://localhost:5173` | Allowed CORS origins |
| `TESTING` | (unset) | If set, use in-memory SQLite |

Frontend (Vite):
| Variable | Default |
|---|---|
| `VITE_API_BASE_URL` | `http://localhost:8000` |
| `VITE_WS_BASE_URL` | `ws://localhost:8000` |

---

## Test Directory Structure

**Agreed by QA + DevOps after cross-review**:
```
backend/
  tests/
    unit/           # Pure unit tests, no I/O (Ollama mocked via httpx transport)
    integration/    # API tests via httpx AsyncClient + in-memory SQLite

frontend/
  src/
    tests/          # Vitest component + hook tests (MSW for API mocking)
  e2e/              # Playwright E2E (Page Objects in e2e/pages/, fixtures in e2e/fixtures/)
```

---

## CI Pipeline Structure

**Agreed by QA + DevOps after cross-review**:

```
On every push:
  backend-lint     ─┐
  backend-unit     ─┤ parallel
  frontend-lint    ─┤
  frontend-unit    ─┘

On PR to main (additionally):
  backend-integration  (after backend-unit passes)
  frontend-e2e         (Playwright, Chromium only)
  coverage-upload      (after all tests pass)
```

---

## Key Constraints

1. **Local-first**: All Phase 1 functionality works with zero network connectivity (except localhost Ollama)
2. **No auth in Phase 1**: `Authorization` header is present but not enforced
3. **SQLite only**: `create_all()` on startup. No Alembic until Phase 2.
4. **REST-send / WS-receive**: User messages are POSTed via REST; streaming tokens arrive via WS
5. **Stateless backend**: No in-process session state. All state in SQLite.
6. **Hard deletes**: No soft-delete in Phase 1

---

## Phase 2 Extension Points

| Feature | Extension point |
|---|---|
| Auth | `Authorization` header slot; `user_id` nullable on Agent + Session |
| Cloud sync | `synced_at` nullable on Session |
| Alembic migrations | Add when schema needs evolution |
| Soft deletes | Add `is_deleted`/`deleted_at` when sync requires them |
| Model config presets | Add `model_config` table (as Backend Lead proposed) |
| Multi-agent sessions | Add `session_agent` join table (as Backend Lead proposed) |
| Agent pipeline/DAG | Phase 2 — not in Phase 1 scope |

---

## Open Questions (for human approval before Phase 1)

1. **Agent chaining in Phase 1?** PROJECT.md says "simple pipeline graphs in Phase 1". The data model above defers chaining to Phase 2 (`session_agent` table). Confirm: is single-agent-per-session the correct Phase 1 scope?
2. **Default model**: `llama3` — confirm or specify alternate.
3. **shadcn/ui design**: Default gray scheme or specific palette?
