---
name: implement-form
description: Implements a form using React Hook Form and Zod — schema definition, FormField usage, server error mapping, and accessibility. Use this when building any user input form.
---

First, use the `/read-frontend-spec` skill to load `/Engineering/Frontend/Formularios`.

## Step 1 — Define the Zod schema

```typescript
import { z } from 'zod'
import { emailField, passwordField } from '@shared/validation/rules'

const loginSchema = z.object({
  email:    emailField,
  password: passwordField,
  remember: z.boolean().default(false),
})

type LoginFormData = z.infer<typeof loginSchema>
```

Use shared rules from `@shared/validation/rules` when they exist (`emailField`, `passwordField`, `nameField`, `phoneField`). Only write custom rules for domain-specific validations.

## Step 2 — Initialize useForm

```typescript
const {
  register,
  handleSubmit,
  formState: { errors, isSubmitting },
  setError,
} = useForm<LoginFormData>({
  resolver:      zodResolver(loginSchema),
  defaultValues: { email: '', password: '', remember: false },
  mode:          'onTouched',   // validate on blur first, then on change after first touch
})
```

Choose the right `mode`:
- `onSubmit` — simple forms where real-time feedback isn't needed
- `onTouched` — default choice for most forms
- `onChange` — only for fields needing immediate feedback (e.g., password strength)

## Step 3 — Build the form JSX

```tsx
<form onSubmit={handleSubmit(onSubmit)} noValidate>
  <FormField label="Email" error={errors.email?.message} required>
    <input
      type="email"
      autoComplete="email"
      aria-invalid={Boolean(errors.email)}
      {...register('email')}
    />
  </FormField>

  <FormField label="Password" error={errors.password?.message} required>
    <input
      type="password"
      autoComplete="current-password"
      aria-invalid={Boolean(errors.password)}
      {...register('password')}
    />
  </FormField>

  {errors.root && (
    <p role="alert" className="text-destructive text-sm">{errors.root.message}</p>
  )}

  <button type="submit" disabled={isSubmitting}>
    {isSubmitting ? 'Loading…' : 'Submit'}
  </button>
</form>
```

**Rules**:
- Always `noValidate` on the form — Zod handles validation, not the browser
- Always `aria-invalid` on inputs with errors
- Always `role="alert"` on error messages
- Never disable the submit button during typing — only during `isSubmitting`
- Always correct `autoComplete` on email/password fields

## Step 4 — Handle server errors

```typescript
const onSubmit = async (data: LoginFormData) => {
  try {
    await submitAction(data)
  } catch (error) {
    const apiError = normalizeError(error)
    if (apiError.details) {
      // Map server field errors to form fields
      Object.entries(apiError.details).forEach(([field, messages]) => {
        setError(field as keyof LoginFormData, { message: messages[0] })
      })
    } else {
      // General error not tied to a specific field
      setError('root', { message: apiError.message })
    }
  }
}
```

**Rule**: server errors must be mapped to specific fields with `setError`. A toast alone is not sufficient — the user must see the error next to the field.

## Step 5 — Accessibility final check

- [ ] Every input has an associated `<label>` (via `FormField`)
- [ ] `htmlFor` matches input `id` (handled by `FormField` component automatically)
- [ ] Error messages have `role="alert"`
- [ ] Inputs have `aria-describedby` pointing to their error element (handled by `FormField`)
- [ ] `type="password"` inputs have correct `autoComplete` value
