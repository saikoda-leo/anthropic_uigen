# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# First-time setup
npm run setup          # installs deps, generates Prisma client, runs migrations

# Development
npm run dev            # Next.js dev server with Turbopack at http://localhost:3000
npm run dev:daemon     # same but background, logs to logs.txt

# Build / lint
npm run build
npm run lint

# Database
npm run db:reset       # npx prisma migrate reset --force (destructive)
npx prisma migrate dev # create a new migration after schema changes
npx prisma generate    # regenerate client after schema changes (output: src/generated/prisma)

# Tests
npm test               # run all Vitest tests
npx vitest run src/path/to/file.test.ts  # run a single test file
```

> **Do not run `npm audit fix`.** Dependencies are pinned to specific compatible versions; `audit fix` breaks them.

## Architecture

### Overview

UIGen is an AI-powered React component generator. Users describe a component in the chat; the AI generates JSX files into an in-memory virtual filesystem; a live preview renders the result in an iframe — no files ever touch disk.

### Key data flows

**AI generation (`src/app/api/chat/route.ts`)**
- POST receives `{ messages, files, projectId }` from the client
- Reconstructs a `VirtualFileSystem` from the serialized `files` map
- Calls `streamText` (Vercel AI SDK) with two tools: `str_replace_editor` and `file_manager`
- On finish, serializes the updated VFS back to `prisma.project.data` (authenticated users only)
- Uses `claude-haiku-4-5`; falls back to `MockLanguageModel` when `ANTHROPIC_API_KEY` is unset or is the placeholder

**Virtual file system (`src/lib/file-system.ts`, `src/lib/contexts/file-system-context.tsx`)**
- `VirtualFileSystem` is a plain in-memory class (a `Map<string, FileNode>`). There is no real disk I/O for generated files.
- `FileSystemProvider` wraps it in React context; all components read/write via `useFileSystem()`.
- The context's `handleToolCall` method applies incoming AI tool calls (`str_replace_editor` create/str_replace/insert, `file_manager` rename/delete) to the live in-memory FS, then triggers a re-render via a `refreshTrigger` counter.

**Live preview (`src/components/preview/PreviewFrame.tsx`, `src/lib/transform/jsx-transformer.ts`)**
- On every `refreshTrigger` change, all `.jsx/.tsx` files are Babel-transformed to plain JS (client-side, via `@babel/standalone`).
- Each transformed file becomes a Blob URL; these are assembled into an ES Module importmap.
- Third-party packages resolve to `https://esm.sh/<pkg>`. Missing local imports get placeholder stub modules.
- The final HTML (with inline importmap, Tailwind CDN, and the entry-point module script) is written to `iframe.srcdoc`.
- Entry point is `/App.jsx` by default; falls back to `/App.tsx`, `/index.jsx`, etc.

**Auth (`src/lib/auth.ts`, `src/middleware.ts`)**
- JWT sessions signed with `JWT_SECRET` env var (defaults to a dev key), stored in an httpOnly cookie `auth-token`.
- `src/lib/auth.ts` is `server-only` — never import it from client components.
- Middleware at `src/middleware.ts` gates routes.

**Persistence (`prisma/schema.prisma`)**
- SQLite via Prisma. Schema: `User` (email + bcrypt password) → `Project` (name, `messages` JSON, `data` JSON).
- `messages` stores the full chat history; `data` stores the serialized VirtualFileSystem (`VirtualFileSystem.serialize()`).
- Prisma client is generated to `src/generated/prisma` (not `node_modules`).

### AI tools

The two tools exposed to the model:

| Tool | Commands | Purpose |
|------|----------|---------|
| `str_replace_editor` | `create`, `str_replace`, `insert` | Create and edit virtual files |
| `file_manager` | `rename`, `delete` | Rename and delete virtual files |

### Testing

Tests use Vitest + jsdom + React Testing Library. Test files live alongside their subjects in `__tests__/` subdirectories. Run with `npm test`.

### Environment variables

| Variable | Required | Notes |
|----------|----------|-------|
| `ANTHROPIC_API_KEY` | No | Leave as placeholder to use mock provider |
| `JWT_SECRET` | No | Defaults to `development-secret-key` |
