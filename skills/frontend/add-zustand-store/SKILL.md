---
name: add-zustand-store
description: Creates a Zustand store for client-side UI state — auth session, notifications, UI preferences. Use this when you need global client state that does NOT come from the server.
---

First, use the `/read-frontend-spec` skill to load `/Engineering/Frontend/Gestión-de-Estado`.

## Step 1 — Confirm Zustand is the right tool

**Use Zustand for:**
- Authentication state (`isAuthenticated`, current user role)
- UI preferences (theme, sidebar open/closed, locale)
- Notification queue (messages to display from WebSocket or user actions)
- Shopping cart, wizard steps — state that persists across routes but is client-owned

**Do NOT use Zustand for:**
- Any data that comes from the server — use TanStack Query
- Form state — use React Hook Form
- Component-local state — use `useState`

## Step 2 — Create the store file

Place in the entity's `model/` or in `src/app/providers/` if it's app-wide:

```typescript
// entities/user/model/authStore.ts
import { create } from 'zustand'
import { persist } from 'zustand/middleware'  // only if persistence is needed

interface AuthState {
  isAuthenticated: boolean
  userRole:        'admin' | 'user' | 'moderator' | null
  // Actions are part of the interface
  setAuthenticated: (value: boolean, role: AuthState['userRole']) => void
  reset:            () => void
}

const initialState = {
  isAuthenticated: false,
  userRole:        null,
} satisfies Pick<AuthState, 'isAuthenticated' | 'userRole'>

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      ...initialState,
      setAuthenticated: (isAuthenticated, userRole) =>
        set({ isAuthenticated, userRole }),
      reset: () => set(initialState),
    }),
    {
      name: 'auth-storage',
      // ⚠️ Only persist non-sensitive flags
      // NEVER persist tokens, passwords, or PII here
    }
  )
)
```

**Rules:**
- One store per domain — never one giant store for everything
- Actions defined inside the store — not in separate files
- `initialState` as a const — makes `reset()` reliable
- `persist` middleware only for preferences/flags — never for tokens

## Step 3 — Use selectors in components

```typescript
// ✅ Correct — subscribes only to isAuthenticated
const isAuthenticated = useAuthStore((s) => s.isAuthenticated)

// ❌ Prohibited — subscribes to the entire store
const store = useAuthStore()
const isAuthenticated = store.isAuthenticated
```

A component that subscribes to the whole store re-renders on ANY state change in that store.

## Step 4 — Update state immutably

```typescript
// ✅ Correct — new array reference
set((s) => ({ notifications: [...s.notifications, newItem] }))

// ❌ Prohibited — mutating directly
set((s) => { s.notifications.push(newItem) })  // Zustand won't detect this
```

## Step 5 — Access store outside React (e.g., from WebSocket handlers)

```typescript
// Use getState() when outside a component or hook
const { reset } = useAuthStore.getState()
reset()
```

## Step 6 — Export and wire up

```typescript
// entities/user/index.ts
export { useAuthStore } from './model/authStore'
export type { AuthState } from './model/authStore'
```

Add the store's `persist` key to the list of known storage keys in the project README or in `Tech-Stack` wiki if it's new.
