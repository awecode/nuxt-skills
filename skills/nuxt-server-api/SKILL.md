---
name: nuxt-server-api
description: Nitro server routes, zod validation, Drizzle ORM with Postgres, auth-guarded handlers, and scheduled tasks in Nuxt apps. Use when adding or editing files under server/ (api, utils, db, tasks, middleware) or writing database migrations.
---

# Nuxt Server API

## Routes

- File-based: `server/api/<path>/<name>.<method>.ts`, e.g. `leave-request/index.get.ts`, `leave-request/[id]/index.patch.ts`, `auth/[...all].ts`.
- One handler per file, default export. Keep business logic in `server/utils/` or `server/service/` so handlers stay thin.
- Return plain objects. Nitro serializes them, and `useFetch` infers the type on the client.

```ts
import { eq } from 'drizzle-orm'
import { z } from 'zod'
import { albums } from '~~/server/db/schema'

const params = z.object({ slug: z.string().min(1) })

export default defineEventHandler(async (event) => {
  const { slug } = await getValidatedRouterParams(event, params.parse)
  const db = useDb()
  const [row] = await db.select().from(albums).where(eq(albums.slug, slug)).limit(1)
  if (!row)
    throw createError({ statusCode: 404, statusMessage: 'Album not found' })
  return row
})
```

## Validation

- Always validate input: `readValidatedBody(event, schema.parse)`, `getValidatedQuery(event, schema.parse)`, `getValidatedRouterParams(event, schema.parse)`.
- Schemas shared with forms live in `shared/schemas/` and are imported by both `UForm` and the handler.
- Errors: `throw createError({ statusCode, statusMessage })`. If the project has `createAppError` (i18n keys), use that instead.

## Auth

- Do not reimplement session checks. Use the project's wrappers in `server/utils` or `layers/auth/server/utils` (e.g. `defineOrganizationHandler(handler, roles)`, `requireRoles(event, roles)`). They set `event.context.user` / `event.context.organization`.
- Scope every query by the tenant id from `event.context` (e.g. `organizationId`), never by an id from the request body alone.
- Auth library is better-auth, mounted at `server/api/auth/[...all].ts`.

## Database (Drizzle + Postgres)

- Get the client with the auto-imported `useDb()` (`server/utils/db.ts` or `layers/base/server/utils/db.ts`). Never create a new `drizzle()` elsewhere.
- Schema in `server/db/schema.ts` (layers may define their own `schema.ts` that the root re-exports). Drizzle uses `casing: 'snake_case'`: write camelCase TS keys, no manual column names.
- Prefer the query builder (`select/insert/update/delete` with `eq`, `and`, `inArray`) and `.returning()`. Use `db.transaction` for multi-table writes.
- Migrations: edit the schema, then `pnpm db:generate`, review the SQL, then `pnpm db:migrate`. Never hand-edit generated migration files or `meta/` snapshots.

## Tasks and caching

- Background jobs: `server/tasks/<group>/<name>.ts` with `defineTask`, enabled via `nitro.experimental.tasks`. Schedule in config: `nitro.scheduledTasks: { '0 * * * *': ['group:name'] }` (inside `$production` when cron should not run in dev).
- Cached public responses: set cache headers or tags with the project's helper (e.g. `setCachedResponseHeaders`) and purge on write. Do not cache anything user-specific.

## Server-side config

- `useRuntimeConfig(event)` inside handlers. Never hardcode secrets.
- `process.env` only in `server/utils/db.ts`-style bootstrap code and CLI scripts.
