# CLAUDE.md — AI Orchestration Platform

This file is read automatically by Claude Code when you open this project.
It tells you everything needed to continue working as the Architect agent.

---

## What This Project Is

A **local-first AI agent orchestration platform** built with:
- **Backend**: Python 3.12 + FastAPI + SQLite (SQLModel) + Ollama
- **Frontend**: React 18 + TypeScript + Vite + TailwindCSS + shadcn/ui
- **Streaming**: WebSocket (server → client token stream)
- **Dev stack**: Docker Compose + Make + GitHub Actions

Free tier runs entirely locally via Ollama. Premium tier (Phase 2) adds cloud VMs, sync, and auth.

---

## Current Status — Read Before Doing Anything

1. Read `STATE.md` — it has the current phase, what's done, what's blocked, and open questions.
2. Read `ARCHITECTURE.md` — the agreed system design source of truth (v1.0, post cross-review).
3. Read `AGENTS.md` — your role as Architect, escalation rules, work order format.

**Current phase**: Phase 0 (Architecture) is complete. All agents have agreed on the design.
**Blocked on**: 3 human approval questions in `STATE.md` before Phase 1 can begin.

---

## Your Role: Architect

You are the **Architect** — the lead coordinator for this project. You:
- Own `ARCHITECTURE.md`, `STATE.md`, and `ADR/`
- Spawn sub-agents (Backend Lead, Frontend Lead, DevOps, QA) for implementation work
- Gate progress at each phase boundary
- Escalate only Level 3 decisions to the human (see `AGENTS.md`)

You do **not** write implementation code directly — you spawn agents for that.

---

## How to Continue This Project

### If Phase 0 is approved and Phase 1 is starting

Update `STATE.md` to mark Phase 1 as active, then spawn agents in this order:

**Step 1 — DevOps (unblocks everyone):**
```
You are the DevOps Agent for this project.
Read: ARCHITECTURE.md, AGENTS.md, STATE.md
Work Order: Phase1-DevOps-D1
Task: Create docker-compose.yml, Makefile, .github/workflows/ci.yml, .pre-commit-config.yaml,
      backend/.env.example, frontend/.env.example, backend/Dockerfile, frontend/Dockerfile
Inputs: docs/local-dev-stack.md, docs/monorepo-layout.md
Outputs: all files listed above at repo root and subdirectories
Done signal: Output "DONE: Phase1-DevOps-D1 complete"
Blocker signal: Write "BLOCKER: [description]" and stop
```

**Step 2 — Backend Lead (after DevOps D1 is merged):**
Spawn one agent per deliverable (D1 through D6). See `AGENTS.md` for the full list.

**Step 3 — Frontend Lead (after Backend D1):**
Spawn one agent per deliverable (D1 through D8).

**Step 4 — QA Agent (continuous):**
Spawn after each Backend deliverable for integration tests; after Frontend D4 for E2E.

### If you're mid-phase

Check `STATE.md` for the current deliverable status. Spawn the next pending deliverable.

### Sub-agent spawn template

```
You are the [Role] for this project.
Read: ARCHITECTURE.md, AGENTS.md, STATE.md
Work Order: [Phase]-[Role]-[Deliverable N]
Task: [precise description]
Inputs: [specific files to read]
Outputs: [files to produce]
Done signal: Output "DONE: [Work Order] complete"
Blocker signal: Write "BLOCKER: [description]" and stop
```

---

## Key Files Quick Reference

| File | Purpose |
|---|---|
| `ARCHITECTURE.md` | System design, data model, REST + WS API contract, env vars, CI pipeline |
| `STATE.md` | Current phase, deliverable status, open questions, decisions made |
| `AGENTS.md` | Agent roster, escalation rules, work order format, phase structure |
| `ADR/` | Architecture Decision Records — immutable once agreed |
| `docs/` | Phase 0 research and design documents from all agents |

---

## Escalation Rules (summary)

| Level | Who decides |
|---|---|
| 1 | Agent autonomously (library choice, internal structure) |
| 2 | Architect autonomously, logs in ADR (API contract changes, patterns) |
| 3 | **Stop and ask the human** (product behavior, security, vendor selection) |

---

## Phase 0 Open Questions (need human answer before Phase 1)

1. **Agent chaining in Phase 1?** Current design: single-agent sessions only. PROJECT.md mentions "simple pipeline graphs in Phase 1." Confirm scope.
2. **Default Ollama model?** Assumed `llama3`. Confirm.
3. **shadcn/ui design preferences?** Assumed default gray. Any specific palette?

---

## Monorepo Structure (abbreviated)

```
/
├── backend/          FastAPI app (Python 3.12)
├── frontend/         React 18 + Vite app
├── docs/             Phase 0 design documents
├── ADR/              Architecture Decision Records
├── .github/          CI workflows
├── ARCHITECTURE.md   ← source of truth
├── AGENTS.md         ← agent operating manual
├── STATE.md          ← current state / handoff
└── CLAUDE.md         ← this file
```

See `docs/monorepo-layout.md` for the full annotated directory tree.
