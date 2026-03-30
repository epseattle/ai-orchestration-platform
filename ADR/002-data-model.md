# ADR-002: Data Model Design

**Status**: Revised after cross-agent review (v1.1)
**Date**: Phase 0, cross-review round
**Deciders**: Architect (Level 2 authority)

---

## Context

The Backend Lead's Phase 0 spike proposed a richer 5-table schema (added `model_config` and `session_agent` tables, soft deletes, Alembic). The cross-agent review identified this as contradicting the original ADR. All agents reviewed the conflict; Backend Lead and Frontend Lead both agreed the simpler schema is correct for Phase 1.

## Decision

**3-table schema. Hard deletes. `create_all()` on startup.**

```
Agent, Session, Message
```

See ARCHITECTURE.md for the full field list.

### Rejected additions (deferred to Phase 2)

| Proposal | Reason deferred |
|---|---|
| `model_config` separate table | Adds complexity + a join for every agent read; Phase 1 has one user, no reuse benefit |
| `session_agent` join table | Phase 1 is single-agent-per-session; multi-agent is explicitly Phase 2 |
| Soft deletes (`is_deleted`/`deleted_at`) | No sync requirement in Phase 1; adds read complexity everywhere |
| Alembic | No schema evolution in Phase 1; `create_all()` is sufficient |

### Accepted additions from cross-review

The following fields were added to the model (beyond the original ADR) based on cross-review agreement:

**Agent**: added `description`, `top_p`, `top_k`, `repeat_penalty`, `avatar_url`
**Session**: added `agent_name` + `agent_model` snapshot fields (denormalized: preserves display info if agent is later deleted or renamed)
**Message**: added `position` (ordinal for context ordering), `model_id` (which Ollama model produced this token), nullable `agent_id`

### UUID storage

PKs are `str` storing UUID4 strings — correct implementation for SQLite TEXT columns. Python-side typing can use `str` with a UUID validator.

## Consequences

**Positive**: Simple schema, fast queries, no joins for common operations (list sessions, get messages)

**Negative**: Agent deletion loses model/name from session display (mitigated by snapshot fields); no concurrent-user support until Phase 2

## Phase 2 migration path

When Phase 2 begins: introduce Alembic, add `user_id` FK (nullable→required), add `model_config` table, add `session_agent` join table, add `is_deleted` columns.
