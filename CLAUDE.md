# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language, Claude AI generates the code via tool calls, and the result renders in a sandboxed iframe. The full stack is Next.js 15 (App Router) + TypeScript + Tailwind v4 + Prisma (SQLite dev).

## Commands

```bash
# First-time setup (install + generate Prisma client + migrate DB)
npm run setup

# Development server (Turbopack, port 3000)
npm run dev

# Background dev server (logs to logs.txt)
npm run dev:daemon

# Build + start production
npm run build && npm run start

# Lint
npm run lint

# Tests (Vitest + jsdom)
npm run test

# Run a single test file
npx vitest run src/lib/transform/__tests__/jsx-transformer.test.ts

# Reset database
npm run db:reset
```

## Architecture

### Request Flow

1. User sends a message in `ChatInterface.tsx` → Vercel AI SDK `useChat` hook (wrapped in `chat-context.tsx`) POSTs to `/api/chat` with the full virtual file system serialized in the request body.
2. `src/app/api/chat/route.ts` reconstructs the `VirtualFileSystem`, applies the system prompt (`src/lib/prompts/generation.tsx`), and calls `streamText` (Anthropic claude-haiku-4-5 or mock fallback).
3. Claude responds with tool calls: `str_replace_editor` (create/patch files) and `file_manager` (rename/delete).
4. Tool call results stream back to the client and are handled in `file-system-context.tsx`, which updates the in-memory `VirtualFileSystem`.
5. `PreviewFrame.tsx` detects the file system change and re-renders the sandboxed iframe by compiling JSX via Babel standalone (`src/lib/transform/jsx-transformer.ts`).
6. On stream completion (authenticated users), the project state (messages + serialized file system) is persisted to SQLite via Prisma.

### Virtual File System (`src/lib/file-system.ts`)

All generated code lives in memory — no disk writes. The `VirtualFileSystem` class is a tree-structured, serializable in-memory FS. It's serialized as JSON into the `data` column of the `Project` table, and is passed on every chat request so Claude always has current file state.

### LLM Provider (`src/lib/provider.ts`)

- If `ANTHROPIC_API_KEY` is set → real Anthropic API calls.
- Otherwise → `MockLanguageModel` (implements `LanguageModelV1`) that simulates realistic component generation with tool calls. Useful for development/demos without API access.

### JSX Preview Pipeline (`src/lib/transform/jsx-transformer.ts`)

Uses Babel standalone (browser) to compile JSX → JS, then injects the result into a sandboxed iframe with an import map wiring React, ReactDOM, and shadcn/ui components to CDN/bundled versions. The preview entry point is `/App.jsx` by default.

### Authentication

JWT sessions (7-day expiry) stored in HttpOnly cookies. `src/lib/auth.ts` handles token creation/verification. `src/middleware.ts` protects `/api/projects/*`, `/api/filesystem/*`, and `[projectId]` routes. Server actions in `src/actions/` handle sign-up, sign-in, sign-out, and user lookup. Anonymous users can still generate components; their work is tracked via `anon-work-tracker.ts` (session storage).

### Key Context Providers

- `chat-context.tsx` — wraps Vercel AI SDK `useChat`, exposes message state and submission handler.
- `file-system-context.tsx` — owns the `VirtualFileSystem` instance; processes incoming tool call results from Claude and reflects them as file system mutations; exposes selected file state for the Monaco editor.

## Path Alias

`@/*` maps to `src/*` throughout the project (configured in `tsconfig.json`).

## Environment Variables

Copy `.env.example` to `.env`. Key variables:
- `ANTHROPIC_API_KEY` — optional; falls back to mock provider if absent.
- `JWT_SECRET` — JWT signing key; defaults to a hardcoded dev fallback if unset.
- `DATABASE_URL` — Prisma connection string (defaults to `./prisma/dev.db` for SQLite).
