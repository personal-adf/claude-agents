---
name: implement-realtime
description: Implements a WebSocket or SSE connection with reconnection logic, Zod message validation, and Zustand integration. Use this when a feature requires real-time data from the server.
---

First, use the `/read-frontend-spec` skill to load `/Engineering/Frontend/Tiempo-Real`.

## Step 1 — Choose the right protocol

| Need | Use |
|------|-----|
| Server pushes updates to client (notifications, feeds) | SSE — simpler, auto-reconnects, HTTP |
| Client must also send data in real time (chat, collaboration) | WebSocket |

## Step 2a — WebSocket: define message schema with Zod

```typescript
// src/shared/api/wsMessageSchema.ts
import { z } from 'zod'

export const wsMessageSchema = z.discriminatedUnion('type', [
  z.object({
    type:    z.literal('NOTIFICATION'),
    payload: z.object({
      id:       z.string().uuid(),
      message:  z.string(),
      severity: z.enum(['info', 'warning', 'error', 'success']),
    }),
  }),
  // add more message types here
])

export type WsMessage = z.infer<typeof wsMessageSchema>
```

**Rule**: every incoming WebSocket message must be validated with Zod before touching state. Reject malformed messages with a warning log.

## Step 2b — WebSocket: implement the hook

```typescript
// src/shared/hooks/useWebSocket.ts
export function useWebSocket(url: string, onMessage: (msg: WsMessage) => void) {
  const socketRef    = useRef<WebSocket | null>(null)
  const attemptsRef  = useRef(0)
  const isMountedRef = useRef(true)
  const MAX_ATTEMPTS = 5

  const connect = useCallback(() => {
    if (!isMountedRef.current || attemptsRef.current >= MAX_ATTEMPTS) return
    socketRef.current = new WebSocket(url)

    socketRef.current.onopen  = () => { attemptsRef.current = 0 }
    socketRef.current.onmessage = (event) => {
      try {
        const parsed = wsMessageSchema.safeParse(JSON.parse(event.data as string))
        if (parsed.success) onMessage(parsed.data)
        else console.warn('[WS] Unexpected message:', parsed.error.issues)
      } catch { console.error('[WS] Parse error') }
    }
    socketRef.current.onclose = (e) => {
      if (!isMountedRef.current || e.code === 1000) return
      attemptsRef.current++
      const delay = Math.min(1000 * 2 ** attemptsRef.current, 30_000)
      setTimeout(connect, delay)  // exponential backoff
    }
  }, [url, onMessage])

  useEffect(() => {
    isMountedRef.current = true
    connect()
    return () => {
      isMountedRef.current = false
      socketRef.current?.close(1000, 'unmount')  // ← cleanup is mandatory
    }
  }, [connect])
}
```

## Step 2c — SSE: implement the hook

```typescript
export function useSSE<T>(url: string, onMessage: (data: T) => void) {
  useEffect(() => {
    const es = new EventSource(url, { withCredentials: true })
    es.onmessage = (event) => {
      try { onMessage(JSON.parse(event.data as string) as T) }
      catch { console.error('[SSE] Parse error') }
    }
    return () => es.close()  // ← cleanup is mandatory
  }, [url])
}
```

## Step 3 — Connect to Zustand store

```typescript
// Dispatch messages to the appropriate store
export function dispatchWsMessage(msg: WsMessage) {
  if (msg.type === 'NOTIFICATION') {
    useNotificationStore.getState().addNotification(msg.payload)
  }
}

// Usage in a component or provider:
useWebSocket(WS_URL, dispatchWsMessage)
```

## Step 4 — Authentication

```typescript
// ✅ Correct — authenticate via first message after connect
socketRef.current.onopen = () => {
  socketRef.current?.send(JSON.stringify({ type: 'AUTH', token: getAuthToken() }))
}

// ❌ Prohibited — token in URL
new WebSocket(`wss://api.example.com/ws?token=${token}`)
```

## Step 5 — Cleanup checklist

- [ ] WebSocket `close(1000, 'unmount')` called in `useEffect` cleanup
- [ ] EventSource `close()` called in `useEffect` cleanup
- [ ] `isMountedRef` guards prevent reconnect after unmount
- [ ] No WebSocket or EventSource instantiated directly inside a component — always via a hook
