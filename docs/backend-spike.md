# Backend Spike: Ollama Streaming Integration

**Author**: Backend Lead
**Phase**: 0 — Architecture
**Date**: 2026-03-30
**Status**: Revised after cross-agent review (v1.1 — aligned with ARCHITECTURE.md)

---

## Overview

This document captures the results of the Ollama streaming spike. It covers:

- Ollama API endpoints relevant to this project (`/api/generate` and `/api/chat`)
- How to consume them with streaming in Python using `httpx` async
- Recommended library choices and rationale
- Error handling patterns
- Integration shape for the FastAPI service layer and WebSocket relay

**Streaming architecture (agreed in cross-review)**:
- User messages are sent via **REST**: `POST /api/v1/sessions/{id}/messages`
- Streaming tokens are received via **WebSocket**: `ws://host/ws/sessions/{session_id}`
- The WebSocket is receive-only from the frontend's perspective — no messages are sent over it

---

## 1. Ollama API Reference

Ollama runs a local HTTP server at `http://ollama:11434` by default (Docker Compose service name).

### 1.1 `/api/generate` — Single-turn completion

Accepts a model name, a prompt, optional system prompt, and generation parameters. Returns a stream of newline-delimited JSON objects. Each object carries a `response` fragment and a `done` boolean. When `done` is `true`, the final object includes token usage stats.

**Request shape:**
```json
POST /api/generate
{
  "model": "llama3",
  "prompt": "Why is the sky blue?",
  "system": "You are a helpful assistant.",
  "stream": true,
  "options": {
    "temperature": 0.7,
    "num_ctx": 4096,
    "top_p": 0.95
  }
}
```

**Stream response fragment:**
```json
{"model":"llama3","created_at":"2026-03-30T10:00:00Z","response":"The ","done":false}
{"model":"llama3","created_at":"2026-03-30T10:00:00Z","response":"sky ","done":false}
{"model":"llama3","created_at":"2026-03-30T10:00:00Z","response":"is blue","done":false}
{"model":"llama3","created_at":"2026-03-30T10:00:00Z","response":"","done":true,
  "total_duration":1234567890,"load_duration":100,"prompt_eval_count":12,
  "eval_count":42,"eval_duration":900000000}
```

### 1.2 `/api/chat` — Multi-turn conversation

Accepts a model name and a `messages` array (OpenAI-compatible role/content format). This is the primary endpoint for this project because it handles conversation context natively, removing the need to manually reconstruct a prompt from history.

**Request shape:**
```json
POST /api/chat
{
  "model": "llama3",
  "stream": true,
  "messages": [
    {"role": "system", "content": "You are a helpful assistant."},
    {"role": "user",   "content": "Why is the sky blue?"},
    {"role": "assistant", "content": "Because of Rayleigh scattering."},
    {"role": "user",   "content": "Can you elaborate?"}
  ],
  "options": {
    "temperature": 0.7,
    "num_ctx": 4096,
    "top_p": 0.95
  }
}
```

**Stream response fragment:**
```json
{"model":"llama3","created_at":"2026-03-30T10:00:00Z",
  "message":{"role":"assistant","content":"Sure, "},"done":false}
{"model":"llama3","created_at":"2026-03-30T10:00:00Z",
  "message":{"role":"assistant","content":"Rayleigh"},"done":false}
{"model":"llama3","created_at":"2026-03-30T10:00:00Z",
  "message":{"role":"assistant","content":""},"done":true,
  "total_duration":1234567890,"eval_count":88}
```

**Decision**: This project uses `/api/chat` as the primary endpoint. `/api/generate` is retained only for single-shot utility calls (e.g., title generation from the first message) where no prior history is needed.

---

## 2. Library Choice

### 2.1 `httpx` (async) — Primary HTTP client

`httpx` is the recommended choice over `aiohttp` or `requests` for the following reasons:

