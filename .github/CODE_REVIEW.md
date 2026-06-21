# Code Review Guide — todo-app

This guide governs both **GitHub Copilot code review** and human reviewers.
Copilot automatically applies the conventions in
[`copilot-instructions.md`](./copilot-instructions.md); this document adds the
review checklist and the mechanics of requesting a review.

## How to request a Copilot review

On a pull request:

1. Open the PR, go to the **Reviewers** menu in the sidebar.
2. Select **Copilot**. It reviews the diff and leaves inline comments, applying
   the repo's `copilot-instructions.md` automatically.
3. Push follow-up commits and re-request from the same menu to re-review.

You can also review locally before opening a PR with the project's own tooling:

- `/code-review` for a diff review of the current branch.
- `/code-review ultra` for a deeper multi-agent cloud review.

## What every review must check first (gating)

Before substantive review, confirm the basics pass:

- [ ] `bun test` passes and new/changed logic has tests.
- [ ] `bun run lint` is clean.
- [ ] `bun run build` succeeds (no type errors — TS is strict).

## Review checklist

### Architecture & layering
- [ ] Dependency direction holds: `components → store → logic → types`.
- [ ] No React or Zustand imports inside `app/lib/logic/`.
- [ ] Business logic lives in `app/lib/logic/`, not in components or store actions.

### Pure logic (`app/lib/logic/`)
- [ ] Functions are pure: no input mutation, no side effects, deterministic
      output (note: `generateId`/`Date.now` are the intentional exceptions).
- [ ] New arrays/objects are returned via spread/`map`/`filter` — originals
      untouched.
- [ ] Input is validated/normalized here (trim, empty-guard) rather than in UI.
- [ ] JSDoc present with `@param`/`@returns`.
- [ ] Tests cover happy path, edge cases (empty, not-found, whitespace), and a
      "does not mutate original" assertion.

### Zustand store (`app/lib/store/`)
- [ ] State created through the `createTodoStore` factory, not a module-level
      singleton (keeps SSR/per-request isolation).
- [ ] Store actions stay thin — delegate to logic functions.
- [ ] The `useTodoStore` provider guard (throws outside `TodoStoreProvider`)
      is intact.

### Components (`app/components/`)
- [ ] `"use client";` present on components using hooks/state/handlers.
- [ ] State read via `useTodoStore(selector)` with a **narrow selector**, never
      the whole store (prevents needless re-renders).
- [ ] Tailwind semantic tokens (`text-foreground`, `text-muted`,
      `border-border`) used instead of hard-coded colors.
- [ ] Props typed with a local `interface`.
- [ ] List items have stable, unique React `key`s (todo `id`, not array index).

### Correctness & quality
- [ ] No `any`; types are accurate and exported from `app/lib/types` when shared.
- [ ] Accessibility: interactive elements are keyboard-reachable and labeled
      (e.g. checkboxes/buttons have accessible names).
- [ ] No dead code, leftover `console.log`, or commented-out blocks.
- [ ] Naming and formatting (double quotes, semicolons, named exports) match
      surrounding files.

## Review tone

Prefer specific, actionable comments tied to a line and a reason. Distinguish
**blocking** issues (correctness, layering violations, missing tests) from
**non-blocking** suggestions (style, minor refactors) so the author can triage.
