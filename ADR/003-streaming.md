# ADR-003: Streaming Architecture

**Status**: Revised after cross-agent review (v1.1)
**Date**: Phase 0, cross-review round
**Deciders**: Architect (Level 2 authority)

---

## Context

Three agents (Backend Lead, Frontend Lead, ADR-003 original) had conflicting WebSocket specs. Cross-review surfaced two critical conflicts:
1. WS endpoint URL (three different paths)
2. WS event type names (no two documents agreed)
3. Whether the client sends messages via WS or REST

All agents reviewed and agreed on the resolutions below.

---

## Decisions

### 1. REST-send / WS-receive (changed from original ADR-003)

Original ADR-003 had the client send messages over WebSocket. After cross-review:

- **User messages**: `POST /api/v1/sessions/{id}/messages` (REST)
  - Response includes pre-allocated `assistant_message_id` for correlation
  - REST gives reliable delivery, HTTP status codes, and typed request bodies
- **Streaming tokens**: arrive via WebSocket (receive-only from client perspective)

**Rationale**: Cleaner separation of concerns. Commands via REST (reliable); stream via WS (low-latency). Frontend Lead and Backend Lead both agree.

### 2. WebSocket URL

**Final**: `ws://host/ws/sessions/{session_id}`

Eliminated `/chat` suffix (WS endpoint is chat-only; redundant). Aligns `session_id` path param naming with REST API.

### 3. WebSocket Event Type Names

**Final discriminated union** (all agents agreed):

```json
{ "type": "stream_start",    "message_id": "uuid", "session_id": "uuid" }
{ "type": "stream_token",    "message_id": "uuid", "content": "..." }
{ "type": "stream_end",      "message_id": "uuid", "token_count": 42, "finish_reason": "stop" }
{ "type": "stream_error",    "message_id": "uuid", "error": "OLLAMA_UNAVAILABLE", "message": "..." }
{ "type": "session_updated", "session_id": "uuid", "title": "auto-generated title" }
{ "type": "ping" }
```

`stream_start` carries the pre-allocated `message_id` so the frontend can optimistically render the message bubble before any tokens arrive.

`session_updated` is sent when the backend auto-generates a session title from the first message (via `POST /api/generate`).

### 4. No client → server messages

WS is strictly server → client. All client actions go via REST.

---

## Backend Implementation

```python
# app/routers/ws.py
@router.websocket("/ws/sessions/{session_id}")
async def chat_ws(session_id: str, websocket: WebSocket, db: AsyncSession = Depends(get_db)):
    await websocket.accept()
    # Keep alive — tokens are pushed when REST endpoint triggers engine
    ...
```

The agent engine holds a registry of `{session_id: WebSocket}` for the current process. When `POST /sessions/{id}/messages` is called, the engine looks up the active WS and streams tokens to it.

---

## Consequences

**Positive**: Frontend state machine is simple (pure receive); REST gives reliable message delivery; `message_id` correlation enables optimistic UI

**Negative**: WS registry is in-process (single server instance only — acceptable for Phase 1 local use); Phase 2 will need Redis pub/sub for multi-instance
