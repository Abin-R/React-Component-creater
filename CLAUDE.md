# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server (Turbopack) at localhost:3000
npm run build        # Production build
npm run lint         # ESLint
npm run test         # Run vitest (watch mode)
npx vitest run       # Run tests once
npx vitest run src/lib/__tests__/file-system.test.ts  # Run a single test file
npm run setup        # Install deps + generate Prisma client + run migrations
npm run db:reset     # Reset SQLite database
npx prisma generate  # Regenerate Prisma client after schema changes
npx prisma migrate dev  # Run pending migrations
```

## Architecture

UIGen is an AI-powered React component generator. Users describe components in natural chat, Claude generates code into a virtual file system, and an iframe renders a live preview.

### Three-panel layout (`src/app/main-content.tsx`)
- **Left panel**: Chat interface (MessageList + MessageInput)
- **Right panel**: Tabbed view switching between Preview (iframe) and Code (FileTree + Monaco editor)

### Data flow
1. User sends message → `POST /api/chat` with messages + serialized virtual FS
2. Vercel AI SDK streams Claude's response with tool calls (`str_replace_editor`, `file_manager`)
3. `FileSystemContext` applies tool results to `VirtualFileSystem` in-memory
4. `PreviewFrame` transpiles files via Babel and renders in a sandboxed iframe using esm.sh for npm imports
5. On completion, project state (messages + FS snapshot) is persisted to SQLite via Prisma

### Key abstractions

- **VirtualFileSystem** (`src/lib/file-system.ts`) — In-memory tree structure. No files are written to disk. Supports serialize/deserialize for database persistence.
- **ChatContext** (`src/lib/contexts/chat-context.tsx`) — Wraps Vercel AI SDK's `useAIChat`. Manages messages, input, and tool call delegation.
- **FileSystemContext** (`src/lib/contexts/file-system-context.tsx`) — Manages file CRUD, selected file state, and executes AI tool calls against the VFS.
- **JSX Transformer** (`src/lib/transform/jsx-transformer.ts`) — Babel transpilation, import map generation (local files → blob URLs, npm packages → esm.sh), and preview HTML assembly.
- **MockLanguageModel** (`src/lib/provider.ts`) — Fallback when no `ANTHROPIC_API_KEY` is set. Returns static multi-step component generation.

### AI tools (defined in `src/lib/tools/`)
- `str_replace_editor` — view, create, str_replace, insert commands on virtual files
- `file_manager` — rename, delete operations

### Auth
- JWT tokens via `jose`, stored in `auth-token` HTTP-only cookie (7-day expiry)
- Password hashing with bcrypt
- Server actions in `src/actions/` for signUp, signIn, signOut, getUser
- Middleware (`src/middleware.ts`) protects `/api/projects` and `/api/filesystem`
- Anonymous users can use the app but projects aren't persisted

### Database (Prisma + SQLite)
- Schema at `prisma/schema.prisma`, DB file at `prisma/dev.db`
- Prisma client is generated to `src/generated/prisma`
- Two models: `User` and `Project` (stores `messages` and `data` as JSON strings)

### Generated component conventions (from `src/lib/prompts/generation.tsx`)
- Entry point is always `/App.jsx` with a default export
- Style with Tailwind CSS, not inline styles
- Local imports use `@/` alias (e.g., `import Foo from '@/components/Foo'`)
- No HTML files — the virtual FS operates at root `/`

## Tech stack
- Next.js 15 (App Router, Turbopack), React 19, TypeScript 5
- Tailwind CSS v4, shadcn/ui (New York style, Radix primitives)
- Vercel AI SDK (`ai` + `@ai-sdk/anthropic`) with Claude Haiku 4.5
- Prisma with SQLite
- Monaco editor for code editing
- Vitest + React Testing Library + jsdom for tests
