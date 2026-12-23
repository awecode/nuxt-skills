---
name: nuxt-auth
description: Authentication and authorization in Awecode Nuxt apps with better-auth through the awecode/nuxt-better-auth-layer extended from GitHub (magic link, admin, bearer). Covers installing the layer, customizing it with server/auth.options.ts, useServerAuth per request, protecting API routes with middleware and handler wrappers, page protection, the auth schema, env vars, protecting autoadmin, and using Cloudflare Access as the login instead of the layer. Use when adding login, protecting pages or API routes, checking roles, touching server/auth.options.ts or the auth layer, or debugging sessions.
---

# Auth (better-auth layer)

The layer's [README](https://github.com/awecode/nuxt-better-auth-layer#readme) is the reference for its options, env vars, session helpers (`getAuthSession`, `requireAdmin`, `defineAdminHandler`, ...), page meta, `useAuth()`, components and the schema script. Read the README of the tag you pin. This skill holds the rules for using it.

## Install

Extend the layer from GitHub, pinned to its latest release tag (`git ls-remote --tags --refs https://github.com/awecode/nuxt-better-auth-layer`):

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['github:awecode/nuxt-better-auth-layer#<latest-tag>'],
})
```

- Nuxt downloads the layer, but does not install its dependencies: install the ones the README lists, plus the better-auth CLI (`pnpm add -D auth`). Keep `better-auth` at the layer's version or newer.
- Upgrade by bumping the tag. Never edit the downloaded copy in `node_modules/.c12/`, and do not vendor the layer into `layers/auth`: a vendored copy misses layer fixes and needs hand merges. If the extension points cannot do something, change the layer upstream.

## Customizing

- Put project needs (extra plugins, social providers, roles, hooks, rate limits) in the app's `server/auth.options.ts` (alias `#auth-options`), not in the layer. Client plugins go in `app/auth.client.options.ts` (alias `#auth-client-options`). Restart dev after creating either file.
- Merge order in `server/auth.options.ts`: `hooks.before` runs before the layer's allowlist (normalize input there); `databaseHooks` run after the allowlist and admin-role hooks, so a disallowed user never reaches them and `role` is already `admin` for admin emails. Options other than `plugins`, `socialProviders` and hooks replace the layer's defaults.
- The layer imports `server/auth.options.ts` once at startup, before runtime config can be read. Read runtime config inside getters or functions, never at the top level.
- Override layer pages and components by adding the same file to the app (`app/pages/login.vue`, `app/pages/auth/error.vue`, `app/components/MagicLinkLogin.vue`). When upgrading the layer, diff overridden files with its new versions and carry over fixes.
- Set the client IP source in `server/auth.options.ts`, or the rate limits do not hold. better-auth reads `x-forwarded-for` by default: a single spoofed value gives a new bucket per request, and a header a proxy appended to puts every client in one shared bucket. On Cloudflare Workers: `advanced: { ipAddress: { ipAddressHeaders: ['cf-connecting-ip'] } }`. Behind your own proxy: `advanced: { ipAddress: { trustedProxies: ['<proxy IP or CIDR>'] } }`.
- Keep the layer's security choices:
  - Magic link tokens are stored hashed.
  - The email links to a confirm page, not the one-time GET verify URL, because mail scanners prefetch links and burn the token.
  - The session sent to the browser never contains `session.token`.

## Server

- Get the instance with `useServerAuth(event)`. It builds one better-auth instance per request on `useDb(event)` (see `nuxt-database`), so auth shares the request's database client. Outside Nitro's async context (such as a Vue SSR plugin), pass the event explicitly.
- The app's `server/utils/db.ts` must export `Db`, `createDbClient({ url })` and `useDb(event)`; the layer imports them from `~~/server/utils/db`.
- The base URL comes from `BETTER_AUTH_URL`, then `NUXT_PUBLIC_BASE_URL`, and never from the request host, so magic links cannot point at a host the request chose.

## Protecting API routes

