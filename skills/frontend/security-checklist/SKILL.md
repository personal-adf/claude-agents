---
name: security-checklist
description: Runs a security review checklist on frontend code before committing. Use this before finalizing any PR that involves auth, user input, API calls, data rendering, or third-party dependencies.
---

First, use the `/read-frontend-spec` skill to load `/Engineering/Frontend/Seguridad`.

## Authentication & Tokens

- [ ] JWT tokens are stored in `httpOnly` cookies — not in `localStorage`, `sessionStorage`, or Zustand
- [ ] No token is passed as a query parameter in any URL (including WebSocket URLs)
- [ ] Refresh token logic goes through the Axios interceptor — not called manually in components
- [ ] OAuth flows use PKCE (`code_challenge_method=S256`) — not implicit flow
- [ ] Logout clears cookies server-side AND invalidates TanStack Query cache

## CSRF Protection

- [ ] All `POST`/`PUT`/`PATCH`/`DELETE` requests include `X-CSRF-Token` header via the Axios interceptor
- [ ] CSRF token is read from a `csrf` cookie — not from `localStorage`
- [ ] GraphQL mutations include `X-CSRF-Token` via `requestMiddleware`

## User Input

- [ ] All form inputs validated with Zod before submission
- [ ] No `eval()`, `new Function()`, or `setTimeout(string)` used anywhere
- [ ] No `dangerouslySetInnerHTML` used without `DOMPurify.sanitize()` wrapping the value
- [ ] No user-supplied values interpolated into GraphQL query strings — only typed variables

## Authorization (RBAC)

- [ ] Protected routes have a guard component that checks the user's role before rendering
- [ ] UI elements that trigger privileged actions are conditionally rendered based on role — not just hidden
- [ ] Role checks are also enforced server-side — frontend RBAC is UX only, not security

## Data Rendering

- [ ] All API responses validated with Zod before use
- [ ] No raw API data rendered directly into the DOM without parsing
- [ ] Error messages shown to users do not expose stack traces, internal paths, or server details

## Dependencies

- [ ] Run `npm audit` — no unaddressed high or critical vulnerabilities
- [ ] No new `npm install` of unlisted packages without updating the Tech Stack wiki page
- [ ] Any `--ignore-advisory` use has a written justification comment

## Logging

- [ ] No `console.log` with tokens, passwords, PII, or session IDs
- [ ] No sensitive data in error messages passed to `logError()`
- [ ] No credentials in environment variable names exposed to the frontend (`VITE_` prefix exposes them to the browser — only non-secret config goes there)

## Idle Timeout

- [ ] If the feature involves authenticated sessions, verify idle timeout is configured and resets on user activity
- [ ] Timeout triggers logout + redirect to login, not just a UI notification
