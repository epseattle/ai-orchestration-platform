# STATE.md — Architect Running State

**Last updated**: Phase 0 complete — cross-agent review done — awaiting human approval
**Current phase**: Phase 0 — Architecture (all agents agreed, gate pending)
**Architect**: Claude (Sonnet 4.6)

---

## Phase Status

| Phase | Status | Gate |
|---|---|---|
| Phase 0 — Architecture | ✅ Complete (cross-review done) | **Awaiting human approval** |
| Phase 1 — Core Local App | ⏳ Blocked on Phase 0 gate | — |
| Phase 2 — Premium Features | ⏳ Blocked on Phase 1 gate | — |

---

## Final Artifact Inventory

All documents are internally consistent. Every agent has reviewed all other agents' work and updated their own documents to match the agreed ARCHITECTURE.md.

| File | Owner | Version | Status |
|---|---|---|---|
| `ARCHITECTURE.md` | Architect | v1.0 (post cross-review) | ✅ Source of truth |
| `ADR/001-stack.md` | Architect | v1.0 | ✅ Final |
| `ADR/002-data-model.md` | Architect | v1.1 (post cross-review) | ✅ Final |
| `ADR/003-streaming.md` | Architect | v1.1 (post cross-review) | ✅ Final |
| `README.md` | DevOps | v2 | ✅ Final |
| `docs/backend-spike.md` | Backend Lead | v2 (post cross-review) | ✅ Final |
| `docs/sqlite-schema.md` | Backend Lead | v2 (post cross-review) | ✅ Final |
| `docs/api-contract-feedback.md` | Frontend Lead | v2 (post cross-review) | ✅ Final |
| `docs/ui-wireframe.md` | Frontend Lead | v2 (post cross-review) | ✅ Final |
| `docs/monorepo-layout.md` | DevOps | v2 (post cross-review) | ✅ Final |
| `docs/local-dev-stack.md` | DevOps | v2 (post cross-review) | ✅ Final |
| `docs/testing-strategy.md` | QA Agent | v2 (post cross-review) | ✅ Final |

Cross-review scratch files (for reference, not canonical):
`docs/review-backend-lead.md`, `docs/review-frontend-lead.md`, `docs/review-devops.md`, `docs/review-qa.md`

---

## Key Decisions (all Architect Level 2, cross-review agreed)

| Decision | Outcome |
|---|---|
| WebSocket URL | `/ws/sessions/{session_id}` |
| WS event names | `stream_start / stream_token / stream_end / stream_error / session_updated / ping` |
| Message send model | REST-send (`POST /sessions/{id}/messages`), WS-receive (streaming only) |
| Data model | 3 tables: Agent, Session, Message. No model_config. No session_agent. |
| Deletes | Hard deletes in Phase 1 |
| Migrations | `create_all()` on startup. No Alembic until Phase 2. |
| Env vars | No prefix (`DATABASE_URL`, `OLLAMA_BASE_URL`, etc.) |
| Agent update | `PATCH /agents/{id}` (not PUT) |
| Adapter location | `app/services/ollama.py` |
| WS router file | `routers/ws.py` |
| Test structure | `tests/unit/`, `tests/integration/`, `frontend/e2e/` |
| CI | 4 parallel on push; integration + E2E + coverage on PR-to-main only |

---

## Open Questions for Human (Level 3 — product decisions)

1. **Agent chaining in Phase 1?** ARCHITECTURE.md defers to Phase 2 (single-agent sessions only). PROJECT.md mentions "simple pipeline graphs in Phase 1." Please confirm Phase 1 scope.
2. **Default Ollama model?** Using `llama3`. Confirm or specify alternate.
3. **shadcn/ui design?** Default gray scheme assumed. Any specific palette?

---

## Notes for Phase 1 Agent Spawns

- All agents must read: `ARCHITECTURE.md`, `AGENTS.md`, `STATE.md`
- Phase 1 spawn order: DevOps D1 first → Backend Lead D1 → Frontend Lead D1 → QA continuous
- ARCHITECTURE.md v1.0 is the contract. No agent may deviate without a new ADR.
- The `docs/review-*.md` files are scratch — ignore them in Phase 1 spawns
