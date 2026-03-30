# SQLite Schema

**Author**: Backend Lead
**Phase**: 0 — Architecture
**Date**: 2026-03-30
**Status**: Revised after cross-agent review (v1.1 — aligned with ARCHITECTURE.md)

---

## Overview

This document defines the SQLite schema for the AI Orchestration Platform's Phase 1 local data layer. All models are expressed as SQLModel class definitions (which are simultaneously Pydantic models and SQLAlchemy ORM models), targeting SQLite via the `aiosqlite` async driver.

**3-table schema. Hard deletes only. `create_all()` on startup. No Alembic until Phase 2.**

Tables covered:

| Table | Purpose |
|---|---|
| `agent` | Agent persona definitions (system prompt, model parameters — all flat on the table) |
| `session` | Conversation threads, with agent snapshot fields |
| `message` | Individual messages within a session |

---

## 1. Design Principles

1. **UUIDs as primary keys** — All primary keys are `str` storing UUID4 strings. This is the correct implementation for SQLite TEXT columns. Python-side typing uses `str` with a UUID validator; no Python `uuid.UUID` type is used in the model fields.
2. **ISO-8601 timestamps stored as TEXT** — SQLite has no native datetime type. Timestamps are stored as UTC ISO-8601 strings (`YYYY-MM-DDTHH:MM:SS.ffffffZ`) and produced by `datetime.now(timezone.utc).isoformat()` at the application layer.
3. **Flat model parameters on Agent** — All generation options (`temperature`, `top_p`, `top_k`, `repeat_penalty`, `context_length`) are columns on the `agent` table directly. No separate `model_config` table.
4. **Hard deletes only** — No `is_deleted` / `deleted_at` columns on any table. Phase 1 has no sync requirement. Hard delete is sufficient.
5. **Indexes on foreign keys and sort columns** — All FK columns and timestamp columns used in ordering queries are explicitly indexed.
6. **Schema initialisation via `create_all()`** — `SQLModel.metadata.create_all(engine)` is called in the FastAPI lifespan on startup. No Alembic until Phase 2.

---

## 2. Table Definitions

### 2.1 `agent` — Persona definitions

An agent is a named persona. It stores the system prompt and all model parameters as flat columns. There is no separate model config table.

```python
# backend/app/models/agent.py

from __future__ import annotations

import uuid
from datetime import datetime, timezone

from sqlmodel import Field, Column, SQLModel
from sqlalchemy import Text


def utcnow() -> str:
    return datetime.now(timezone.utc).isoformat()


def new_uuid() -> str:
    return str(uuid.uuid4())


class Agent(SQLModel, table=True):
    __tablename__ = "agent"

    id: str = Field(
        default_factory=new_uuid,
        primary_key=True,
        sa_column=Column(Text, primary_key=True),
        description="UUID4 primary key stored as TEXT.",
    )
    name: str = Field(
        index=True,
        unique=True,
        max_length=128,
        description="Display name for this persona. Unique. Indexed.",
    )
    description: str | None = Field(
        default=None,
        sa_column=Column(Text, nullable=True),
        description="Optional short description shown in the persona picker UI.",
    )
    system_prompt: str = Field(
        sa_column=Column(Text, nullable=False),
        description="The system prompt injected as the first message in every session.",
    )
    model: str = Field(
        max_length=128,
        description="Ollama model name, e.g. 'llama3', 'mistral', 'codellama:13b'.",
    )
    temperature: float = Field(
        default=0.7,
        description="Sampling temperature. Range 0.0–2.0. Default 0.7.",
    )
    top_p: float = Field(
        default=0.95,
        description="Nucleus sampling probability. Default 0.95.",
    )
    top_k: int = Field(
        default=40,
        description="Top-k sampling cutoff. Default 40.",
    )
    repeat_penalty: float = Field(
        default=1.1,
        description="Repetition penalty applied to already-seen tokens. Default 1.1.",
    )
    context_length: int = Field(
        default=4096,
        description="Context window size in tokens (Ollama num_ctx). Default 4096.",
    )
    avatar_url: str | None = Field(
        default=None,
        max_length=512,
        description="Optional URL or data URI for the agent avatar displayed in the chat UI.",
    )
    created_at: str = Field(
        default_factory=utcnow,
        description="UTC ISO-8601 creation timestamp.",
    )
    updated_at: str = Field(
        default_factory=utcnow,
        description="UTC ISO-8601 last-updated timestamp. Updated on every write.",
    )
```

