# Real-time updates with SSE + Postgres LISTEN/NOTIFY

You want the browser to update the instant your data changes — without adding Redis, a message
broker, or a separate WebSocket server. If you're already on Postgres, you can get push updates with
`LISTEN`/`NOTIFY` and stream them to the browser over Server-Sent Events (SSE).

## The idea

1. When data changes on the server, call `pg_notify(channel, payload)`.
2. An SSE endpoint holds a **dedicated** Postgres connection that `LISTEN`s on that channel and
   forwards each notification to the client.
3. The browser subscribes with `EventSource` and reacts (e.g. re-fetches).

## 1. Emit a notification when data changes

```ts
// after writing your change (here through Prisma)
const payload = JSON.stringify({ organizationId, resourceId })
await prisma.$executeRaw`SELECT pg_notify('resource_events', ${payload})`
```

`pg_notify(text, text)` is the function form of `NOTIFY`; the second argument is a string payload —
keep it small (Postgres caps it at 8000 bytes). Send an id, not the whole record.

## 2. Stream it over SSE (Next.js App Router route handler)

Use the `pg` driver directly for the listener — you need a dedicated, long-lived connection, not a
pooled one.

```ts
import { Client } from 'pg'

export const dynamic = 'force-dynamic'

export async function GET(request: Request) {
  const client = new Client({ connectionString: process.env.DATABASE_URL })
  const encoder = new TextEncoder()

  const stream = new ReadableStream<Uint8Array>({
    async start(controller) {
      const send = (chunk: string) => {
        try {
          controller.enqueue(encoder.encode(chunk))
        } catch {
          // stream already closed
        }
      }

      await client.connect()
      await client.query('LISTEN resource_events')
      send('event: connected\ndata: ok\n\n')

      client.on('notification', (msg) => {
        if (msg.payload) send(`data: ${msg.payload}\n\n`)
      })

      const keepAlive = setInterval(() => send(': ping\n\n'), 25_000)

      request.signal.addEventListener('abort', async () => {
        clearInterval(keepAlive)
        client.removeAllListeners('notification')
        await client.end().catch(() => {})
        try {
          controller.close()
        } catch {
          // already closed
        }
      })
    },
  })

  return new Response(stream, {
    headers: {
      'content-type': 'text/event-stream',
      'cache-control': 'no-cache, no-transform',
      connection: 'keep-alive',
    },
  })
}
```

Two details that matter: the `: ping` comment keeps proxies from closing an idle connection, and
cleaning up on `request.signal` abort prevents leaked Postgres connections when clients disconnect.

## 3. Subscribe in the browser

```tsx
'use client'
import { useEffect } from 'react'
import { useRouter } from 'next/navigation'

export function LiveRefresh() {
  const router = useRouter()
  useEffect(() => {
    const source = new EventSource('/api/events')
    source.onmessage = () => router.refresh() // re-render server components
    return () => source.close()
  }, [router])
  return null
}
```

Debounce `router.refresh()` if notifications can arrive in bursts.

## The one big caveat

A `LISTEN` connection must stay open, so this needs a **persistent Node server** (`next start`, or a
Node host like Railway / Render / Fly). It does **not** work on short-lived serverless functions —
there, fall back to client polling or a hosted pub/sub. Note the trade-off in your deploy docs so it
isn't a surprise in production.