| Criterion | `httpx` | `aiohttp` | `requests` |
|---|---|---|---|
| Async-native | Yes | Yes | No (sync only) |
| Sync fallback | Yes (`httpx.Client`) | No | Yes |
| FastAPI ecosystem fit | Excellent (used in `TestClient`) | Good | Poor |
| Streaming support | `aiter_lines()` | `content.iter_any()` | `iter_content()` |
| HTTP/2 support | Yes | Yes | No |
| Timeout granularity | Connect + read separately | Connect + read separately | Less granular |
| Maintenance | Active, well-documented | Active | Mature/stable |

`httpx` async streaming via `aiter_lines()` maps cleanly to Ollama's newline-delimited JSON protocol.

### 2.2 `ollama` (official Python SDK) — Not used in Phase 1

Ollama publishes an official Python SDK (`pip install ollama`). It wraps `httpx` internally and exposes `ollama.AsyncClient.chat(stream=True)`. **Phase 1 uses raw `httpx` directly** for the following reasons:

- Full control over timeout, retry, and connection pool configuration
- Avoids an additional dependency layer that could mask errors
- Direct `httpx` usage is more testable (mock at the transport layer)

The SDK may be re-evaluated in Phase 2.

---

## 3. Code Examples

### 3.1 Streaming `/api/chat` with `httpx` async

```python
# backend/app/services/ollama.py

from __future__ import annotations

import json
from collections.abc import AsyncIterator
from typing import Any

import httpx

OLLAMA_BASE_URL = "http://ollama:11434"
DEFAULT_TIMEOUT = httpx.Timeout(connect=5.0, read=180.0, write=10.0, pool=5.0)


async def stream_chat(
    model: str,
    messages: list[dict[str, str]],
    options: dict[str, Any] | None = None,
    client: httpx.AsyncClient | None = None,
) -> AsyncIterator[str]:
    """
    Stream token fragments from Ollama /api/chat.

    Yields individual text fragments (content strings) as they arrive.
    The final done=True chunk is consumed internally; callers receive only
    non-empty content fragments.

    Args:
        model:    Ollama model name, e.g. "llama3", "mistral".
        messages: Conversation history in role/content format.
        options:  Ollama generation options (temperature, num_ctx, top_p, etc.).
        client:   Optional shared AsyncClient. If not provided, uses shared_client.

    Yields:
        str: Non-empty token fragments from the assistant response.

    Raises:
        OllamaConnectionError: If the server is unreachable.
        OllamaModelNotFoundError: If the requested model is not pulled.
        OllamaStreamError: For any other non-2xx response or parse error.
    """
    http_client = client or shared_client
    payload: dict[str, Any] = {
        "model": model,
        "messages": messages,
        "stream": True,
    }
    if options:
        payload["options"] = options

    async with http_client.stream("POST", "/api/chat", json=payload) as response:
        _raise_for_ollama_status(response)
        async for line in response.aiter_lines():
            if not line:
                continue
            try:
                chunk = json.loads(line)
            except json.JSONDecodeError as exc:
                raise OllamaStreamError(
                    f"Failed to parse stream chunk: {line!r}"
                ) from exc

            content: str = chunk.get("message", {}).get("content", "")
            if content:
                yield content

            if chunk.get("done"):
                break
```

### 3.2 Streaming `/api/generate` (single-turn utility)

```python
async def stream_generate(
    model: str,
    prompt: str,
    system: str | None = None,
    options: dict[str, Any] | None = None,
    client: httpx.AsyncClient | None = None,
) -> AsyncIterator[str]:
    """
    Stream token fragments from Ollama /api/generate.

    Yields individual response fragments. Used for one-shot tasks
    (title generation) where no conversation history is needed.
    """
    http_client = client or shared_client
    payload: dict[str, Any] = {
        "model": model,
        "prompt": prompt,
        "stream": True,
    }
    if system:
        payload["system"] = system
    if options:
        payload["options"] = options

    async with http_client.stream("POST", "/api/generate", json=payload) as response:
        _raise_for_ollama_status(response)
        async for line in response.aiter_lines():
            if not line:
                continue
            try:
                chunk = json.loads(line)
            except json.JSONDecodeError as exc:
                raise OllamaStreamError(
                    f"Failed to parse stream chunk: {line!r}"
                ) from exc

            content: str = chunk.get("response", "")
            if content:
                yield content

            if chunk.get("done"):
                break
```