**Notes**:
- `name` carries a unique constraint and is indexed; it is the natural lookup key for agents in the UI.
- All generation parameters (`temperature`, `top_p`, `top_k`, `repeat_penalty`, `context_length`) are flat columns. No JSON blob, no separate table.
- `avatar_url` accepts any URL or a `data:image/...` data URI for fully offline use.

---

### 2.2 `session` — Conversation threads

A session represents a persistent, resumable conversation tied to one agent. It snapshots the agent name and model at creation time so that the session remains readable even if the agent is later renamed or deleted.

```python
# backend/app/models/session.py

from __future__ import annotations

from sqlmodel import Field, Column, SQLModel
from sqlalchemy import Text, ForeignKey

from .agent import new_uuid, utcnow


class Session(SQLModel, table=True):
    __tablename__ = "session"

    id: str = Field(
        default_factory=new_uuid,
        primary_key=True,
        sa_column=Column(Text, primary_key=True),
        description="UUID4 primary key stored as TEXT.",
    )
    agent_id: str = Field(
        sa_column=Column(Text, ForeignKey("agent.id"), nullable=False, index=True),
        description="FK to agent. Indexed. Hard delete of agent is blocked if active sessions exist.",
    )
    agent_name: str = Field(
        max_length=128,
        description=(
            "Snapshot of agent.name at session creation. "
            "Preserved if agent is later renamed or deleted."
        ),
    )
    agent_model: str = Field(
        max_length=128,
        description=(
            "Snapshot of agent.model at session creation. "
            "Preserved if agent is later reconfigured."
        ),
    )
    title: str | None = Field(
        default=None,
        max_length=256,
        description=(
            "User-editable session title. Auto-populated from the first user message "
            "via a /api/generate summarization call if left blank."
        ),
    )
    created_at: str = Field(
        default_factory=utcnow,
        description="UTC ISO-8601 creation timestamp.",
    )
    updated_at: str = Field(
        default_factory=utcnow,
        index=True,
        description="Updated whenever a new message is appended. Indexed. Used for 'recent sessions' ordering.",
    )
```

**Notes**:
- `agent_name` and `agent_model` are denormalised snapshots. They allow the session list UI to show which agent and model were in use without joining `agent` and without breaking if the agent is deleted.
- `updated_at` is indexed because the primary session-list query is `ORDER BY updated_at DESC`.
- Phase 2 extension slot: nullable `user_id` FK.

---

### 2.3 `message` — Individual messages

Every user input and assistant response is a row in `message`. The `role` column uses the Ollama/OpenAI convention (`system`, `user`, `assistant`). `agent_id` is nullable — user and system messages are not owned by an agent. `model_id` records which Ollama model produced an assistant response.

```python
# backend/app/models/message.py

from __future__ import annotations

from typing import Literal

from sqlmodel import Field, Column, SQLModel
from sqlalchemy import Text, ForeignKey, Index

from .agent import new_uuid, utcnow


MessageRole = Literal["system", "user", "assistant"]


class Message(SQLModel, table=True):
    __tablename__ = "message"

    __table_args__ = (
        # Composite index for the primary access pattern:
        # all messages for a session, ordered by position.
        Index("ix_message_session_position", "session_id", "position"),
    )

    id: str = Field(
        default_factory=new_uuid,
        primary_key=True,
        sa_column=Column(Text, primary_key=True),
        description="UUID4 primary key stored as TEXT.",
    )
    session_id: str = Field(
        sa_column=Column(Text, ForeignKey("session.id"), nullable=False, index=True),
        description="FK to session. Never null — a message always belongs to a session.",
    )
    agent_id: str | None = Field(
        default=None,
        sa_column=Column(Text, ForeignKey("agent.id"), nullable=True),
        description=(
            "FK to agent. Set for 'assistant' role messages only. "
            "Null for 'user' and 'system' messages."
        ),
    )
    role: str = Field(
        max_length=16,
        description="Message role: 'system', 'user', or 'assistant'.",
    )
    content: str = Field(
        sa_column=Column(Text, nullable=False),
        description="Full message text content.",
    )
    position: int = Field(
        description=(
            "Zero-based ordinal position of this message within its session. "
            "Determines the order in which messages are fed to Ollama. "
            "Assigned by the application layer; do not rely on rowid ordering."
        ),
    )
    model_id: str | None = Field(
        default=None,
        max_length=128,
        description=(
            "Ollama model identifier used to produce this response. "
            "Null for user and system messages."
        ),
    )
    token_count: int | None = Field(
        default=None,
        description=(
            "Token count from the Ollama eval_count field in the done chunk. "
            "Null until the streaming response completes. Used for context window management."
        ),
    )
    created_at: str = Field(
        default_factory=utcnow,
        description="UTC ISO-8601 creation timestamp.",
    )
```

