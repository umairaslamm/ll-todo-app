# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Stack

Next.js 15 (App Router) + React 19, with **Bun** as the runtime, package manager, and test runner. State via **Zustand** behind a React Context provider. Styling with **Tailwind CSS**. TypeScript strict mode.

## Commands

```bash
bun run dev      # dev server (next dev via Bun)
bun run build    # production build — ALSO type-checks (lint/test do not)
bun run lint     # next lint (ESLint, next/core-web-vitals) — no type checking
bun test         # run all tests (bun:test runner)

bun test tests/logic/todoLogic.test.ts          # run a single test file
bun test --test-name-pattern "trims whitespace" # run tests matching a name
```

Note: `bun` may not be on a non-interactive shell's PATH; it lives at `~/.bun/bin/bun`. `next lint` and `bun test` do **not** type-check — only `bun run build` does, so a green lint+test can still hide type errors.

## Architecture

State management is deliberately layered to keep business logic pure and framework-independent. Dependencies flow one way: **components → store → logic → types**.

- **`app/lib/types/`** — shared TypeScript types (`Todo`, `FilterType`). No logic.
- **`app/lib/logic/`** (`todoLogic.ts`) — **pure, immutable** functions (`addTodo`, `deleteTodo`, `toggleTodo`, `generateId`). They take state, return new state, never mutate inputs, and contain no React or Zustand. Input validation/normalization (trimming, empty-guards) lives here. **Never import React or Zustand into this layer.**
- **`app/lib/store/`** — Zustand wiring:
  - `todoStore.ts` exposes `createTodoStore()`, a **factory** (not a module-level singleton) so each request gets an isolated store — important for SSR safety. Store actions are thin: they call the pure logic functions and pass results to `set`.
  - `StoreProvider.tsx` provides the store via React Context, plus the `useTodoStore(selector)` hook. The hook throws if used outside `TodoStoreProvider`.
- **`app/components/`** — client components (`"use client"`). They read state through `useTodoStore` with a **narrow selector** (e.g. `useTodoStore((state) => state.toggleTodo)`), never subscribing to the whole store. Keep components presentational; push non-trivial logic into `app/lib/logic/`.
- **`tests/`** — Bun tests mirroring the source layout (`tests/logic/`, `tests/store/`). Logic is tested directly with no React/DOM setup. Tests assert happy path, edge cases (empty, whitespace, not-found), and immutability ("does not mutate original array").

## Conventions

- Imports use the `@/` alias rooted at the repo (e.g. `@/app/lib/types/todo`), not long relative paths.
- Named exports for components/functions; default exports only where Next.js requires (route files).
- `interface` for object shapes, `type` for unions/aliases. Double quotes, semicolons.
- Tailwind: use semantic tokens already in use (`text-foreground`, `text-muted`, `border-border`) over hard-coded colors.

See `.github/copilot-instructions.md` and `.github/CODE_REVIEW.md` for the full convention and review checklist (also used by GitHub Copilot reviews and the CI workflow in `.github/workflows/ci.yml`).