Protect routes with middleware first. Use handler wrappers for checks that depend on the route (roles, organization membership).

1. **Prefix rules in config** (`authenticatedOnlyApiRoutes`, `adminOnlyApiRoutes`; see the README). `/api/account` covers `/api/account/...` but not `/api/account-requests`.
2. **Hard-coded middleware for security-critical namespaces.** A missing env var must not open them. Normalize the path first, so another spelling cannot skip the check:

   ```ts
   // server/middleware/admin.ts
   export default defineEventHandler(async (event) => {
     const path = decodeURIComponent(getRequestURL(event).pathname)
       .replace(/\/+/g, '/')
       .toLowerCase()
     if (path === '/api/admin' || path.startsWith('/api/admin/'))
       await requireAdmin(event)
   })
   ```

3. **Handler wrappers for roles and ownership.** Build project wrappers on `getAuthSession`:

   ```ts
   // server/utils/roles.ts
   import type { EventHandler } from 'h3'

   export function defineRolesHandler(handler: EventHandler, roles: string[]) {
     return defineEventHandler(async (event) => {
       const session = await getAuthSession(event)
       if (!session)
         throw createError({ statusCode: 401, statusMessage: 'Unauthorized' })
       if (!roles.includes(session.user.role ?? ''))
         throw createError({ statusCode: 403, statusMessage: 'Forbidden' })
       return handler(event)
     })
   }
   ```

   Organization or workspace checks resolve the organization from the route, check membership and role, and store it on `event.context` for the handler.

- Always check that the record belongs to the user (or their organization) inside the handler. Route protection only proves who the user is.
- Unauthenticated is 401, authenticated but not allowed is 403.

## autoadmin