**Context window management**: When building the messages list for an Ollama call, the engine reads messages ordered by `position ASC` and trims from the oldest (excluding the system prompt) if the sum of `token_count` values exceeds `context_length`. `token_count` is backfilled when the streaming `done` chunk arrives.

---

## 3. Entity-Relationship Summary

```
agent (1) ──────< session (N)    [agent_id FK; agent_name + agent_model snapshots on session]
session (1) ────< message (N)    [session_id FK]
agent   (1) ────< message (N)    [agent_id FK; nullable — only assistant messages]
```

3 tables. No `model_config`. No `session_agent`.

---

## 4. Schema Initialisation

Phase 1 uses `SQLModel.metadata.create_all(engine)` called in the FastAPI lifespan on application startup. No Alembic.

```python
# backend/app/db/engine.py

from sqlmodel import SQLModel
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker
from sqlmodel.ext.asyncio.session import AsyncSession
from app.config import settings

engine = create_async_engine(
    settings.database_url,  # e.g. "sqlite+aiosqlite:///./app.db"
    echo=False,
    connect_args={"check_same_thread": False},
)

AsyncSessionLocal = async_sessionmaker(
    engine,
    class_=AsyncSession,
    expire_on_commit=False,
)


async def init_db() -> None:
    """Called once at startup. Creates all tables if they do not exist."""
    # Import all models to register their metadata before create_all
    import app.models.agent    # noqa: F401
    import app.models.session  # noqa: F401
    import app.models.message  # noqa: F401

    async with engine.begin() as conn:
        await conn.run_sync(SQLModel.metadata.create_all)
```

```python
# backend/app/main.py (lifespan excerpt)

from contextlib import asynccontextmanager
from fastapi import FastAPI
from app.db.engine import init_db

@asynccontextmanager
async def lifespan(app: FastAPI):
    await init_db()
    yield

app = FastAPI(lifespan=lifespan)
```

**When `TESTING` is set**: the `DATABASE_URL` resolves to `sqlite+aiosqlite:///:memory:` so each test run starts with a fresh, isolated in-memory database.

---

## 5. Database File Location

```
backend/
  app.db          # Development SQLite file (gitignored)
```

The DB path is configurable via `DATABASE_URL` (no prefix). Default: `sqlite+aiosqlite:///./app.db`.

---

## 6. Async Driver

SQLite is accessed via the `aiosqlite` async driver to keep the entire FastAPI request path non-blocking.

```python
# backend/app/db/session.py

from collections.abc import AsyncGenerator
from sqlmodel.ext.asyncio.session import AsyncSession
from app.db.engine import AsyncSessionLocal


async def get_db() -> AsyncGenerator[AsyncSession, None]:
    async with AsyncSessionLocal() as session:
        yield session
```

---

## 7. Index Summary

| Table | Column(s) | Type | Query served |
|---|---|---|---|
| `agent` | `name` | Unique B-tree | Lookup / uniqueness enforcement on agent name |
| `session` | `agent_id` | B-tree | List sessions for a given agent |
| `session` | `updated_at` | B-tree | Recent sessions list (ORDER BY updated_at DESC) |
| `message` | `session_id` | B-tree | All messages for a session |
| `message` | `(session_id, position)` | Composite B-tree | Ordered messages for a session (primary access pattern) |

---

## 8. Dependencies

Add to `backend/requirements.txt` (or `pyproject.toml`):

```
sqlmodel>=0.0.19
sqlalchemy>=2.0.0
aiosqlite>=0.20.0
```

Alembic is **not** a Phase 1 dependency.

---

## 9. Phase 2 Extension Points

| Topic | Phase 1 decision | Phase 2 path |
|---|---|---|
| Schema migrations | `create_all()` on startup | Introduce Alembic; generate initial migration from current schema |
| Multi-user | Single implicit user, no `user_id` FK | Add `user` table; add nullable `user_id` FK to `Agent` and `Session` |
| Cloud sync | Not applicable | Add nullable `synced_at` on `Session`; adopt Alembic for migration |
| Soft deletes | Hard deletes only | Add `is_deleted` / `deleted_at` when sync requires tombstone records |
| Model config presets | Flat columns on `Agent` | Add `model_config` table; migrate parameters |
| Multi-agent sessions | Single agent per session | Add `session_agent` join table |
| Message attachments | Text only | Add `attachment` table with FK to `message` |
| Full-text search | Not implemented | Add SQLite FTS5 virtual table over `message.content` |
