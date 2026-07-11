# Prisma 7: the new client generator and driver adapters

Prisma 7 changed how the client is generated and how it connects. If you're used to
`import { PrismaClient } from '@prisma/client'` and a `url` in the schema, a few things will surprise
you.

## What changed

- The generator is now `prisma-client` (not `prisma-client-js`) and writes to a path **you choose**.
- The runtime uses a WASM query compiler plus a **driver adapter** — you pass the DB connection when
  you construct the client, rather than through the schema.
- Config moved to `prisma.config.ts`.

## Schema

```prisma
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "postgresql"
}
```

The generated client lands in `src/generated/prisma` — **gitignore it** and regenerate in CI
(`npx prisma generate`). It is not `@prisma/client` anymore.

## prisma.config.ts

```ts
import 'dotenv/config'
import { defineConfig } from 'prisma/config'

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: { path: 'prisma/migrations' },
  datasource: { url: process.env.DATABASE_URL },
})
```

Install `dotenv` — the config loads `.env` itself now (the Prisma CLI no longer does it for you).

## The client singleton

The client needs a driver adapter — install `@prisma/adapter-pg` and `pg`:

```ts
import { PrismaPg } from '@prisma/adapter-pg'
import { PrismaClient } from '@/generated/prisma/client'

const connectionString = process.env.DATABASE_URL
if (!connectionString) throw new Error('DATABASE_URL is not set')

const createClient = () => new PrismaClient({ adapter: new PrismaPg({ connectionString }) })

const g = globalThis as unknown as { prisma?: ReturnType<typeof createClient> }
export const prisma = g.prisma ?? createClient()
if (process.env.NODE_ENV !== 'production') g.prisma = prisma
```

## Gotchas worth knowing up front

- **`prisma migrate dev` needs `CREATEDB`.** It creates a temporary shadow database; if your app's
  role can't create databases you get `P3014`. Fix: `ALTER ROLE myuser CREATEDB;`.
- **Non-interactive environments can't run `migrate dev`** (it prompts on warnings). In CI or a
  container, run `migrate dev` locally and commit the generated SQL, then apply with
  `prisma migrate deploy`.
- **Run `prisma generate` after install.** The client isn't in `node_modules`; it's generated into
  your source tree, so a fresh clone or CI job must generate it before typecheck/build.
