# API Contract Feedback — AI Orchestration Platform
**Document**: Phase 0 / Frontend Lead / D2 (revised — aligned to ARCHITECTURE.md v1.0)
**Date**: 2026-03-30
**Author**: Frontend Lead
**Audience**: Architect, Backend Lead

---

## Table of Contents

1. [Summary](#1-summary)
2. [REST Endpoints Required](#2-rest-endpoints-required)
3. [WebSocket Protocol](#3-websocket-protocol)
4. [Authentication Header Design](#4-authentication-header-design)
5. [OpenAPI-First Approach](#5-openapi-first-approach)
6. [Error Response Conventions](#6-error-response-conventions)
7. [Frontend-Specific Concerns](#7-frontend-specific-concerns)
8. [MSW Handler Coverage](#8-msw-handler-coverage)
9. [Frontend File Inventory](#9-frontend-file-inventory)
10. [Open Questions for Architect](#10-open-questions-for-architect)

---

## 1. Summary

This document defines the API shape the frontend will consume, specifies concrete endpoint signatures, and establishes conventions the Backend Lead must follow so the generated TypeScript client is ergonomic. It is fully aligned with ARCHITECTURE.md v1.0 (post cross-review source of truth).

Key agreements (resolved in cross-review):
- **REST-send / WS-receive**: User messages are sent via `POST /api/v1/sessions/{id}/messages`. The WebSocket is receive-only from the frontend's perspective — no messages are sent over it.
- **WS endpoint**: `ws://host/ws/sessions/{session_id}` (no `/chat` suffix; `session_id` naming aligns with REST).
- **WS event types**: `stream_start`, `stream_token`, `stream_end`, `stream_error`, `session_updated`, `ping` (discriminated union; all snake_case).
- **Error envelope**: `error` (machine code), `message` (human text), `request_id`.
- **Agent update method**: `PATCH /agents/{id}` (not PUT).
- **Data model**: 3 tables only — `Agent`, `Session`, `Message`. No `model_config` table. No `session_agent` table. All model config fields are direct columns on `Agent`.

Backend Lead asks:
- Serve an OpenAPI 3.1 schema at `GET /openapi.json` from day one.
- Follow the envelope and error format in §6 consistently.
- WebSocket must emit distinct JSON event types to keep the frontend state machine simple.
- All list endpoints must support cursor-based pagination from Phase 1.

---

## 2. REST Endpoints Required

### Base URL

```
Development:  http://localhost:8000/api/v1
Production:   https://<host>/api/v1
```

The `/api/v1` prefix is present from the start. The Vite dev proxy forwards `/api` and `/ws` to the backend so the frontend never makes cross-origin requests during development. `VITE_API_BASE_URL` and `VITE_WS_BASE_URL` are used only in production builds.

---

### 2.1 Agents CRUD

#### `GET /agents`

List all agent personas.

**Query params**:

| Param | Type | Default | Description |
|---|---|---|---|
| `limit` | int | 50 | Max items to return (1–200) |
| `cursor` | string | — | Opaque pagination cursor |
| `q` | string | — | Search by name (substring, case-insensitive) |

**Response 200**:
```json
{
  "items": [
    {
      "id": "uuid",
      "name": "Llama3-Researcher",
      "description": "A thorough research assistant",
      "system_prompt": "You are a research assistant...",
      "model": "mistral:latest",
      "temperature": 0.7,
      "top_p": 0.95,
      "top_k": 40,
      "repeat_penalty": 1.1,
      "context_length": 4096,
      "avatar_url": null,
      "created_at": "2026-03-30T10:00:00Z",
      "updated_at": "2026-03-30T10:00:00Z"
    }
  ],
  "next_cursor": "eyJpZCI6...",
  "total": 3
}
```

Agent response shape fields (all direct columns on the `Agent` table — no `model_config` join):
- `model`: Ollama model name (e.g. `"llama3"`)
- `temperature`: float, default 0.7, range 0.0–2.0
- `top_p`: float, default 0.95
- `top_k`: int, default 40
- `repeat_penalty`: float, default 1.1
- `context_length`: int, default 4096
- `avatar_url`: string or null
- `description`: string or null

`total` is the count of all matching agents (not just the current page). Needed to render the "N agents" label in the UI.

#### `POST /agents`

Create a new agent persona.

**Request body**:
```json
{
  "name": "Llama3-Researcher",
  "description": "Optional description",
  "system_prompt": "You are a research assistant...",
  "model": "mistral:latest",
  "temperature": 0.7,
  "top_p": 0.95,
  "top_k": 40,
  "repeat_penalty": 1.1,
  "context_length": 4096,
  "avatar_url": null
}
```

**Response 201**: Full agent object (same shape as item in list).

**Response 422**: Validation error (see §6).

**Response 409**: `{"error": "AGENT_NAME_CONFLICT", "message": "An agent named 'X' already exists", "request_id": "uuid"}` — needed for the inline duplicate-name error in the form.

#### `GET /agents/{id}`

Fetch a single agent by ID.

**Response 200**: Full agent object.
**Response 404**: Standard error envelope.

#### `PATCH /agents/{id}`

Partial update. Frontend sends only changed fields. **Must be PATCH, not PUT** — the form saves individual field changes, and PATCH avoids overwriting concurrent edits in Phase 2.

**Request body**: Any subset of the create body fields.

**Response 200**: Updated full agent object.
**Response 404 / 409 / 422**: As above.

#### `DELETE /agents/{id}`

**Response 204**: No content.
**Response 404**: Standard error envelope.
**Response 409**: `{"error": "AGENT_HAS_ACTIVE_SESSIONS", ...}` if any open sessions use this agent. The frontend surfaces this as a warning dialog.

#### `GET /agents/{id}/sessions`

List sessions for a specific agent. Needed for the "sessions count" shown on each agent card and for filtering sessions in the sidebar by agent.

**Response 200**: Same pagination envelope as `GET /sessions`, filtered to this agent.

---

### 2.2 Sessions CRUD

#### `GET /sessions`

List sessions, most recent first (sorted by `updated_at` desc).

**Query params**:

| Param | Type | Default | Description |
|---|---|---|---|
| `limit` | int | 30 | Max items (1–200) |
| `cursor` | string | — | Pagination cursor |
| `agent_id` | string | — | Filter to sessions for one agent |

**Response 200**:
```json
{
  "items": [
    {
      "id": "uuid",
      "title": "What is the capital of France?",
      "agent_id": "uuid",
      "agent_name": "Llama3-Researcher",
      "agent_model": "mistral:latest",
      "message_count": 12,
      "created_at": "2026-03-30T10:00:00Z",
      "updated_at": "2026-03-30T10:32:00Z"
    }
  ],
  "next_cursor": "eyJpZCI6...",
  "total": 47
}
```

Session response shape notes:
- `agent_name`: snapshot of the agent name captured at session creation. Survives agent renames. Never nulled out even if the agent is deleted.
- `agent_model`: snapshot of the model at session creation. Survives model changes on the agent.
- Both snapshot fields are stored directly on the `Session` table (denormalized) so the sidebar renders without extra requests per session item.
- `title` is auto-generated by the backend from the first user message (truncated to 100 chars). When set, it is pushed to the frontend via the `session_updated` WebSocket event.

#### `POST /sessions`

Create a new session.

**Request body**:
```json
{
  "agent_id": "uuid",
  "title": "Optional override title"
}
```

**Response 201**:
```json
{
  "id": "uuid",
  "agent_id": "uuid",
  "agent_name": "Llama3-Researcher",
  "agent_model": "mistral:latest",
  "title": "New Session",
  "message_count": 0,
  "created_at": "2026-03-30T10:00:00Z",
  "updated_at": "2026-03-30T10:00:00Z"
}
```

#### `GET /sessions/{id}`

Fetch session metadata (messages are fetched separately via `GET /sessions/{id}/messages`).

**Response 200**: Full session object.

#### `PATCH /sessions/{id}`

Update session title (rename from sidebar dropdown).

**Request body**: `{"title": "New name"}`

**Response 200**: Updated session object.

#### `DELETE /sessions/{id}`

**Response 204**: No content. Cascades to delete all messages.

#### `POST /sessions/{id}/export`

Export a session as JSON or Markdown. The frontend cannot construct this reliably client-side because it does not hold all message metadata.

**Request body**: `{"format": "json" | "markdown"}`

**Response 200**:
- `Content-Type: application/json` (format=json) — returns session + messages as JSON blob.
- `Content-Type: text/markdown` (format=markdown) — returns formatted Markdown file.
- `Content-Disposition: attachment; filename="session-<id>.md"` — triggers browser download.

---

### 2.3 Messages

#### `GET /sessions/{id}/messages`

Fetch message history for a session.

**Query params**:

| Param | Type | Default | Description |
|---|---|---|---|
| `limit` | int | 100 | Max messages (1–500) |
| `cursor` | string | — | Pagination cursor (for "load earlier") |
| `order` | string | `asc` | `asc` or `desc` |

**Response 200**:
```json
{
  "items": [
    {
      "id": "uuid",
      "session_id": "uuid",
      "role": "user",
      "content": "What is the capital of France?",
      "position": 0,
      "model_id": null,
      "token_count": null,
      "created_at": "2026-03-30T10:32:00Z"
    },
    {
      "id": "uuid",
      "session_id": "uuid",
      "role": "assistant",
      "content": "The capital of France is Paris...",
      "position": 1,
      "model_id": "mistral:latest",
      "token_count": 142,
      "created_at": "2026-03-30T10:32:05Z"
    }
  ],
  "next_cursor": null,
  "total": 2
}
```

Message response shape notes:
- `position`: zero-based ordinal within the session. Used for reliable ordering and context window assembly.
- `model_id`: Ollama model used for this response. Null for user/system messages. Important for history: records which model produced each response even if the agent's model changes later.
- `token_count`: backfilled from the Ollama done chunk. Null until the message is complete.

#### `POST /sessions/{id}/messages`

Send a user message. This triggers the backend to persist the user message, then begin streaming the agent reply over WebSocket. The REST call returns after persisting both the user message and pre-allocating the assistant message ID.

**Request body**:
```json
{
  "content": "What is the capital of France?"
}
```

**Response 201**:
```json
{
  "user_message_id": "uuid",
  "assistant_message_id": "uuid"
}
```

The `assistant_message_id` is pre-allocated by the backend and echoed in the subsequent `stream_start` WebSocket event. This lets the frontend optimistically render the assistant message bubble before any tokens arrive, and correlate the stream with the correct message slot.

Frontend flow:
1. POST the message → receive `{user_message_id, assistant_message_id}` → append user bubble to UI.
2. WebSocket for this `session_id` receives `stream_start` (carrying the same `assistant_message_id`), then `stream_token` events, then `stream_end`.

#### `DELETE /sessions/{id}/messages`

Clear all messages from a session without deleting the session itself. Used by the "Clear chat" action.

**Response 204**: No content.

#### `POST /sessions/{id}/messages/{msg_id}/regenerate`

Regenerate an assistant message. The backend replays the user prompt that preceded the specified assistant message. Cleaner than re-sending via `POST /sessions/{id}/messages` because it does not create a duplicate user message in history.

**Response 201**: `{user_message_id, assistant_message_id}` — same shape as `POST /sessions/{id}/messages`. Stream arrives over WebSocket as normal.

#### `GET /sessions/{id}/token-count`

Return total tokens used across all messages in a session. Used for the "tokens used" stat and for warning when approaching context limit.

**Response 200**: `{"total_tokens": 3421, "context_limit": 32768, "pct_used": 10.4}`

---

### 2.4 Models

#### `GET /models`

List models available in the local Ollama instance.

**Response 200**:
```json
{
  "items": [
    {
      "id": "mistral:latest",
      "name": "mistral",
      "tag": "latest",
      "size_bytes": 7365960704,
      "quantization": "Q4_K_M",
      "family": "mistral",
      "parameter_count": "7B",
      "context_length": 32768,
      "modified_at": "2026-03-28T14:22:00Z",
      "is_loaded": true
    }
  ],
  "ollama_version": "0.1.32",
  "ollama_url": "http://localhost:11434"
}
```

No pagination needed — Ollama model lists are typically small (<20 entries).

`is_loaded` indicates whether the model is currently resident in Ollama memory (from `/api/ps`). Frontend shows `[●]` vs `[○]` indicator.

#### `GET /models/{model_id}`

Fetch full metadata for a single model (for the Details sheet). Sourced from Ollama `/api/show`.

Note: `model_id` in the URL path will contain a colon (e.g., `mistral:latest`). The backend must URL-decode this. Frontend encodes it: `encodeURIComponent("mistral:latest")` → `mistral%3Alatest`.

**Response 200**:
```json
{
  "id": "mistral:latest",
  "name": "mistral",
  "tag": "latest",
  "size_bytes": 7365960704,
  "quantization": "Q4_K_M",
  "family": "mistral",
  "parameter_count": "7B",
  "context_length": 32768,
  "embedding_length": 4096,
  "format": "gguf",
  "modified_at": "2026-03-28T14:22:00Z",
  "license": "Apache 2.0\n...",
  "modelfile": "FROM mistral\n...",
  "is_loaded": true
}
```

#### `GET /models/default`

Return the system-wide default model ID (stored in config, sourced from `OLLAMA_DEFAULT_MODEL` env var).

**Response 200**: `{"default_model_id": "llama3"}`
**Response 204**: No default set.

#### `PUT /models/default`

Set the system-wide default model. (PUT is intentional here — this is a singleton resource, not a partial update.)

**Request body**: `{"model_id": "llama3"}`

**Response 200**: `{"default_model_id": "llama3"}`

---

### 2.5 Health

#### `GET /health`

Health check. Always returns HTTP 200 — the frontend uses the `ollama_connected` field to drive the connection banner, not the HTTP status code (a 503 would cause the API client to throw, complicating error handling).

**Response 200**:
```json
{
  "status": "ok",
  "ollama_connected": true,
  "version": "0.1.0"
}
```

**Response 200** (degraded):
```json
{
  "status": "degraded",
  "ollama_connected": false,
  "version": "0.1.0"
}
```

---

## 3. WebSocket Protocol

### 3.1 Streaming Interaction Model

**Agreed in cross-review (ADR-003 v1.1 + ARCHITECTURE.md v1.0):**

- User sends a message via **REST**: `POST /api/v1/sessions/{id}/messages`
- Response includes `{user_message_id, assistant_message_id}` — the `assistant_message_id` is pre-allocated for correlation
- Streaming tokens arrive via **WebSocket**: `ws://host/ws/sessions/{session_id}`
- Frontend opens the WS on session start and keeps it open for the lifetime of the session
- **WS is receive-only from the frontend's perspective** — no messages are sent over it; all commands go via REST

This separates commands (REST: reliable delivery, HTTP status codes, typed request bodies) from streaming (WS: low-latency token delivery).

### 3.2 Connection

**Endpoint**: `ws://host/ws/sessions/{session_id}`

The frontend connects to the session WebSocket when entering a chat session (navigating to `/sessions/:id`). A single WebSocket connection per active session is maintained. The connection is reused across multiple messages within the same session.

**Connection lifecycle**:
```
Client                               Server
  |                                    |
  |--- WS handshake /ws/sessions/{id}->|
  |                                    |  (server validates session exists)
  |<-- connected (no message sent) ----|
  |                                    |
  |--- POST /api/v1/sessions/{id}/messages (REST) ---------->|
  |<-- {user_message_id, assistant_message_id}  -------------|
  |                                    |
  |<-- {"type":"stream_start", ...} ---|
  |<-- {"type":"stream_token", ...} ---|  (many)
  |<-- {"type":"stream_token", ...} ---|
  |<-- {"type":"stream_end",   ...} ---|
  |                                    |
  |  (connection stays open)           |
  |                                    |
  |--- POST /api/v1/sessions/{id}/messages (REST) ---------->|
  |<-- {user_message_id, assistant_message_id}  -------------|
  |<-- {"type":"stream_start", ...} ---|
  ...
  |--- WS close (1000 Normal) -------->|  (on navigation away)
```

### 3.3 Server → Client Event Types

All WebSocket messages are JSON. Every message has a `type` discriminator field. The full discriminated union:

```typescript
type ServerWSMessage =
  | StreamStartEvent
  | StreamTokenEvent
  | StreamEndEvent
  | StreamErrorEvent
  | SessionUpdatedEvent
  | PingEvent;
```

#### `stream_start`

Emitted once at the start of each agent response. Carries the pre-allocated `message_id` so the frontend can optimistically render the assistant message bubble before any tokens arrive.

```json
{
  "type": "stream_start",
  "message_id": "uuid",
  "session_id": "uuid"
}
```

Frontend action on `stream_start`:
- Create a new message entry in the UI with `role: "assistant"` and empty content, keyed by `message_id`.
- Show the streaming indicator (typing dots).
- Disable the send button.

#### `stream_token`

Emitted for each token (or small chunk) from Ollama.

```json
{
  "type": "stream_token",
  "message_id": "uuid",
  "content": "Paris"
}
```

Frontend action on `stream_token`:
- Append `content` to the in-progress message identified by `message_id`.
- Re-render the message bubble with the appended text.

#### `stream_end`

Emitted once after the final token.

```json
{
  "type": "stream_end",
  "message_id": "uuid",
  "token_count": 142,
  "finish_reason": "stop"
}
```

Frontend action on `stream_end`:
- Mark the message as complete (no longer streaming).
- Store `token_count` for display.
- Hide streaming indicator.
- Re-enable send button.
- `finish_reason` values: `"stop"` (natural end), `"length"` (context limit hit), `"cancelled"` (user interrupted).

#### `stream_error`

Emitted instead of `stream_end` if generation fails.

```json
{
  "type": "stream_error",
  "message_id": "uuid",
  "error": "OLLAMA_UNAVAILABLE",
  "message": "Ollama is not responding"
}
```

Error codes the frontend handles:

| `error` | UI action |
|---|---|
| `OLLAMA_UNAVAILABLE` | Show banner: "Ollama is offline. Start it with `ollama serve`." |
| `MODEL_NOT_FOUND` | Show inline error in chat: "Model X is not available." |
| `CONTEXT_EXCEEDED` | Show inline warning: "Context limit reached. Start a new session." |
| `GENERATION_FAILED` | Show generic retry prompt in chat. |
| `SESSION_NOT_FOUND` | Close WebSocket, redirect to home, show toast. |

Frontend action on `stream_error`:
- Remove the in-progress assistant message bubble (or mark it as failed).
- Show the appropriate error surface.
- Re-enable the send button.

#### `session_updated`

Emitted when the backend auto-generates a session title from the first user message (via Ollama `/api/generate`). Without this event, the sidebar would display "New Session" for all sessions until the user manually refreshes.

```json
{
  "type": "session_updated",
  "session_id": "uuid",
  "title": "auto-generated title"
}
```

Frontend action on `session_updated`:
- Update the session title in the sidebar and chat header without a full refetch.

#### `ping`

Keepalive from server to prevent proxy timeouts.

```json
{
  "type": "ping"
}
```

Frontend action: ignore silently.

### 3.4 No Client → Server Messages

The WebSocket is strictly server → client. All client actions go via REST. There are no client-to-server WebSocket messages in Phase 1.

Phase 2 extension: a `cancel_stream` message type may be added to allow the user to press a `[Stop]` button mid-stream. The backend should be designed to handle an abrupt WS close from the client as an implicit cancel signal (Phase 1 fallback).

### 3.5 WebSocket Close Codes

```
4000  internal server error
4004  session not found
4429  rate limited (Phase 2)
1000  normal close (client navigated away)
```

### 3.6 WebSocket Error Handling

| Scenario | Frontend behavior |
|---|---|
| Connection refused (backend down) | Show "Backend offline" banner. Poll `GET /health` every 5s. Reconnect when healthy. |
| WS close code 1006 (abnormal) | Attempt reconnect with exponential backoff: 1s, 2s, 4s, 8s, max 30s. After 5 failures, show "Connection lost" and stop. |
| WS close code 4004 (session not found) | Redirect to home, show error toast. Do not reconnect. |
| WS close code 1000 (normal) | No action. |

---

## 4. Authentication Header Design

Phase 1 has no authentication. However, the API client and backend are designed with auth slots so Phase 2 does not require breaking changes.

### Header Slot

All requests from the frontend API client pass through an `Authorization` header slot, even if it is empty in Phase 1:

```typescript
const headers: Record<string, string> = {
  "Content-Type": "application/json",
};

if (authToken) {
  headers["Authorization"] = `Bearer ${authToken}`;
}
```

In Phase 1, `authToken` is always `undefined`. The backend must not reject requests missing the `Authorization` header in Phase 1.

### Backend Middleware Stub

```python
# Phase 1 stub — always passes
async def get_current_user(
    authorization: Optional[str] = Header(None)
) -> Optional[str]:
    # Phase 2: validate JWT, return user_id
    # Phase 1: return None (anonymous)
    return None
```

### WebSocket Auth Slot

WebSocket connections cannot send arbitrary headers in all browsers. The standard pattern is a token in the query string:

```
ws://host/ws/sessions/{session_id}?token=<jwt>
```

In Phase 1, no token is required and the backend ignores the `token` query param. The frontend WebSocket client always appends `?token=<value>` if a token exists (no-op in Phase 1).

### X-Request-ID Header

The frontend generates a `X-Request-ID` header on every request (UUID v4) and logs it to the browser console. The backend echoes this value back in the response as `X-Request-ID` and in the error envelope's `request_id` field. This makes bug report correlation straightforward.

---

## 5. OpenAPI-First Approach

### Proposed Workflow

```
1. Backend Lead writes docs/openapi.yaml
2. Architect reviews and approves
3. Backend Lead generates FastAPI route stubs from spec (or hand-implements matching spec)
4. Frontend generates TypeScript client from spec
5. Any API change → update spec first → regenerate both sides
```

### Tooling

**TypeScript client generation**:
```bash
npx openapi-typescript docs/openapi.yaml --output frontend/src/api/schema.d.ts
```

Pair with `openapi-fetch` for a zero-overhead typed HTTP client:

```typescript
import createClient from "openapi-fetch";
import type { paths } from "./schema";

const client = createClient<paths>({ baseUrl: import.meta.env.VITE_API_BASE_URL + "/api/v1" });

const { data, error } = await client.GET("/agents", {
  params: { query: { limit: 50 } }
});
```

### Spec Location

```
ai-orchestration-platform/
  docs/
    openapi.yaml        <-- source of truth (Backend Lead owns)
  frontend/
    src/
      api/
        schema.d.ts     <-- generated (do not edit manually)
        client.ts       <-- thin wrapper around openapi-fetch
```

### Minimum Required Spec Sections

- `info.version` matching the backend `version` from `GET /health`.
- `servers` with `http://localhost:8000` for development.
- All request body schemas with `required` arrays.
- All response schemas for 200/201/204/400/404/409/422/500.
- `components/schemas` for reused types (`Agent`, `Session`, `Message`, `Model`, `ErrorEnvelope`).
- `tags` grouping endpoints: `agents`, `sessions`, `messages`, `models`, `health`.

---

## 6. Error Response Conventions

All non-2xx responses follow this envelope:

```json
{
  "error": "AGENT_NAME_CONFLICT",
  "message": "An agent named 'Llama3-Researcher' already exists",
  "details": {
    "field": "name",
    "value": "Llama3-Researcher"
  },
  "request_id": "uuid"
}
```

| Field | Type | Notes |
|---|---|---|
| `error` | string | Machine-readable code (SCREAMING_SNAKE_CASE). Never changes between versions. |
| `message` | string | Human-readable description. May change between versions. |
| `details` | object or null | Field-level details for validation errors. |
| `request_id` | string | Correlates frontend logs with backend logs. Echoed from `X-Request-ID` header. |

**Validation errors (422)**:

```json
{
  "error": "VALIDATION_ERROR",
  "message": "Request body is invalid",
  "details": {
    "fields": [
      {"field": "temperature", "message": "Must be between 0.0 and 2.0"},
      {"field": "name", "message": "This field is required"}
    ]
  },
  "request_id": "uuid"
}
```

The frontend form uses `details.fields` to map backend validation errors to individual form fields via React Hook Form's `setError`.

**Do not** use FastAPI's default 422 Unprocessable Entity response shape (Pydantic's `detail` array). Wrap it with a custom exception handler in the backend.

**Common error codes**:

| Code | HTTP status | Description |
|---|---|---|
| `AGENT_NOT_FOUND` | 404 | Agent ID does not exist |
| `AGENT_NAME_CONFLICT` | 409 | Agent name already taken |
| `AGENT_HAS_ACTIVE_SESSIONS` | 409 | Cannot delete agent with active sessions |
| `SESSION_NOT_FOUND` | 404 | Session ID does not exist |
| `MESSAGE_NOT_FOUND` | 404 | Message ID does not exist |
| `VALIDATION_ERROR` | 422 | Request body failed validation |
| `OLLAMA_UNAVAILABLE` | 503 | Ollama is not reachable |
| `MODEL_NOT_FOUND` | 404 | Model ID not in Ollama |
| `INTERNAL_ERROR` | 500 | Unexpected server error |

---

## 7. Frontend-Specific Concerns

### 7.1 CORS

In development, the backend must allow:
```
Access-Control-Allow-Origin: http://localhost:5173
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE, PUT, OPTIONS
Access-Control-Allow-Headers: Content-Type, Authorization, X-Request-ID
```

Do not use `*` even in dev — it prevents credentials from working in Phase 2 without a config change. The Vite proxy eliminates CORS for most dev traffic anyway.

### 7.2 Optimistic Updates

The frontend uses optimistic updates for:
- Session title rename (`PATCH /sessions/{id}`).
- Agent create/edit (`POST /agents`, `PATCH /agents/{id}`).

Handled via React Query's `onMutate` / `onError` hooks. Target < 200ms for CRUD operations (excluding Ollama calls).

### 7.3 Content-Type for PATCH

Use `Content-Type: application/json` for all PATCH requests. Do not use `application/merge-patch+json` (RFC 7396) — the FastAPI default parser handles `application/json` out of the box.

### 7.4 Polling vs. WebSocket for Model List

The models panel needs to reflect newly pulled Ollama models. The frontend will not poll continuously. Instead:
- A `[↻ Refresh]` button calls `GET /models` on demand.
- No long-polling in Phase 1.

### 7.5 Model ID Encoding

Ollama model IDs contain colons (e.g., `mistral:latest`). The frontend must URL-encode them when used in path segments: `encodeURIComponent("mistral:latest")` → `mistral%3Alatest`. The backend must URL-decode path parameters before matching.

---

## 8. MSW Handler Coverage

All Vitest component and hook tests use MSW 2.x for API mocking (`onUnhandledRequest: "error"`). The following handlers must be set up in `src/tests/mocks/handlers.ts`. All paths use the `/api/v1` prefix.

### Agents

```typescript
http.get("/api/v1/agents", resolver),
http.post("/api/v1/agents", resolver),
http.get("/api/v1/agents/:id", resolver),
http.patch("/api/v1/agents/:id", resolver),
http.delete("/api/v1/agents/:id", resolver),
http.get("/api/v1/agents/:id/sessions", resolver),
```

### Sessions

```typescript
http.get("/api/v1/sessions", resolver),
http.post("/api/v1/sessions", resolver),
http.get("/api/v1/sessions/:id", resolver),
http.patch("/api/v1/sessions/:id", resolver),
http.delete("/api/v1/sessions/:id", resolver),
http.post("/api/v1/sessions/:id/export", resolver),
```

### Messages

```typescript
http.get("/api/v1/sessions/:id/messages", resolver),
http.post("/api/v1/sessions/:id/messages", resolver),
http.delete("/api/v1/sessions/:id/messages", resolver),
http.post("/api/v1/sessions/:id/messages/:msgId/regenerate", resolver),
http.get("/api/v1/sessions/:id/token-count", resolver),
```

### Models

```typescript
http.get("/api/v1/models", resolver),
http.get("/api/v1/models/default", resolver),
http.put("/api/v1/models/default", resolver),
http.get("/api/v1/models/:modelId", resolver),
```

### Health

```typescript
http.get("/api/v1/health", resolver),
```

### WebSocket (MSW 2.x `ws()` handler)

The `useWebSocket.ts` hook and `useChat.ts` hook must be testable with a WS mock:

```typescript
import { ws } from "msw";

const chatSocket = ws.link("ws://localhost:8000/ws/sessions/:sessionId");

// In handlers:
chatSocket.addEventListener("connection", ({ client }) => {
  // Emit mock stream_start, stream_token, stream_end events
});
```

---

## 9. Frontend File Inventory

The following files make up the frontend implementation. All are required for Phase 1.

### Pages (`src/pages/`)

| File | Route | Description |
|---|---|---|
| `index.tsx` | `/` | Welcome / empty state screen |
| `chat.tsx` | `/sessions/:sessionId` | Chat view |
| `agents.tsx` | `/agents` | Persona management panel |
| `settings.tsx` | `/models` | Model config panel |

### Components (`src/components/`)

| Directory | Components |
|---|---|
| `ui/` | shadcn/ui primitives (Button, Input, Textarea, Sheet, Dialog, etc.) |
| `chat/` | `ChatWindow`, `MessageBubble`, `StreamingIndicator` |
| `agents/` | `AgentCard`, `PersonaForm`, `ModelPicker` |
| `layout/` | `AppShell`, `Sidebar`, `Header` |

### Hooks (`src/hooks/`)

| File | Description |
|---|---|
| `useWebSocket.ts` | WebSocket connection management, reconnect logic, event dispatch |
| `useChat.ts` | Composes WebSocket stream state + message list + send action + streaming indicator state. Primary hook for the Chat View. |
| `useAgent.ts` | Agent CRUD operations, React Query integration |
| `useSession.ts` | Session CRUD operations, React Query integration |

### Lib (`src/lib/`)

| File | Description |
|---|---|
| `api.ts` | Generated OpenAPI client (openapi-fetch wrapper) |
| `ws.ts` | WebSocket client — connection management, reconnect logic, discriminated union event parsing. Separate from `useWebSocket.ts` so the low-level WS protocol is not coupled to React. |
| `types.ts` | Shared TypeScript types (re-exports from generated schema + any hand-authored extras) |
| `utils.ts` | Generic utilities (cn, formatDate, etc.) |

### API (`src/api/`)

| File | Description |
|---|---|
| `schema.d.ts` | Generated from `docs/openapi.yaml` via `openapi-typescript`. Do not edit manually. |
| `client.ts` | Thin wrapper around `openapi-fetch`, sets base URL from env, attaches `X-Request-ID` header. |

---

## 10. Open Questions for Architect

These items are resolved from cross-review (documented for traceability) or remain open for human approval before Phase 1 implementation begins.

### Resolved in Cross-Review

| # | Question | Resolution |
|---|---|---|
| R1 | REST-send vs WS-send for user messages? | **REST-send / WS-receive**. `POST /sessions/{id}/messages` returns `{user_message_id, assistant_message_id}`. WS is receive-only. |
| R2 | WS endpoint URL? | **`ws://host/ws/sessions/{session_id}`**. No `/chat` suffix. |
| R3 | WS event type names? | **`stream_start`, `stream_token`, `stream_end`, `stream_error`, `session_updated`, `ping`**. |
| R4 | PUT vs PATCH for agent/session update? | **PATCH**. Backend Lead implements PATCH for partial updates. |
| R5 | Flat Agent schema vs `model_config` table? | **Flat Agent schema**. `model_config` is a Phase 2 extension slot. All model parameters are direct columns on `Agent`. |
| R6 | `agent_id` FK vs `session_agent` join table? | **Direct `agent_id` FK**. Single-agent-per-session in Phase 1. `session_agent` is a Phase 2 extension slot. |
| R7 | How does frontend learn session title was auto-generated? | **`session_updated` WS event**. Backend emits after title is generated. Sidebar updates without polling. |
| R8 | Env var prefix (`APP_` vs no prefix)? | **No prefix**. `DATABASE_URL`, `OLLAMA_BASE_URL`, etc. |

### Remaining Open (Human Approval Required)

| # | Question | Impact | Recommendation |
|---|---|---|---|
| 1 | Agent chaining in Phase 1? | PROJECT.md mentions "simple pipeline graphs in Phase 1" but the data model defers chaining. | Confirm: single-agent-per-session is correct Phase 1 scope. |
| 2 | Default model: `llama3` — confirm or specify alternate. | Affects `OLLAMA_DEFAULT_MODEL` env var default and new-agent form pre-selection. | Confirm `llama3` or specify. |
| 3 | shadcn/ui design scheme: default gray or specific palette? | Affects initial Tailwind config. | Confirm preference. |
| 4 | Model ID format in URLs: native `mistral:latest` (encoded) vs URL-safe alias? | Affects all `GET /models/{id}` call sites. | Keep native Ollama format; document encoding requirement. |