The [authentication guide](https://github.com/awecode/autoadmin/blob/main/docs/authentication.md) is the reference.

- autoadmin reads the user's role from `event.context.auth.user.role`, which the auth layer sets. Any other login works too if a server middleware sets it.
- A resource without `roles` is for the `admin` role only. Set `roles` when others need it, and `fileUploadRoles` when people who are not admins upload files.
- Never set `allowUnauthenticated` in an app that others can reach. For local work without a login, put `NUXT_AUTOADMIN_ALLOW_UNAUTHENTICATED=true` in `.env`.

With the auth layer:

- Protect the whole admin API: `runtimeConfig.auth.adminOnlyApiRoutes: '/api/autoadmin'`. `NUXT_AUTH_ADMIN_ONLY_API_ROUTES` replaces that list, so include the path there too if you set it.
- To let other roles in, list the path in `authenticatedOnlyApiRoutes` and set `adminOnlyApiRoutes` without it (`''` if nothing is left). Leaving `adminOnlyApiRoutes` out keeps the admin API admin only. The `roles` of each resource then decide.

## Cloudflare Access as the login

An internal admin can use Cloudflare Access instead of the auth layer. Access protects only the addresses listed in it, so the app also checks the token that Access adds to each request. A forgotten address then answers 403 instead of being open.

- List every private path of the app in the Access app, the API as well as the pages. For example, autoadmin needs `/admin` and `/api/autoadmin`.
- Keep `workers_dev` and `preview_urls` off (see `nuxt-cloudflare`).
- The team domain and AUD tag are not secrets: Access shows both in its login URL. Commit them, so a deploy cannot lose them. Recreating the Access app changes the AUD tag.
- Load data in pages with `useFetch`, or with `useRequestFetch()` in composables. A plain `$fetch` while rendering on the server drops the token, so the API answers 403.
- After deploying, check in a private window that a private page and a private API route ask for a login. Then log in and open a page that loads data.

### Apps with autoadmin

autoadmin checks the token on its own pages and API, and treats everyone Access lets in as an admin:

```ts
// nuxt.config.ts
runtimeConfig: {
  autoadmin: {
    cloudflareAccess: {
      teamDomain: 'https://<team>.cloudflareaccess.com',
      aud: '<AUD tag of the Access app>',
    },
  },
},
```

It does not check the app's other private API routes. Call this first in each of them:

```ts
// server/utils/requireAccess.ts
import type { H3Event } from 'h3'
import { verifyCloudflareAccessToken } from '#layers/autoadmin/server/utils/cloudflareAccess'

export async function requireAccess(event: H3Event) {
  if (import.meta.dev)
    return
  if (!await verifyCloudflareAccessToken(event))
    throw createError({ statusCode: 403, statusMessage: 'Forbidden' })
}
```

### Apps without autoadmin

Add `jose` and the middleware below, with the same paths in `privatePaths` as in the Access app. When you add a private path, add it in both places: one missing from both is open. Use the token header, not `ctx.access`: Workers with static assets, which Nuxt apps are, do not receive it.

```ts
// nuxt.config.ts
runtimeConfig: {
  access: {
    teamDomain: 'https://<team>.cloudflareaccess.com',
    aud: '<AUD tag of the Access app>',
  },
},
```

```ts
// server/middleware/access.ts
import { createRemoteJWKSet, jwtVerify } from 'jose'

// Every private path of this app, in lowercase. These two are examples.
const privatePaths = ['/dashboard', '/api/dashboard']

let jwks: ReturnType<typeof createRemoteJWKSet> | undefined

// Cloudflare Access is the login. Refuse private requests that did not come through it.
export default defineEventHandler(async (event) => {
  if (import.meta.dev)
    return

  const path = decodeURIComponent(getRequestURL(event).pathname)
    .replace(/\/+/g, '/')
    .toLowerCase()
  if (!privatePaths.some(prefix => path === prefix || path.startsWith(`${prefix}/`)))
    return

  const { teamDomain, aud } = useRuntimeConfig(event).access
  const token = getRequestHeader(event, 'cf-access-jwt-assertion')
  if (teamDomain && aud && token) {
    jwks ??= createRemoteJWKSet(new URL('/cdn-cgi/access/certs', teamDomain))
    const verified = await jwtVerify(token, jwks, { issuer: teamDomain, audience: aud }).catch(() => undefined)
    if (verified)
      return
  }

  throw createError({ statusCode: 403, statusMessage: 'Forbidden' })
})
```

## Pages

- Keep `authRequiredByDefault: true`, so a new page is private until marked public with `definePageMeta({ auth: false })`. A mostly public content site may turn it off (and mark private pages with `auth: true`), but only after the user confirms.
- Page protection and role checks in the UI (`user.value?.role === 'admin'`) are only for UX. The API must still be protected.

## Schema

The auth tables are generated into the app's `server/db/auth-schema.ts` (re-exported from `server/db/schema.ts`), because they depend on the app's database provider and plugins. Regenerate them with `pnpm auth:generate` after adding a better-auth plugin or bumping better-auth, then generate and apply the migration (see `nuxt-database`). The script points at the downloaded layer folder (`node_modules/.c12/github_awecode_nuxt_<hash>`), whose hash changes with the tag: update the script when bumping.

## Env

The README lists the `NUXT_AUTH_*`, `NUXT_PUBLIC_AUTH_*` and `NUXT_SES_*` variables. Also:

- `BETTER_AUTH_SECRET`: signing secret. Required. Set it as a Worker secret, never a plain variable.
- `BETTER_AUTH_URL`: public origin, e.g. `https://example.com`.
- These keep their own names (no `NUXT_` prefix) because better-auth reads them directly.
- Set `NUXT_AUTH_ALLOWED_EMAILS` or `NUXT_AUTH_ALLOWED_DOMAINS` (`*` for everyone): nobody can log in until one is set.
- Set `NUXT_AUTH_DB_PROVIDER` in `.env` (not only in `runtimeConfig`), so the schema CLI sees it too.

## Tests

The `bearer` plugin accepts a raw session token, so e2e tests can sign a user in by inserting a `users` row and a `sessions` row, then sending `Authorization: Bearer <token>`. No email round trip is needed. The prefix route rules accept the bearer token like the session cookie.