### 3.3 FastAPI WebSocket endpoint (REST-send / WS-receive architecture)

The WebSocket endpoint at `/ws/sessions/{session_id}` is the server-to-client streaming channel. The client sends no messages over it. When the REST endpoint `POST /api/v1/sessions/{id}/messages` is called, the agent engine looks up the active WebSocket for the session and streams tokens to it.

```python
# backend/app/routers/ws.py

from fastapi import APIRouter, WebSocket, WebSocketDisconnect, Depends
from sqlmodel.ext.asyncio.session import AsyncSession
from app.db.session import get_db
from app.services.agent_engine import ws_registry

router = APIRouter()


@router.websocket("/ws/sessions/{session_id}")
async def session_ws(
    session_id: str,
    websocket: WebSocket,
    db: AsyncSession = Depends(get_db),
) -> None:
    """
    Receive-only WebSocket for streaming token events.

    The client opens this connection when entering a chat session and keeps it
    open. The server pushes events when the REST endpoint triggers the agent
    engine. The client never sends messages over this channel.

    Event types pushed to client:
      stream_start    — emitted before the first token; carries pre-allocated message_id
      stream_token    — individual token fragment
      stream_end      — generation complete; carries token_count and finish_reason
      stream_error    — error during generation
      session_updated — auto-generated title is ready
      ping            — keepalive heartbeat
    """
    await websocket.accept()

    # Validate session exists
    session = await db.get(Session, session_id)
    if session is None:
        await websocket.close(code=4004)
        return

    # Register this WS so the agent engine can push tokens to it
    ws_registry[session_id] = websocket

    try:
        # Keep the connection open; we only receive pong/close from the client
        while True:
            # Drain any incoming frames (close handshake, pings from client)
            await websocket.receive_text()
    except WebSocketDisconnect:
        pass
    finally:
        ws_registry.pop(session_id, None)
```

**Agent engine pushes events** after `POST /api/v1/sessions/{id}/messages` triggers generation:

```python
# backend/app/services/agent_engine.py (excerpt)

import asyncio
from app.services.ollama import stream_chat
from app.routers.ws import ws_registry  # or a shared module


async def run_generation(session_id: str, message_id: str, ...) -> None:
    ws = ws_registry.get(session_id)

    if ws:
        await ws.send_json({
            "type": "stream_start",
            "message_id": message_id,
            "session_id": session_id,
        })

    accumulated = []
    try:
        async for token in stream_chat(model=..., messages=...):
            accumulated.append(token)
            if ws:
                await ws.send_json({
                    "type": "stream_token",
                    "message_id": message_id,
                    "content": token,
                })
    except OllamaConnectionError as exc:
        if ws:
            await ws.send_json({
                "type": "stream_error",
                "message_id": message_id,
                "error": "OLLAMA_UNAVAILABLE",
                "message": str(exc),
            })
        return

    if ws:
        await ws.send_json({
            "type": "stream_end",
            "message_id": message_id,
            "token_count": token_count,
            "finish_reason": "stop",
        })
```

### 3.4 Non-streaming health check

Used at startup and in the `/api/v1/health` endpoint to verify Ollama is reachable and the required model is available.

```python
async def check_model_available(
    model: str,
    client: httpx.AsyncClient | None = None,
) -> bool:
    """
    Returns True if the model is present in Ollama's local library.
    Calls GET /api/tags which lists all pulled models.
    """
    http_client = client or shared_client
    try:
        response = await http_client.get("/api/tags")
        response.raise_for_status()
        data = response.json()
        model_names = [m["name"] for m in data.get("models", [])]
        # Ollama model names may include tags, e.g. "llama3:latest"
        return any(m.startswith(model) for m in model_names)
    except httpx.HTTPError:
        return False
```

---

