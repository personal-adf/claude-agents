---
name: scaffold-fsd-slice
description: Creates the correct folder structure for a new Feature-Sliced Design slice (feature, entity, widget, or shared module). Use this when creating any new frontend module.
---

First, use the `/read-frontend-spec` skill to load `/Engineering/Frontend/Arquitectura` from the wiki.

## Step 1 — Determine the slice layer

| What you're building | Layer |
|----------------------|-------|
| Business logic tied to a user action (login, add to cart) | `features/` |
| Domain object reused across features (User, Product, Order) | `entities/` |
| Complex UI composed of multiple features/entities | `widgets/` |
| Shared utilities, UI primitives, API client, types | `shared/` |
| Full page (route entry point) | `pages/` |

**Rule**: a lower layer can never import from a higher layer. `entities` cannot import from `features`. `shared` cannot import from anything above it.

## Step 2 — Create the slice directory

```
src/<layer>/<slice-name>/
  ui/          ← React components for this slice
  model/       ← types, store, query hooks, query keys
  api/         ← API functions (fetch, mutations)
  lib/         ← utilities specific to this slice
  index.ts     ← public API — only export what other slices need
```

Not all segments are required. Only create the ones the slice actually needs.

## Step 3 — Create `index.ts` as the public API

```typescript
// src/features/auth/index.ts
// Only export what other slices will consume
export { LoginForm } from './ui/LoginForm'
export { useLogin } from './model/useLogin'
export type { LoginCredentials } from './model/types'
```

**Rules for index.ts**:
- Never re-export everything with `export * from`
- Never put logic in index.ts — only re-exports
- Only export what consumers actually need

## Step 4 — Verify import direction

Before finishing, check that no import in the new slice points to a higher layer:
- A `features/` slice must NOT import from `pages/` or `widgets/`
- An `entities/` slice must NOT import from `features/`, `widgets/`, or `pages/`
- A `shared/` module must NOT import from any named slice layer

## Step 5 — Name the files correctly

- Components: `PascalCase.tsx` (e.g., `LoginForm.tsx`)
- Hooks: `camelCase.ts` starting with `use` (e.g., `useLogin.ts`)
- Types: `types.ts` or `PascalCase.types.ts`
- Query keys: `queryKeys.ts`
- Store: `store.ts` or `<name>Store.ts`
