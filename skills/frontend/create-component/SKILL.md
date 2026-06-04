---
name: create-component
description: Creates a new React component following project patterns — props typing, composition, accessibility, and performance rules. Use this when implementing any new UI component.
---

First, use the `/read-frontend-spec` skill to load `/Engineering/Frontend/Patrones-de-Componentes` and `/Engineering/Frontend/Design-System-y-Estilos`.

## Step 1 — Determine the component's layer

Refer to the `scaffold-fsd-slice` skill to place the component in the correct FSD layer before creating files.

## Step 2 — Create the component file

```typescript
// src/<layer>/<slice>/ui/ComponentName.tsx

interface ComponentNameProps {
  // ✅ Always type props explicitly — never use `any`
  // ✅ Use ReactNode for children, not JSX.Element
  title: string
  onAction: (id: string) => void
  children?: ReactNode
  className?: string   // only if the component needs external style overrides
}

export function ComponentName({ title, onAction, children, className }: ComponentNameProps): JSX.Element {
  return (
    <div className={cn('base-classes', className)}>
      {/* component content */}
    </div>
  )
}
```

**Rules**:
- Always named export — never `export default`
- Always explicit return type `JSX.Element` or `ReactNode`
- Props interface defined in the same file (or `types.ts` if reused)
- Component files must not exceed ~200 lines — extract sub-components if needed

## Step 3 — Apply design tokens (not hardcoded values)

Use Tailwind classes mapped to tokens from the design system. For colors, check `/Proyecto/Diseño y Colores/Paleta Colores` via the `ado` MCP — never hardcode hex values.

```tsx
// ✅ Correct — uses design token classes
<button className="bg-primary text-primary-foreground hover:bg-primary/90">

// ❌ Prohibited — hardcoded color
<button style={{ backgroundColor: '#3B82F6' }}>
```

## Step 4 — Handle loading, error, and empty states

If the component consumes async data, all three states are mandatory:

```tsx
if (isLoading) return <ComponentNameSkeleton />
if (isError)   return <ErrorMessage message={error.message} />
if (!data || data.length === 0) return <EmptyState />
return <ComponentNameContent data={data} />
```

## Step 5 — Accessibility checklist

Before finishing, verify:
- [ ] Interactive elements use semantic HTML (`button`, not `div onClick`)
- [ ] Images have `alt` text
- [ ] Form inputs have associated `label` elements
- [ ] Color is not the only indicator of state (use icons or text too)
- [ ] Focus is visible and logical

## Step 6 — Performance: memo only when needed

Do NOT wrap every component in `memo`. Only use it when:
- The component is expensive to render AND
- Its parent re-renders frequently with the same props

```typescript
// Only if profiling shows unnecessary re-renders
export const ComponentName = memo(function ComponentName(props: ComponentNameProps) { ... })
```

## Step 7 — Create the test file

Create `ComponentName.test.tsx` alongside the component. Use the `write-frontend-tests` skill to fill it.
