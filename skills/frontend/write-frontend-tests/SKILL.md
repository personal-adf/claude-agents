---
name: write-frontend-tests
description: Writes frontend tests using Vitest, React Testing Library, and MSW. Use this when creating test files for components, hooks, or utility functions.
---

First, use the `/read-frontend-spec` skill to load `/Engineering/Frontend/Pruebas`.

## Step 1 — Identify the test type

| What you're testing | Pattern to use |
|--------------------|----------------|
| React component with user interaction | Component test with `userEvent` |
| Custom hook that fetches data | Hook test with `renderHook` + `QueryClientWrapper` |
| Custom hook with Zustand | Hook test with store reset in `beforeEach` |
| Pure utility function | Unit test — no render needed |
| API function | Unit test with MSW handler override |

## Step 2 — Component test pattern

```typescript
// ComponentName.test.tsx
import { render, screen } from '@testing-library/react'
import userEvent from '@testing-library/user-event'
import { ComponentName } from './ComponentName'

describe('ComponentName', () => {
  it('renders correctly', () => {
    render(<ComponentName title="Test" />)
    expect(screen.getByRole('heading', { name: 'Test' })).toBeInTheDocument()
  })

  it('calls handler on interaction', async () => {
    const user     = userEvent.setup()
    const onAction = vi.fn()
    render(<ComponentName onAction={onAction} />)

    await user.click(screen.getByRole('button', { name: /submit/i }))

    expect(onAction).toHaveBeenCalledOnce()
  })
})
```

## Step 3 — Hook test pattern (with API)

```typescript
import { renderHook, waitFor } from '@testing-library/react'
import { QueryClientWrapper } from '@test/utils'
import { useProductQuery } from './useProductQuery'

describe('useProductQuery', () => {
  it('returns data on success', async () => {
    const { result } = renderHook(
      () => useProductQuery('valid-id'),
      { wrapper: QueryClientWrapper }
    )
    await waitFor(() => expect(result.current.isSuccess).toBe(true))
    expect(result.current.data).toMatchObject({ id: 'valid-id' })
  })

  it('handles API error', async () => {
    server.use(
      http.get('/api/products/:id', () =>
        HttpResponse.json({ message: 'Not found' }, { status: 404 })
      )
    )
    const { result } = renderHook(
      () => useProductQuery('bad-id'),
      { wrapper: QueryClientWrapper }
    )
    await waitFor(() => expect(result.current.isError).toBe(true))
  })
})
```

## Step 4 — Query priority (never use class selectors)

Always use in this order:

1. `getByRole('button', { name: /text/i })` — most preferred
2. `getByLabelText(/label text/i)` — for inputs
3. `getByText(/visible text/i)` — for paragraphs, headings
4. `getByPlaceholderText(...)` — only if no label exists
5. `getByTestId(...)` — last resort, only when no semantic query is possible

**Never**: `container.querySelector('.class-name')` or `document.querySelector`

## Step 5 — MSW handler overrides per test

Override the default MSW handler in a single test without affecting others:

```typescript
it('shows error state', async () => {
  server.use(
    http.get('/api/products', () =>
      HttpResponse.json({ message: 'Server error' }, { status: 500 })
    )
  )
  // handler resets automatically after this test via afterEach(() => server.resetHandlers())
})
```

## Step 6 — Final checklist before committing tests

- [ ] No `console.log` or `console.debug` left in test files
- [ ] No `.only` or `.skip` on tests (unless intentional and commented)
- [ ] Each test is independent — no shared mutable state between tests
- [ ] Async tests use `await user.click/type` — never fire events synchronously
- [ ] Coverage runs locally and meets 80% thresholds: `npm run test:coverage`
