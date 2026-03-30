# AI Orchestration Platform — Product Brief

## Vision
A local-first AI agent orchestration platform that lets developers run, configure, and coordinate multiple AI agents entirely on their own hardware. Premium tier unlocks cloud-hosted VMs and cross-device sync.

## Problem
Developers want to experiment with multi-agent AI workflows (chains, loops, tool-using agents) without sending data to third-party APIs or paying per-token. Existing tools either require cloud connectivity or lack a clean UI for managing agent personas, model configs, and session history.

## Product Tiers

### Free Tier (Local Only)
- Run agents via Ollama (local LLMs: llama3, mistral, codellama, etc.)
- Create and manage agent personas (system prompts, model assignment, temperature)
- Real-time streaming chat interface with WebSocket
- Session history stored in local SQLite
- Multiple concurrent agent sessions
- Export sessions as JSON/Markdown

### Premium Tier (Cloud/VM)
- Cloud-hosted VM for agents (always-on, no local GPU required)
- Session sync across devices (web browser, mobile)
- Shared team workspaces
- Remote Ollama or hosted model endpoints
- Billing via Stripe (usage-based)
- SSO / OAuth login (GitHub, Google)

## Core Concepts

### Agent
An agent is a named persona with:
- A system prompt (defines behavior)
- A model assignment (which Ollama model to use)
- Parameters (temperature, context length, top_p)
- A session history

### Session
A conversation thread between a user and one or more agents. Sessions are persistent, resumable, and exportable.

### Orchestration
Users can chain agents: output of agent A becomes input to agent B. Simple pipeline graphs in Phase 1; DAG support in Phase 2.

## Tech Stack
- **Backend**: Python 3.12, FastAPI, SQLite (via SQLModel/SQLAlchemy), Ollama HTTP API
- **Frontend**: React 18, TypeScript, Vite, TailwindCSS, shadcn/ui
- **Streaming**: WebSocket (FastAPI native)
- **Testing**: pytest + httpx (backend), Playwright (E2E), Vitest (frontend)
- **Dev tooling**: Docker Compose, Make, pre-commit, GitHub Actions

## Phase 1 Success Criteria
- `make dev` starts the full stack (backend + frontend + Ollama)
- User can create an agent persona, start a chat session, receive streamed responses
- Session history persists across page reloads
- All CI tests green

## Phase 2 Success Criteria
- User can log in via GitHub OAuth
- Session syncs across two browser windows
- Stripe webhook handled (subscription created/cancelled)

## Non-Goals (Phase 1)
- Multi-user / auth (Phase 2)
- Mobile app
- Plugin marketplace
- Fine-tuning