## 4. Error Handling

### 4.1 Custom exception hierarchy

All Ollama-specific errors are wrapped in a project-local hierarchy so that callers (routers, engine) never import `httpx` directly.

```python
# backend/app/services/ollama_exceptions.py


class OllamaError(Exception):
    """Base class for all Ollama service errors."""


class OllamaConnectionError(OllamaError):
    """Ollama server is unreachable (network error, server not started)."""


class OllamaModelNotFoundError(OllamaError):
    """The requested model has not been pulled to the local Ollama instance."""


class OllamaStreamError(OllamaError):
    """Error occurred while reading or parsing the response stream."""


class OllamaTimeoutError(OllamaError):
    """Request to Ollama timed out (model loading or generation too slow)."""
```

### 4.2 Status-to-exception mapping

```python
# backend/app/services/ollama.py (continued)

def _raise_for_ollama_status(response: httpx.Response) -> None:
    """
    Inspect an httpx Response before streaming begins and raise the appropriate
    OllamaError subclass. Must be called before iterating the stream.
    """
    if response.status_code == 200:
        return
    if response.status_code == 404:
        raise OllamaModelNotFoundError(
            "Model not found (HTTP 404). "
            "Run `ollama pull <model>` to download it."
        )
    try:
        body = response.read().decode(errors="replace")
    except Exception:
        body = "<unreadable>"
    raise OllamaStreamError(
        f"Ollama returned HTTP {response.status_code}: {body}"
    )
```

### 4.3 Connection error wrapping

Network-level errors from `httpx` are caught at the service boundary and re-raised as `OllamaConnectionError`:

```python
async def _safe_stream_chat(...) -> AsyncIterator[str]:
    try:
        async for token in stream_chat(...):
            yield token
    except httpx.ConnectError as exc:
        raise OllamaConnectionError(
            "Cannot connect to Ollama. Is `ollama serve` running at "
            f"{OLLAMA_BASE_URL}?"
        ) from exc
    except httpx.ReadTimeout as exc:
        raise OllamaTimeoutError(
            "Ollama read timeout. The model may be loading or generation is "
            "taking too long. Increase OLLAMA_READ_TIMEOUT."
        ) from exc
    except httpx.HTTPError as exc:
        raise OllamaStreamError(f"HTTP error during stream: {exc}") from exc
```

### 4.4 Timeout configuration

The read timeout must be generous. A cold model load (first request after `ollama serve`) can take 10–60 seconds depending on hardware and model size. Defaults align with the `OLLAMA_READ_TIMEOUT` env var:

```python
DEFAULT_TIMEOUT = httpx.Timeout(
    connect=5.0,   # seconds: fail fast if the server is not listening
    read=180.0,    # seconds: generous for large model loads and long responses
    write=10.0,    # seconds: for the request body upload
    pool=5.0,      # seconds: waiting for a connection from the pool
)
```

---

## 5. Recommended `httpx.AsyncClient` Lifecycle

For production use in Phase 1, the `httpx.AsyncClient` is a **shared, lifespan-managed instance** rather than one created per request. This avoids connection pool churn and aligns with the FastAPI lifespan pattern.

```python
# backend/app/main.py

from contextlib import asynccontextmanager
from fastapi import FastAPI
import httpx
from app.services import ollama as ollama_service
from app.db.engine import init_db

@asynccontextmanager
async def lifespan(app: FastAPI):
    # Startup: initialise DB and create shared Ollama client
    await init_db()
    ollama_service.shared_client = httpx.AsyncClient(
        base_url=ollama_service.OLLAMA_BASE_URL,
        timeout=ollama_service.DEFAULT_TIMEOUT,
    )
    yield
    # Shutdown: close cleanly
    await ollama_service.shared_client.aclose()

app = FastAPI(lifespan=lifespan)
```

The service functions accept an optional `client` parameter; when not provided they use `shared_client`. This makes unit testing easy — pass a mock transport:

