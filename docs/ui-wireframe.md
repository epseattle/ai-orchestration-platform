# UI Wireframe — AI Orchestration Platform
**Document**: Phase 0 / Frontend Lead / D1
**Date**: 2026-03-30
**Stack**: React 18, TypeScript, Vite, TailwindCSS, shadcn/ui

---

## Table of Contents

1. [Design Principles](#1-design-principles)
2. [Main Layout](#2-main-layout)
3. [Session History Sidebar](#3-session-history-sidebar)
4. [Chat View](#4-chat-view)
5. [Persona Management Panel](#5-persona-management-panel)
6. [Model Browser Panel](#6-model-browser-panel)
7. [Component Inventory](#7-component-inventory)
8. [Routing Structure](#8-routing-structure)
9. [Responsive Behavior Notes](#9-responsive-behavior-notes)

---

## 1. Design Principles

- **Local-first feel**: No login prompts, no cloud indicators in Phase 1. The UI should feel like a native desktop tool.
- **Sidebar-driven navigation**: Left sidebar for session history; right or slide-over panel for settings/config.
- **Streaming-first chat**: The chat view is the primary surface. All other panels are secondary.
- **Progressive disclosure**: Advanced model parameters (top_p, context length) are collapsed by default; expand on demand.
- **shadcn/ui conventions**: Use `Sheet` for slide-over panels, `Dialog` for confirmations, `Tooltip` for icon-only buttons, `Skeleton` for loading states.

---

## 2. Main Layout

The application uses a persistent three-zone layout. The left sidebar and top header are always visible; the main content area swaps based on the active route/panel.

```
+------------------------------------------------------------------+
|  HEADER (h-14, border-b)                                         |
|  [=] AI Orchestration    [Agents]  [Models]       [?] [Settings] |
+------------------+-----------------------------------------------+
|                  |                                               |
|  SESSION SIDEBAR |  MAIN CONTENT AREA                           |
|  (w-64, flex-    |  (flex-1, overflow-y-auto)                   |
|   shrink-0)      |                                               |
|                  |  Renders one of:                              |
|  [see §3]        |   - Chat View (§4)                           |
|                  |   - Persona Management Panel (§5)            |
|                  |   - Model Config Panel (§6)                  |
|                  |   - Empty / Welcome screen                   |
|                  |                                               |
+------------------+-----------------------------------------------+
```

### Header Elements (left to right)

```
+------------------------------------------------------------------+
| [≡] AI Orchestration Platform    [Agents] [Models]    [?] [⚙]   |
+------------------------------------------------------------------+
  ^                                  ^              ^
  Sidebar toggle (mobile only)       Nav links      Help / Settings
  + logo wordmark                    (ghost buttons)
```

- The sidebar toggle (`≡`) is hidden on `lg:` and above; visible on smaller viewports.
- `[Agents]` navigates to Persona Management Panel (`/agents`).
- `[Models]` navigates to Model Config Panel (`/models`).
- `[?]` opens a `Dialog` with keyboard shortcuts and version info.
- `[⚙]` reserved for Phase 2 account/settings (grayed out in Phase 1 with a tooltip "Available in Phase 2").

### Layout Component Tree

```
<AppShell>
  <Header />
  <div class="flex flex-1 overflow-hidden">
    <SessionSidebar />          // §3
    <main class="flex-1 ...">
      <Outlet />                // React Router outlet
    </main>
  </div>
</AppShell>
```

---

## 3. Session History Sidebar

Located on the left, always visible on `lg:` screens. On smaller screens it overlays as a `Sheet` component.

```
+------------------+
| Sessions      [+]|  <-- "New Session" button (icon + label)
+------------------+
| [Search sessions]|  <-- Input, placeholder text, magnifier icon
+------------------+
|                  |
|  TODAY           |  <-- Date group header (text-xs, muted)
|  +------------+  |
|  | [●] Llama3 |  |  <-- Active session (highlighted bg)
|  | My research|  |
|  | 2 min ago  |  |
|  +------------+  |
|  +------------+  |
|  | [ ] Mistra |  |
|  | Code review|  |
|  | 1 hr ago   |  |
|  +------------+  |
|                  |
|  YESTERDAY       |
|  +------------+  |
|  | [ ] Llama3 |  |
|  | Brainstorm |  |
|  | Yesterday  |  |
|  +------------+  |
|  +------------+  |
|  | [ ] Codell.|  |
|  | Refactor   |  |
|  | Yesterday  |  |
|  +------------+  |
|                  |
|  OLDER           |
|  [ Load more ]   |  <-- Lazy-load trigger (IntersectionObserver)
|                  |
+------------------+
| [Export] [Prune] |  <-- Footer actions (text-xs buttons)
+------------------+
```

### Session Item Detail

Each session card in the sidebar:

```
+------------------------------------------+
| [AgentIcon]  Session Title          [···] |
|              Agent Name · Model           |
|              Relative timestamp           |
+------------------------------------------+
```

- `[AgentIcon]` — first character of agent name in a colored circle (color seeded from agent id).
- `Session Title` — first user message truncated to 40 chars; falls back to "New Session" if no messages yet.
- `[···]` — `DropdownMenu` with actions: Rename, Export (JSON), Export (Markdown), Delete.
- Active session has `bg-accent` background.
- Hover state reveals `[···]` menu button (hidden otherwise to reduce clutter).

### New Session Flow

Clicking `[+]` opens a small inline form at the top of the list:

```
+------------------+
| Sessions      [+]|
+------------------+
| Select agent:    |
| [Agent dropdown] |  <-- Combobox listing all agents
| [Start Session]  |
| [Cancel]         |
+------------------+
```

After selection, a new session is created via `POST /sessions`, and the router navigates to `/sessions/:id`.

---

## 4. Chat View

The primary view, mounted at `/sessions/:id`.

```
+-----------------------------------------------+
|  CHAT HEADER (sticky, border-b, h-14)          |
|  [←]  Llama3-Researcher    mistral:latest  [⚙] |
|        "Researcher persona"                     |
+-----------------------------------------------+
|                                               |
|  MESSAGE LIST (flex-col, overflow-y-auto,     |
|  flex-1, padding px-4 py-6)                   |
|                                               |
|   +---------------------------------------+   |
|   | [U]  You                  10:32 AM    |   |  <-- User bubble (right-aligned)
|   |      What is the capital of France?   |   |
|   +---------------------------------------+   |
|                                               |
|   +---------------------------------------+   |
|   | [A]  Llama3-Researcher    10:32 AM    |   |  <-- Agent bubble (left-aligned)
|   |      The capital of France is Paris.  |   |
|   |      It has been the country's...     |   |
|   +---------------------------------------+   |
|                                               |
|   +---------------------------------------+   |
|   | [A]  Llama3-Researcher    10:33 AM    |   |  <-- Streaming message
|   |      Let me now describe the history  |   |
|   |      of Paris in more detail. The     |   |
|   |      city dates back to...            |   |
|   |      [▌]                              |   |  <-- Blinking cursor (streaming)
|   +---------------------------------------+   |
|                                               |
+-----------------------------------------------+
|  STREAMING INDICATOR (shown when streaming)   |
|  [●●●] Llama3-Researcher is responding...     |
+-----------------------------------------------+
|  INPUT AREA (sticky bottom, border-t, p-4)    |
|                                               |
|  +------------------------------------------+ |
|  | Type a message...                    [↑] | |  <-- Textarea + Send button
|  |                                          | |
|  +------------------------------------------+ |
|  [📎 Attach]  [/Commands]       [Shift+↵ wrap]|
|                                               |
+-----------------------------------------------+
```

### Chat Header Detail

```
+-----------------------------------------------+
| [←]  [AgentAvatar]  Agent Name                |
|                     Model ID     [Edit Persona]|
+-----------------------------------------------+
```

- `[←]` navigates back (or collapses to sidebar on mobile).
- `[AgentAvatar]` — colored circle with initial, same as sidebar.
- `[Edit Persona]` — icon button (`⚙`) that opens the Persona Management panel as a `Sheet` slide-over, pre-populated with this agent's data.

### Message Bubble Anatomy

```
User message (right-aligned):
                  +-----------------------------+
                  |  You              10:32 AM  |
                  |                             |
                  |  What is the capital of     |
                  |  France?                    |
                  +-----------------------------+

Agent message (left-aligned):
+-----------------------------+
|  [A]  Llama3-Researcher     |
|       10:32 AM              |
|                             |
|  The capital of France is   |
|  Paris. It has been the     |
|  country's capital since... |
|                  [Copy] [↩] |
+-----------------------------+
```

- User messages: `bg-primary text-primary-foreground`, aligned right.
- Agent messages: `bg-muted`, aligned left, include agent avatar.
- `[Copy]` copies message content to clipboard (appears on hover).
- `[↩]` regenerates the response via `POST /sessions/{id}/messages/{msg_id}/regenerate`. This does not create a duplicate user message — the backend replays the preceding user prompt internally.
- Markdown rendering in agent messages: use `react-markdown` with `remark-gfm`. Code blocks get syntax highlighting via `highlight.js` or `shiki`.

### Streaming Indicator

Shown between the last agent message and the input bar while a WebSocket stream is active:

```
+-----------------------------------------------+
|  [●] [●] [●]  Llama3-Researcher is typing...  |
+-----------------------------------------------+
```

Three animated dots (`animate-bounce` with staggered delays). Hidden when no stream is active.

### Input Area Detail

```
+------------------------------------------------+
|                                                |
|  +--------------------------------------------+|
|  | [Textarea - auto-resize, max-h-40]         ||
|  | placeholder: "Message Llama3-Researcher…" ||
|  |                              [Send ↑]      ||
|  +--------------------------------------------+|
|                                                |
|  [Ctrl+K Commands]                [Shift+↵ new line]
|                                                |
+------------------------------------------------+
```

- Textarea auto-resizes up to `max-h-40` (about 5 lines), then scrolls.
- `Enter` submits; `Shift+Enter` inserts newline.
- Send button disabled (and grayed) while streaming is active.
- `[Ctrl+K Commands]` opens a `CommandDialog` (shadcn/ui) for slash commands (Phase 2 extension point).

### Empty / Welcome State

When no session is selected (route `/`):

```
+-----------------------------------------------+
|                                               |
|                                               |
|         [Large Agent Icon]                    |
|                                               |
|     AI Orchestration Platform                 |
|     Local. Private. Yours.                    |
|                                               |
|     [+ New Session]    [Create Agent]         |
|                                               |
|     No agents yet? Start by creating          |
|     a persona in the Agents panel.            |
|                                               |
+-----------------------------------------------+
```

---

## 5. Persona Management Panel

Route: `/agents`

Full-width panel replacing the main content area. Displays a list of all agent personas plus a creation form.

### Agent List View

```
+-----------------------------------------------+
|  Agent Personas                   [+ New Agent]|
+-----------------------------------------------+
|  [Search agents...]                            |
+-----------------------------------------------+
|                                               |
|  +------------------------------------------+ |
|  | [Avatar] Llama3-Researcher                | |
|  |          mistral:latest  · temp 0.7       | |
|  |          "You are a thorough research..." | |  <-- System prompt preview (1 line)
|  |                         [Edit] [Delete]   | |
|  +------------------------------------------+ |
|                                               |
|  +------------------------------------------+ |
|  | [Avatar] Code-Helper                      | |
|  |          codellama:latest · temp 0.2      | |
|  |          "You are an expert software..."  | |
|  |                         [Edit] [Delete]   | |
|  +------------------------------------------+ |
|                                               |
|  +------------------------------------------+ |
|  | [Avatar] Creative-Writer                  | |
|  |          llama3:latest · temp 0.9         | |
|  |          "You are a creative writing..."  | |
|  |                         [Edit] [Delete]   | |
|  +------------------------------------------+ |
|                                               |
+-----------------------------------------------+
```

- `[Delete]` opens a confirmation `Dialog` ("Delete agent? This cannot be undone. Sessions using this agent will be archived.").
- `[Edit]` opens the Create/Edit form (see below) pre-filled.
- `[+ New Agent]` opens the Create/Edit form in create mode.

### Create / Edit Agent Form

Displayed as a `Sheet` (slide-over from right) over the agent list. Width: `w-[480px]` on desktop, full-width on mobile.

```
+-----------------------------------------------------------+
|  Create Agent                                         [X] |
|-----------------------------------------------------------|
|                                                           |
|  Name *                                                   |
|  +-----------------------------------------------------+  |
|  | Llama3-Researcher                                   |  |
|  +-----------------------------------------------------+  |
|  max 64 chars                                             |
|                                                           |
|  Description                                              |
|  +-----------------------------------------------------+  |
|  | A research assistant focused on thorough...         |  |
|  +-----------------------------------------------------+  |
|  Optional. max 256 chars.                                 |
|                                                           |
|  System Prompt *                                          |
|  +-----------------------------------------------------+  |
|  | You are a thorough research assistant. Always       |  |
|  | cite sources, provide detailed explanations, and   |  |
|  | ask clarifying questions when the request is       |  |
|  | ambiguous.                                         |  |
|  |                                                     |  |
|  |                                                     |  |
|  +-----------------------------------------------------+  |
|  Textarea, min-h-[160px], no max. Markdown supported.     |
|                                                           |
|  Model *                                                  |
|  +-----------------------------------------------------+  |
|  | [mistral:latest                              ▼]     |  |
|  +-----------------------------------------------------+  |
|  Populated from GET /models (live Ollama list)            |
|                                                           |
|  Temperature                                              |
|  0.0 [----●-----------] 2.0          current: 0.7        |
|  Low = deterministic · High = creative                    |
|                                                           |
|  [▼ Advanced Parameters]                                  |
|  (collapsed by default)                                   |
|  +- - - - - - - - - - - - - - - - - - - - - - - - - -+  |
|  | Context Length                                       |  |
|  | [4096        ]  tokens (128 – 131072)               |  |
|  |                                                      |  |
|  | Top P                                                |  |
|  | 0.0 [--------●-----] 1.0          current: 0.9      |  |
|  |                                                      |  |
|  | Top K                                                |  |
|  | [40           ]  (1 – 200)                          |  |
|  |                                                      |  |
|  | Repeat Penalty                                       |  |
|  | [1.1          ]  (1.0 – 2.0)                        |  |
|  +- - - - - - - - - - - - - - - - - - - - - - - - - -+  |
|                                                           |
|  [Cancel]                           [Save Agent]          |
+-----------------------------------------------------------+
```

### Form Validation Rules

| Field | Rule |
|---|---|
| Name | Required, 1–64 chars, unique per user |
| System Prompt | Required, 1–8000 chars |
| Model | Required, must be a value from GET /models |
| Temperature | Float 0.0–2.0, step 0.1 |
| Context Length | Integer 128–131072 |
| Top P | Float 0.0–1.0, step 0.01 |
| Top K | Integer 1–200 |
| Repeat Penalty | Float 1.0–2.0, step 0.01 |

- Validation runs on blur and on submit.
- "Save Agent" button disabled until form is valid and dirty.
- On success: sheet closes, agent list refreshes, success toast displayed.
- On error (e.g., duplicate name): inline error message below the field.

---

## 6. Model Browser Panel

Route: `/models`

Displays all models discovered from the local Ollama instance. Allows setting a system-wide default model, and triggering a refresh.

> **Note — model configuration vs. model browser**: This panel is an Ollama model browser only. It does **not** manage model configuration presets. There is no separate `model_config` table or preset resource in Phase 1. Parameters such as `temperature`, `top_p`, `top_k`, `repeat_penalty`, and `context_length` are direct fields on each `Agent` record and are configured in the Create/Edit Agent form (§5), not here. The `[▼ Advanced Parameters]` collapsible in the agent form is the only place these are set.

```
+-----------------------------------------------+
|  Available Models                  [↻ Refresh] |
|  Connected to Ollama at localhost:11434         |
+-----------------------------------------------+
|                                               |
|  +------------------------------------------+ |
|  |  [●] mistral:latest              7.2 GB  | |
|  |      Mistral 7B · Q4_K_M quantization    | |
|  |      Modified: 2026-03-28                | |
|  |                [Set as Default] [Details]| |
|  +------------------------------------------+ |
|                                               |
|  +------------------------------------------+ |
|  |  [●] llama3:latest               4.7 GB  | |
|  |      Meta LLaMA 3 8B · Q4_0              | |
|  |      Modified: 2026-03-25                | |
|  |      [★ Default]       [Remove Default]  | |
|  +------------------------------------------+ |
|                                               |
|  +------------------------------------------+ |
|  |  [●] codellama:latest            3.8 GB  | |
|  |      CodeLlama 7B · Q4_0                 | |
|  |      Modified: 2026-03-20                | |
|  |                [Set as Default] [Details]| |
|  +------------------------------------------+ |
|                                               |
|  +------------------------------------------+ |
|  |  [○] nomic-embed-text:latest     274 MB  | |
|  |      Nomic Embed Text (embedding model)  | |
|  |      Modified: 2026-03-15                | |
|  |                [Set as Default] [Details]| |
|  +------------------------------------------+ |
|                                               |
+-----------------------------------------------+
|  Ollama status: [● Connected]  v0.1.32         |
|  Models directory: ~/.ollama/models            |
+-----------------------------------------------+
```

### Status Indicators

- `[●]` green dot: model is loaded/available.
- `[○]` gray dot: model exists on disk but is not currently loaded in Ollama memory.
- `[★ Default]` badge: the system-wide default used when creating a new agent if no model is pre-selected.

### Ollama Disconnected State

When the backend cannot reach Ollama:

```
+-----------------------------------------------+
|  Available Models                  [↻ Refresh] |
+-----------------------------------------------+
|                                               |
|  +------------------------------------------+ |
|  |  [!] Cannot connect to Ollama            | |
|  |      Make sure Ollama is running:         | |
|  |      $ ollama serve                       | |
|  |                                           | |
|  |      Expected at: localhost:11434         | |
|  |      [↻ Retry connection]                 | |
|  +------------------------------------------+ |
|                                               |
+-----------------------------------------------+
```

### Model Details Sheet

Clicking `[Details]` opens a `Sheet` with full model metadata from the Ollama `/api/show` response:

```
+-------------------------------------------+
|  mistral:latest                       [X] |
|-------------------------------------------|
|  Model file         mistral-7b-v0.2.Q4... |
|  Parameters         7.2 billion           |
|  Quantization       Q4_K_M                |
|  Format             gguf                  |
|  Family             mistral               |
|  Context length     32768                 |
|  Embedding length   4096                  |
|  Size on disk       7.2 GB                |
|  Modified           2026-03-28 14:22 UTC  |
|-------------------------------------------|
|  License                                  |
|  Apache 2.0 ...                           |
+-------------------------------------------+
```

---

## 7. Component Inventory

The following table maps wireframe elements to shadcn/ui components and custom components.

| UI Element | Component | Notes |
|---|---|---|
| App shell layout | Custom `<AppShell>` | flex, full-height, no scroll on body |
| Sidebar (desktop) | Custom `<SessionSidebar>` | `w-64 shrink-0 border-r` |
| Sidebar (mobile) | `<Sheet side="left">` | shadcn/ui Sheet |
| Session item | Custom `<SessionItem>` | hover reveals actions |
| Session dropdown | `<DropdownMenu>` | shadcn/ui |
| Chat header | Custom `<ChatHeader>` | sticky top |
| Message list | Custom `<MessageList>` | virtual scroll if >200 messages |
| User bubble | Custom `<UserMessage>` | right-aligned |
| Agent bubble | Custom `<AgentMessage>` | left-aligned, markdown |
| Streaming cursor | Custom `<StreamCursor>` | `animate-pulse` span |
| Streaming indicator | Custom `<TypingIndicator>` | three bouncing dots |
| Input textarea | `<Textarea>` (shadcn/ui) | auto-resize via `useAutoResize` hook |
| Send button | `<Button>` | disabled while streaming |
| Agent list | Custom `<AgentList>` | grid or stack |
| Agent card | Custom `<AgentCard>` | |
| Create/Edit form | `<Sheet side="right">` | shadcn/ui Sheet |
| Model selector | `<Select>` (shadcn/ui) | populated from GET /models; binds to `Agent.model` field directly |
| Temperature slider | `<Slider>` (shadcn/ui) | 0.0–2.0; binds to `Agent.temperature` directly |
| Advanced params | `<Collapsible>` (shadcn/ui) | collapsed by default; contains top_p, top_k, repeat_penalty, context_length — all direct agent fields |
| Model list | Custom `<ModelList>` | Ollama model browser only (§6) |
| Model card | Custom `<ModelCard>` | |
| Model details | `<Sheet side="right">` | shadcn/ui Sheet |
| Confirmation dialog | `<AlertDialog>` | shadcn/ui |
| Toast notifications | `<Toaster>` + `useToast` | shadcn/ui |
| Command palette | `<CommandDialog>` | shadcn/ui |
| Skeleton loading | `<Skeleton>` | shadcn/ui |
| Empty states | Custom `<EmptyState>` | icon + heading + CTA |

### Hooks Used by Chat View Components

| Hook | File | Description |
|---|---|---|
| `useChat` | `src/hooks/useChat.ts` | Primary hook for Chat View. Composes WebSocket stream state, message list, send action, streaming indicator, and reconnect logic. |
| `useWebSocket` | `src/hooks/useWebSocket.ts` | Low-level WebSocket connection management and reconnect strategy. |
| `useSession` | `src/hooks/useSession.ts` | Session metadata CRUD via React Query. |
| `useAgent` | `src/hooks/useAgent.ts` | Agent CRUD via React Query. |
| `useAutoResize` | (inline or utility hook) | Textarea auto-resize up to `max-h-40`. |

### Lib Files Backing UI

| File | Description |
|---|---|
| `src/lib/ws.ts` | WebSocket client — low-level connection, reconnect, discriminated union event parsing. Used by `useWebSocket.ts`. Kept separate so protocol logic is not coupled to React. |
| `src/lib/api.ts` | Generated OpenAPI client (`openapi-fetch` wrapper). Used by all React Query hooks. |
| `src/lib/types.ts` | Shared TypeScript types. |
| `src/lib/utils.ts` | Generic utilities (`cn`, `formatDate`, etc.). |

---

## 8. Routing Structure

```
/                          → Welcome / no-session screen
/agents                    → Persona Management Panel (list)
/agents/new                → (redirect: opens Sheet in /agents)
/agents/:agentId/edit      → (redirect: opens Sheet in /agents)
/models                    → Model Config Panel
/sessions/:sessionId       → Chat View for the given session
```

React Router v6 with `<Outlet>` pattern inside `<AppShell>`.

---

## 9. Responsive Behavior Notes

| Breakpoint | Sidebar | Main content |
|---|---|---|
| `< lg` (< 1024px) | Hidden, toggle via `≡` button opens Sheet | Full width |
| `lg` (1024px+) | Always visible, `w-64` | Fills remaining space |

- On mobile, the header shows only the logo and the sidebar toggle.
- Nav links (`[Agents]` / `[Models]`) move into the sidebar footer on mobile.
- The Create/Edit Agent sheet is full-width on mobile.
- Chat input area uses `fixed bottom-0` on mobile to stay above the browser nav bar.
- Minimum supported viewport: 375px wide (iPhone SE).
