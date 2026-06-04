---
name: implement-query-hook
description: Implements a complete data-fetching flow — API function, Zod schema, query keys, and TanStack Query hook. Use this when connecting a component to server data.
---

First, use the `/read-frontend-spec` skill to load `/Engineering/Frontend/Gestión-de-Estado` and `/Engineering/Frontend/Capa-API-y-GraphQL`.

## Step 1 — Define the Zod schema and TypeScript type

In the entity's `model/types.ts`:

```typescript
import { z } from 'zod'

export const productSchema = z.object({
  id:          z.string().uuid(),
  name:        z.string().min(1),
  price:       z.number().positive(),
  category:    z.string(),
  createdAt:   z.string().datetime(),
})

export type Product = z.infer<typeof productSchema>
```

**Rule**: the TypeScript type is always inferred from the Zod schema — never define it separately.

## Step 2 — Define query keys

In `model/queryKeys.ts`:

```typescript
export const productKeys = {
  all:    () => ['products'] as const,
  lists:  () => [...productKeys.all(), 'list'] as const,
  list:   (filters: ProductFilters) => [...productKeys.lists(), filters] as const,
  detail: (id: string) => [...productKeys.all(), 'detail', id] as const,
} as const
```

## Step 3 — Create the API function

In `api/productApi.ts`:

```typescript
import { apiClient } from '@shared/api/client'
// For GraphQL: import { getSdk } from '@shared/api/generated/graphql'; import { gqlClient } from '@shared/api/gqlClient'

export async function fetchProduct(id: string): Promise<unknown> {
  const { data } = await apiClient.get(`/products/${id}`)
  return data
}

export async function fetchProducts(filters: ProductFilters): Promise<unknown> {
  const { data } = await apiClient.get('/products', { params: filters })
  return data
}
```

The API function returns `unknown` — validation happens in the query hook, not here.

## Step 4 — Create the query hook

In `model/useProductQuery.ts`:

```typescript
import { useQuery } from '@tanstack/react-query'
import { productSchema } from './types'
import { productKeys } from './queryKeys'
import { fetchProduct } from '../api/productApi'

export function useProductQuery(id: string) {
  return useQuery({
    queryKey:  productKeys.detail(id),
    queryFn:   async () => {
      const data = await fetchProduct(id)
      return productSchema.parse(data)   // ← Zod validates here
    },
    enabled:   Boolean(id),
    staleTime: 5 * 60 * 1000,
  })
}
```

## Step 5 — Create the mutation hook (if needed)

In `model/useUpdateProduct.ts`:

```typescript
import { useMutation, useQueryClient } from '@tanstack/react-query'
import { productKeys } from './queryKeys'

export function useUpdateProduct() {
  const queryClient = useQueryClient()

  return useMutation({
    mutationFn: ({ id, input }: { id: string; input: UpdateProductInput }) =>
      updateProduct(id, input),
    onSuccess: (_, { id }) => {
      void queryClient.invalidateQueries({ queryKey: productKeys.detail(id) })
      void queryClient.invalidateQueries({ queryKey: productKeys.lists() })
    },
  })
}
```

## Step 6 — Export from slice index

```typescript
// entities/product/index.ts
export { useProductQuery } from './model/useProductQuery'
export { useUpdateProduct } from './model/useUpdateProduct'
export { productKeys } from './model/queryKeys'
export type { Product } from './model/types'
```

## Step 7 — Verify anti-pattern checklist

- [ ] No server data stored in Zustand
- [ ] No `staleTime: 0` on stable data
- [ ] `enabled` set to `false` when the query params are not ready
- [ ] Zod `parse` (not `safeParse`) in the queryFn — let TanStack Query catch the error
