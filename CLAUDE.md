# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup       # First-time setup: install deps + Prisma generate + DB migrations
npm run dev         # Development server (Turbopack) at http://localhost:3000
npm run build       # Production build
npm run lint        # ESLint
npm run test        # Vitest
npm run db:reset    # Reset database (destructive)
```

Run a single test file:
```bash
npx vitest run src/path/to/file.test.ts
```

## Environment

Requires `ANTHROPIC_API_KEY` in `.env`. If absent, a `MockLanguageModel` is used and generates placeholder components instead of real ones (see `src/lib/provider.ts`).

## Architecture

This is an AI-powered React component generator. Users describe components in natural language; Claude generates the code and renders a live preview.

### Core Concepts

**Virtual File System** (`src/lib/file-system.ts`): All generated files live in an in-memory `VirtualFileSystem` class — nothing is written to disk. The AI manipulates this FS via two tools:
- `str_replace_editor` — edit file contents
- `file_manager` — create/delete/list files

**Component Preview** (`src/components/preview/PreviewFrame.tsx`): An iframe that uses `babel-standalone` to transpile JSX in-browser. It renders `App.jsx` from the virtual FS on each change.

**AI Generation** (`src/app/api/chat/route.ts`): POST endpoint that streams Claude responses using Vercel AI SDK. The system prompt is in `src/lib/prompts/generation.tsx`. Claude uses `claude-haiku-4-5` by default.

### Data Flow

1. User sends chat message → `POST /api/chat`
2. Claude receives virtual FS state + message history + system prompt
3. Claude calls `str_replace_editor`/`file_manager` tools to write component code
4. Updated virtual FS is returned in the stream
5. PreviewFrame re-renders `App.jsx` from the new FS state
6. For authenticated users: project (messages + FS state) is persisted to SQLite via Prisma

### Request Context Flow

- `FileSystemContext` (`src/lib/contexts/`) — holds the in-memory virtual FS, shared across editor and preview
- `ChatContext` — holds message history and streaming state
- Server Actions (`src/actions/`) — handle project CRUD and auth operations

### Auth

JWT tokens stored in `httpOnly` cookies (7-day sessions). Auth is optional — anonymous users can generate components but cannot persist projects. Middleware at `src/middleware.ts` protects `/api/projects` and `/api/filesystem` routes.

### Key Paths

| Path | Purpose |
|------|---------|
| `src/app/main-content.tsx` | Root UI: three-panel resizable layout (chat / file tree+editor / preview) |
| `src/lib/file-system.ts` | `VirtualFileSystem` class |
| `src/lib/provider.ts` | Claude model initialization (real vs. mock) |
| `src/lib/prompts/generation.tsx` | System prompt for component generation |
| `src/lib/tools/` | AI tool definitions (`str_replace_editor`, `file_manager`) |
| `src/app/api/chat/route.ts` | Streaming AI chat endpoint |
| `prisma/schema.prisma` | `User` and `Project` models (SQLite) |

### Database

SQLite at `prisma/dev.db`. `Project.messages` and `Project.data` are JSON strings storing chat history and the serialized virtual FS state respectively. `Project.userId` is optional to support anonymous projects.

### Import Aliases

Use `@/` for all internal imports (maps to `src/`).

### UI Components

Uses shadcn/ui (New York style, neutral base color, Lucide icons). Add new shadcn components via `npx shadcn@latest add <component>`.
