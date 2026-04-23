# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # Install deps + generate Prisma client + run migrations (first-time setup)
npm run dev          # Start Next.js dev server with Turbopack on http://localhost:3000
npm run build        # Production build
npm run test         # Run Vitest test suite
npm run lint         # ESLint
npm run db:reset     # Drop and re-run all Prisma migrations (destructive)
```

Run a single test file:
```bash
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx
```

## Environment

- `ANTHROPIC_API_KEY` in `.env` — if absent or empty, the app uses `MockLanguageModel` instead of real Claude. The mock returns canned static components so the app still works without a key.
- `JWT_SECRET` in `.env` — defaults to `"development-secret-key"` if unset. Required for auth cookies.
- Prisma uses SQLite at `prisma/dev.db`. The generated Prisma client outputs to `src/generated/prisma` (not the default location).

## Architecture

### High-level flow

1. User types a prompt in `ChatInterface` → POST to `/api/chat/route.ts`
2. The API route calls Claude (or `MockLanguageModel`) via Vercel AI SDK's `streamText` with two tools: `str_replace_editor` and `file_manager`
3. Claude responds by calling these tools to manipulate a **`VirtualFileSystem`** (an in-memory tree of `FileNode` objects — no disk I/O)
4. The VFS is serialized and sent back in the stream; the client deserializes it into `FileSystemContext`
5. `PreviewFrame` watches the context via `refreshTrigger`, transpiles all files with Babel standalone in-browser, and renders them in a sandboxed `<iframe>` via `srcdoc`

### Virtual File System (`src/lib/file-system.ts`)

Core of the app. `VirtualFileSystem` is an in-memory Map-based FS. It is reconstructed from serialized `Record<string, FileNode>` on every API request (`deserializeFromNodes`). The AI always starts every project by creating `/App.jsx` as the entrypoint. Import aliases use `@/` to refer to virtual FS paths.

### AI tools (`src/lib/tools/`)

- `str_replace_editor` — Claude's primary editing tool. Supports `view`, `create`, `str_replace`, `insert`, `undo_edit` commands, all delegating to `VirtualFileSystem` methods.
- `file_manager` — auxiliary tool for file operations (rename, delete, etc.)

### Preview pipeline (`src/lib/transform/jsx-transformer.ts`)

Babel standalone transforms JSX/TSX in the browser. Files are compiled into blob URLs and wired together via an import map injected into the iframe's `srcdoc`. Missing imports generate placeholder stub modules so the preview doesn't crash. The entry point is auto-detected: `/App.jsx` → `/App.tsx` → `/index.jsx` → `/index.tsx` → first `.jsx`/`.tsx` found.

### Auth (`src/lib/auth.ts`)

Cookie-based JWT auth (`jose`). Sessions last 7 days. Anonymous users can work freely; their in-progress session data is stored in `sessionStorage` via `anon-work-tracker.ts` and can be claimed when they sign up.

### Data persistence (`prisma/schema.prisma`)

Two models: `User` and `Project`. Projects store chat `messages` and file system `data` as JSON strings. Projects save only when a `projectId` is provided AND the user is authenticated (anonymous work is never persisted to the DB).

### Provider switching (`src/lib/provider.ts`)

`getLanguageModel()` returns the real `anthropic("claude-haiku-4-5")` model when `ANTHROPIC_API_KEY` is set, otherwise returns `MockLanguageModel`. `maxSteps` is capped at 4 for mock to prevent loops.

### Key React contexts

- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) — holds the VFS state client-side; exposes `refreshTrigger` to signal `PreviewFrame` to re-render
- `ChatContext` (`src/lib/contexts/chat-context.tsx`) — manages conversation messages and project state
