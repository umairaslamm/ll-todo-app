# GitHub Copilot Instructions — todo-app

Next.js 15 (App Router) + React 19 todo app. Runtime, package manager, and test
runner are all **Bun**. State is managed with **Zustand** behind a React Context
provider. Styling is **Tailwind CSS**.

## Architecture & layering

The codebase separates pure logic from React. Respect these boundaries:

```
app/lib/types/    Shared TypeScript types (Todo, FilterType). No logic.
app/lib/logic/    Pure functions. No React, no Zustand, no side effects.
app/lib/store/    Zustand store factory + Context provider. Wires logic into state.
app/components/    Client components. Render UI, read/write state via the hook.
app/             Routes (layout.tsx, page.tsx) and global styles.
tests/           Bun tests mirroring lib/ structure (tests/logic, tests/store).
```

Dependency direction is one-way: `components → store → logic → types`. Never
import React or Zustand into `app/lib/logic/`.

## Core conventions

- **TypeScript everywhere**, strict. Prefer `interface` for object shapes (see
  `Todo`, `TodoStore`), `type` for unions/aliases (see `FilterType`).
- **Imports use the `@/` alias** rooted at the repo (e.g.
  `import { Todo } from "@/app/lib/types/todo"`). Do not use long relative paths.
- **Named exports only** for components and functions (`export function TodoItem`).
  Avoid default exports except where Next.js requires them (route files).
- **Double quotes** and semicolons, matching existing files.

## Pure logic rules (`app/lib/logic/`)

- Functions are **pure and immutable**: take state in, return new state out.
  Never mutate inputs — use spread/`map`/`filter` (see `addTodo`, `toggleTodo`,
  `deleteTodo`).
- Validate/normalize at this layer (e.g. `addTodo` trims text and rejects empty
  strings by returning the unchanged array).
- Document each function with a JSDoc block (`@param`/`@returns`), as existing
  functions do.
- Every logic function must have unit tests covering happy path, edge cases, and
  an explicit "does not mutate original array" test.

## Zustand store rules (`app/lib/store/`)

- The store is created via a **factory** (`createTodoStore`), not a module-level
  singleton — this keeps state per-request and SSR-safe.
- Store actions are thin: they call the pure logic functions and pass the result
  to `set`. Keep business logic in `app/lib/logic/`, not in the store.
- Components consume state through the **`useTodoStore(selector)`** hook from
  `StoreProvider.tsx`, always with a selector for the specific slice
  (`useTodoStore((state) => state.toggleTodo)`). Never subscribe to the whole
  store.
- `useTodoStore` throws if used outside `TodoStoreProvider`; keep that guard.

## Component rules (`app/components/`)

- Components that use hooks/state/handlers must start with `"use client";`.
- Keep components presentational; push any non-trivial logic down to
  `app/lib/logic/`.
- Style with Tailwind utility classes inline. Use the semantic color tokens
  already in use (`text-foreground`, `text-muted`, `border-border`) rather than
  hard-coded hex values.
- Type props with a local `interface XProps`.

## Testing

- Run tests with `bun test`. Tests use `bun:test` (`describe`/`test`/`expect`).
- Mirror the source path under `tests/` (logic → `tests/logic`, store →
  `tests/store`).
- Prefer testing pure logic directly; it needs no React or DOM setup.

## Commands

- `bun run dev` — dev server   `bun run build` — production build
- `bun test` — run tests       `bun run lint` — ESLint (next/core-web-vitals)