```python
# backend/tests/unit/test_ollama_service.py

import httpx
import pytest
from app.services.ollama import stream_chat

FAKE_STREAM = b'\n'.join([
    b'{"message":{"role":"assistant","content":"Hello"},"done":false}',
    b'{"message":{"role":"assistant","content":"!"},"done":false}',
    b'{"message":{"role":"assistant","content":""},"done":true}',
])

class FakeTransport(httpx.AsyncBaseTransport):
    async def handle_async_request(self, request):
        return httpx.Response(200, content=FAKE_STREAM)

@pytest.mark.asyncio
async def test_stream_chat_yields_tokens():
    client = httpx.AsyncClient(transport=FakeTransport())
    tokens = []
    async for token in stream_chat(
        model="llama3",
        messages=[{"role": "user", "content": "Hi"}],
        client=client,
    ):
        tokens.append(token)
    assert tokens == ["Hello", "!"]
```

---

## 6. Environment Configuration

All connection parameters are configurable via environment variables, loaded via `pydantic-settings`. **No `APP_` prefix** — bare variable names are used.

```python
# backend/app/config.py

from pydantic_settings import BaseSettings


class Settings(BaseSettings):
    database_url: str = "sqlite+aiosqlite:///./app.db"
    ollama_base_url: str = "http://ollama:11434"
    ollama_default_model: str = "llama3"
    ollama_read_timeout: float = 180.0
    log_level: str = "info"
    cors_origins: str = "http://localhost:5173"
    testing: str = ""  # If set, use in-memory SQLite

    # No env_prefix — env var names match field names exactly:
    # DATABASE_URL, OLLAMA_BASE_URL, OLLAMA_DEFAULT_MODEL, etc.
```

Full variable reference (from ARCHITECTURE.md):

| Variable | Default | Description |
|---|---|---|
| `DATABASE_URL` | `sqlite+aiosqlite:///./app.db` | SQLite connection string |
| `OLLAMA_BASE_URL` | `http://ollama:11434` | Ollama service URL |
| `OLLAMA_DEFAULT_MODEL` | `llama3` | Default model for new agents |
| `OLLAMA_READ_TIMEOUT` | `180.0` | Generous timeout for cold model loads |
| `LOG_LEVEL` | `info` | uvicorn log level |
| `CORS_ORIGINS` | `http://localhost:5173` | Allowed CORS origins |
| `TESTING` | (unset) | If set, use in-memory SQLite for tests |

---

## 7. Summary of Recommendations

| Decision | Choice | Rationale |
|---|---|---|
| Primary endpoint | `/api/chat` | Native multi-turn context management |
| Utility endpoint | `/api/generate` | One-shot tasks (title gen) |
| HTTP client | `httpx` async | FastAPI ecosystem, streaming, testability |
| Ollama SDK | Not used (Phase 1) | Prefer direct control; revisit Phase 2 |
| Client lifecycle | Shared lifespan instance | Avoid per-request pool overhead |
| Error model | Custom exception hierarchy | Isolates callers from `httpx` internals |
| Read timeout | 180 s default, configurable via `OLLAMA_READ_TIMEOUT` | Accounts for cold model load |
| Testing pattern | `httpx.AsyncBaseTransport` mock | No real Ollama needed in unit tests |
| Service location | `app/services/ollama.py` | Consistent with ARCHITECTURE.md component layout |
| WS router | `app/routers/ws.py` | Dedicated router for WebSocket endpoint |
| WS endpoint URL | `/ws/sessions/{session_id}` | Aligns with REST `session_id` param naming |
| Streaming model | REST-send / WS-receive | Commands via REST (reliable); stream via WS (low-latency) |
| Env var prefix | None (bare names) | Agreed by Backend Lead and DevOps in cross-review |

---

## 8. Dependencies

Add to `backend/requirements.txt` (or `pyproject.toml`):

```
httpx>=0.27.0
fastapi>=0.111.0
pydantic-settings>=2.3.0
uvicorn[standard]>=0.30.0
```

No additional streaming library is required — `httpx` handles newline-delimited JSON streaming natively via `aiter_lines()`.
