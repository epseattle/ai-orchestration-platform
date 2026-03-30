# ADR-001: Technology Stack Selection

**Status**: Accepted (Phase 0)
**Date**: Phase 0
**Deciders**: Architect (Level 2 authority)

---

## Context

We need to select the full technology stack for the AI Orchestration Platform before Phase 1 implementation begins. The platform is local-first with a Phase 2 cloud upgrade path. Primary users are developers comfortable with CLI tools.

## Decision

### Backend: Python 3.12 + FastAPI + SQLModel + aiosqlite

**Rationale**:
- FastAPI is the de-facto standard for Python async APIs; excellent WebSocket support, auto OpenAPI docs
- SQLModel combines SQLAlchemy's power with Pydantic validation — single model class serves as both DB table and API schema, reducing boilerplate
- aiosqlite for async SQLite I/O (non-blocking even under concurrent WebSocket connections)
- Python 3.12 for performance improvements and better type checking

**Alternatives considered**:
- Django + DRF: heavier, sync-first, overkill for this scope
- Node/Express: team is Python-first per PROJECT.md
- Tortoise ORM: less mature, smaller community than SQLModel

### Frontend: React 18 + TypeScript + Vite + TailwindCSS + shadcn/ui

**Rationale**:
- React 18 concurrent features useful for streaming UI updates
- TypeScript for type safety, especially important for generated API client
- Vite: fastest HMR, native ESM, best DX for local dev
- TailwindCSS: utility-first, no CSS module complexity, excellent with shadcn
- shadcn/ui: copy-paste components (not a package dep), fully customizable, accessible, works with Radix UI primitives

**Alternatives considered**:
- Next.js: SSR not needed for this SPA; adds complexity without benefit
- Vue: smaller ecosystem for component libraries
- MUI/Chakra: heavier, more opinionated than shadcn

### Local LLM: Ollama

**Rationale**:
- De-facto standard for local model serving
- Simple REST API (`/api/chat`, `/api/generate`) with streaming support
- Supports all major open models (llama3, mistral, codellama, phi-3)
- Available as Docker image; easy to include in Docker Compose

**Alternatives considered**:
- llama.cpp direct: lower-level, more complexity, Ollama wraps it better
- LocalAI: less popular, fewer supported models
- LM Studio: GUI-only, no API mode suitable for CI

### Testing: pytest + httpx + Vitest + Playwright

**Rationale**:
- pytest: Python standard, excellent async support with pytest-asyncio
- httpx: async HTTP client, also the recommended FastAPI test client
- Vitest: native ESM, runs in Vite context, fast, compatible with Jest API
- Playwright: cross-browser E2E, excellent TypeScript support, CI-friendly

### Containerization: Docker Compose (Phase 1)

**Rationale**:
- Single `make dev` command starts everything
- Ollama, backend, and frontend as separate services
- Volume mounts for hot reload in development
- Platform-agnostic (macOS, Linux, Windows WSL2)

## Consequences

**Positive**:
- Fast iteration velocity with hot reload on both frontend and backend
- Single language (Python) for backend reduces context switching
- shadcn/ui provides production-quality components out of the box

**Negative**:
- SQLite has concurrency limitations under heavy write load (acceptable for Phase 1 local use)
- Ollama must be running for any LLM functionality (clearly documented in README)
- Docker required for `make dev` (trade-off for reproducibility)

## Review

This ADR requires human approval before Phase 1 begins. No Level 3 questions identified — stack selection falls within Architect's Level 2 authority.
