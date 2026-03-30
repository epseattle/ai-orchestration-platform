# AGENTS.md — Agent Roles, Rules of Engagement, Work Order Format

## Agent Roster

| Agent | Role | Reports To |
|---|---|---|
| **Architect** | Lead coordinator, system design, PR gatekeeper, ADR owner | Human |
| **Backend Lead** | FastAPI, agent engine, Ollama integration, SQLite schema | Architect |
| **Frontend Lead** | React UI, chat view, persona panel, WebSocket streaming | Architect |
| **DevOps Agent** | Docker, GitHub Actions, CI/CD, Makefile, Phase 2 infra | Architect |
| **QA Agent** | pytest, Playwright E2E, test strategy, CI gates, bug reports | Architect |

---

## Escalation Rules

| Level | Who decides | Examples |
|---|---|---|
| 1 | Agent autonomously | Library choice, internal code structure, test details |
| 2 | Architect autonomously (logs decision in ADR) | API contract changes, pattern selection within stack |
| 3 | Escalate to human (blocks progress) | Product behavior, vendor selection, security architecture, anything invalidating prior approved work |

Agents MUST write `BLOCKER: [description]` to stdout and stop if they hit a Level 3 issue.

---

## Work Order Format

All work orders follow this format when spawned:

```
You are the [Role] for this project.
Read: ARCHITECTURE.md, AGENTS.md, STATE.md
Work Order: [Phase]-[Role]-[Deliverable N]
Task: [precise description]
Inputs: [specific files to read]
Outputs: [files to produce, branch name: phase1/backend/deliverable-name]
Done signal: commit all output files, write summary to stdout
Blocker signal: write "BLOCKER: [description]" to stdout and stop
```

---

## Phase Structure

### Phase 0 — Architecture (all agents in parallel)
**Gate**: Human approves consolidated architecture package before Phase 1 begins.

| Agent | Deliverables |
|---|---|
| Architect | `ARCHITECTURE.md`, `STATE.md`, API contract draft, `ADR/001-stack.md`, `ADR/002-data-model.md` |
| Backend Lead | `docs/backend-spike.md` (Ollama streaming spike), `docs/sqlite-schema.md` |
| Frontend Lead | `docs/ui-wireframe.md`, `docs/api-contract-feedback.md` |
| DevOps Agent | `docs/monorepo-layout.md`, `README.md`, `docs/local-dev-stack.md` |
| QA Agent | `docs/testing-strategy.md` |

### Phase 1 — Core Local App (dependency-ordered)
**Gate**: Single PR bundle, all tests green, human review required.

1. **DevOps Agent** (unblocks everyone):
   - D1: `docker-compose.yml`, `Makefile`, `.github/workflows/ci.yml`, `.pre-commit-config.yaml`

2. **Backend Lead** (after DevOps D1):
   - D1: FastAPI scaffold + project layout
   - D2: SQLite models (Agent, Session, Message)
   - D3: Ollama adapter with streaming
   - D4: Agent engine (session management, context building)
   - D5: REST + WebSocket API
   - D6: pytest test suite

3. **Frontend Lead** (after Backend D1):
   - D1: React + Vite scaffold
   - D2: API client (typed, generated from OpenAPI)
   - D3: WebSocket client
   - D4: Chat UI with streaming
   - D5: Persona management panel
   - D6: Model config UI
   - D7: Session history sidebar
   - D8: Vitest unit tests

4. **QA Agent** (continuous):
   - Integration tests after each Backend deliverable
   - E2E after Frontend D4
   - Phase 1 completion report

### Phase 2 — Premium Cloud Features (after human approval)
1. Architect: Phase 2 ADRs (auth, sync, billing)
2. DevOps + Backend Lead in parallel
3. Frontend Lead after Backend auth endpoints
4. QA Agent after each vertical (auth / sync / billing)

---

## Critical Files

| File | Owner | Purpose |
|---|---|---|
| `PROJECT.md` | Human | Product brief, scope |
| `AGENTS.md` | Architect | This file |
| `ARCHITECTURE.md` | Architect | System design source of truth |
| `STATE.md` | Architect | Running state passed to each agent spawn |
| `ADR/` | Architect | Architecture Decision Records |
| `docs/` | All agents | Phase 0 deliverable documents |
| `.github/workflows/ci.yml` | DevOps | CI gate for all PRs |

---

## PR Conventions
- Branch naming: `phase{N}/{role}/{deliverable-slug}`
- PR title: `[phase{N}/{role}] deliverable description`
- All PRs require green CI before Architect review
- Architect merges to `main` after human approval
