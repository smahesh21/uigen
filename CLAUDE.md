# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server (Next.js + Turbopack)
npm run build        # Production build
npm run start        # Start production server
npm run lint         # ESLint
npm run test         # Run all tests (Vitest)
npx vitest run <file>  # Run a single test file

npm run setup        # Install deps + generate Prisma client + run migrations
npm run db:reset     # Reset database (destructive)
npx prisma studio    # Open Prisma DB GUI
```

## Environment

Copy `.env` and set:
- `ANTHROPIC_API_KEY` — if empty, the app uses a mock provider that generates static demo components (Counter/Form/Card) without hitting the API
- `JWT_SECRET` — defaults to `"development-secret-key"` if unset

## Architecture

UIGen is an AI-powered React component generator with live preview. Users describe components in chat; Claude generates code that populates a virtual file system, rendered live in a sandboxed iframe.

### Request Flow

1. User sends message → `ChatContext` → POST `/api/chat`
2. API streams back text + tool calls using Vercel AI SDK
3. Tools (`str_replace_editor`, `file_manager`) mutate a `VirtualFileSystem`
4. `FileSystemContext` updates React state from tool call results
5. `PreviewFrame` detects changes, transforms JSX via Babel Standalone, builds an import map with blob URLs for local files and `esm.sh` URLs for npm packages, then renders in an iframe

### Key Abstractions

**`VirtualFileSystem`** (`src/lib/file-system.ts`) — In-memory tree, no disk I/O. Serialized to JSON for DB persistence. Paths normalized (e.g. `/App.jsx`).

**`FileSystemContext`** (`src/lib/contexts/FileSystemContext.tsx`) — Owns VFS state; maps incoming AI tool calls to FS mutations.

**`ChatContext`** (`src/lib/contexts/ChatContext.tsx`) — Wraps `useChat()` from `@ai-sdk/react`, wired to `/api/chat`.

**`/api/chat`** (`src/app/api/chat/route.ts`) — Streaming endpoint. Injects system prompt, attaches tools, auto-saves project to DB after generation completes if user is authenticated. Max tokens: 10,000; max steps: 40 (real) / 4 (mock).

**Mock provider** (`src/lib/provider.ts`) — Implements `LanguageModelV1`; returns deterministic tool calls when no API key is set. Useful for UI development.

**Preview** (`src/components/preview/PreviewFrame.tsx`) — Babel transforms JSX in-browser. Entry point resolved as `App.jsx` → `App.tsx` → `index.jsx` → `index.tsx`. Sandboxed iframe.

### Auth

JWT sessions via `jose`, stored in HTTP-only cookie `auth-token` (7-day expiry). Server actions in `src/actions/` handle sign-up/sign-in/sign-out. `useAuth` hook (`src/hooks/use-auth.ts`) handles post-sign-in anonymous work migration.

Anonymous work is tracked in `sessionStorage` (`src/lib/anon-work-tracker.ts`) and transferred to a new DB project on sign-in.

### Data Model (SQLite via Prisma)

- **User**: `id`, `email`, `password` (bcrypt), `projects[]`
- **Project**: `id`, `name`, `userId`, `messages` (JSON string), `data` (JSON-serialized VFS)

### AI Tools

Defined in `src/lib/tools/` with Zod schemas:
- `str_replace_editor` — create/view/str_replace/insert operations on virtual files
- `file_manager` — rename/delete files and directories

System prompt in `src/lib/prompts/generation.tsx` instructs Claude to always produce a root `/App.jsx`, use Tailwind CSS only, and use `@/` import aliases for local files.
