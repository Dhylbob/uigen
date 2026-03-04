# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; Claude (via Anthropic API) generates working React components with a virtual file system and live iframe preview. No files are written to disk during generation.

## Commands

```bash
npm run setup          # First-time setup: install deps + generate Prisma client + run migrations
npm run dev            # Start dev server with Turbopack (http://localhost:3000)
npm run dev:daemon     # Start dev server in background, logs to logs.txt
npm run build          # Production build
npm run lint           # ESLint via next lint
npm run test           # Run Vitest (watch mode)
npm run db:reset       # Reset database (destructive)
npx prisma migrate dev --name <name>  # Create a new migration
```

All dev/build/start scripts use `NODE_OPTIONS='--require ./node-compat.cjs'` for Node.js compatibility shims.

## Environment Variables

```bash
ANTHROPIC_API_KEY=    # Optional — if absent, MockLanguageModel is used (demo mode)
JWT_SECRET=           # Defaults to "development-secret-key" if absent
DATABASE_URL=         # SQLite path, e.g. file:./prisma/dev.db
```

## Architecture

### Three-Panel Layout (`src/app/main-content.tsx`)
Resizable panels via `react-resizable-panels`: **Chat (35%)** | **Preview or Code (65%)**. The right panel has tabs for Preview (live iframe) and Code (FileTree + Monaco editor).

### Virtual File System (`src/lib/file-system.ts`)
`VirtualFileSystem` class manages all generated files in memory (no disk I/O). Paths always start with `/`, no trailing slashes. The context (`src/lib/contexts/file-system-context.tsx`) exposes this to React and handles AI tool call results.

### AI Integration Pipeline
```
User input → ChatContext (useChat) → POST /api/chat/route.ts
  → streamText with tools: str_replace_editor, file_manager
  → Tool calls dispatched to FileSystemContext.handleToolCall()
  → VFS updated → PreviewFrame re-renders
```
- Model selection: `src/lib/provider.ts` — real Claude Haiku if `ANTHROPIC_API_KEY` present, else `MockLanguageModel`
- System prompt: `src/lib/prompts/generation.tsx`
- Tools defined in `src/lib/tools/` (str-replace.ts, file-manager.ts)
- `maxSteps: 40` (real) or `maxSteps: 4` (mock)

### Live Preview (`src/lib/transform/jsx-transformer.ts`, `src/components/preview/PreviewFrame.tsx`)
JSX/TSX is transformed with Babel (preset-react + typescript) in the browser. An import map is generated for ES module resolution, with `@/` aliasing to root and third-party packages resolved via esm.sh. Tailwind CSS is loaded from CDN. Entry point detection order: `/App.tsx` → `/App.jsx` → `/index.tsx` → `/index.jsx` → first `.tsx`/`.jsx`.

### State Management
- `FileSystemProvider` wraps `ChatProvider`
- `ChatContext`: AI chat state via `@ai-sdk/react` `useChat`
- `FileSystemContext`: VFS instance, selected file, tool call handler
- No Redux — React Context only

### Auth & Persistence
- JWT (HS256, 7-day expiry) in HTTP-only cookies via `src/lib/auth.ts`
- Projects saved to SQLite via Prisma only for authenticated users
- Messages and VFS data serialized as JSON strings in DB
- Server actions in `src/actions/` check `getSession()` before DB writes
- Middleware at `src/middleware.ts` verifies sessions

### Database Schema (Prisma/SQLite)
Schema is defined in `prisma/schema.prisma` — always reference it when working with data structures.
```
User    { id, email, password, createdAt, updatedAt, projects[] }
Project { id, name, userId?, messages (JSON string), data (JSON string), createdAt, updatedAt }
```
- `userId` is nullable (projects can exist without an authenticated user)
- `onDelete: Cascade` on User → Project relation

## Testing

Tests live in `__tests__` directories co-located with source files. Uses Vitest + jsdom + `@testing-library/react`. Run a single test file: `npx vitest src/components/chat/__tests__/ChatInterface.test.tsx`.

## Key Files

| File | Role |
|------|------|
| `src/lib/file-system.ts` | VirtualFileSystem implementation |
| `src/lib/contexts/file-system-context.tsx` | VFS React context + AI tool handlers |
| `src/lib/contexts/chat-context.tsx` | AI chat state |
| `src/app/api/chat/route.ts` | Streaming AI endpoint |
| `src/lib/provider.ts` | Real vs. mock model selection |
| `src/lib/transform/jsx-transformer.ts` | Babel transform + import map generation |
| `src/components/preview/PreviewFrame.tsx` | Live preview iframe |
| `src/lib/prompts/generation.tsx` | System prompt for Claude |
| `src/lib/auth.ts` | JWT + session management |
