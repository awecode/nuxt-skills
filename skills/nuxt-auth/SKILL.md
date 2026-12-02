---
name: nuxt-auth
description: Authentication and authorization in Awecode Nuxt apps with better-auth through the awecode/nuxt-better-auth-layer extended from GitHub (magic link, admin, bearer). Covers installing the layer, customizing it with server/auth.options.ts, useServerAuth per request, session helpers, protecting API routes with middleware and handler wrappers, page protection with definePageMeta, the client useAuth composable, the auth schema, and env vars. Use when adding login, protecting pages or API routes, checking roles, touching server/auth.options.ts or the auth layer, or debugging sessions.
---

# Auth (better-auth layer)

## Install

Extend the layer from GitHub, pinned to its latest release tag (`git ls-remote --tags --refs https://github.com/awecode/nuxt-better-auth-layer`):

```ts
// nuxt.config.ts
export default defineNuxtConfig({
  extends: ['github:awecode/nuxt-better-auth-layer#<latest-tag>'],
})
```

```sh
pnpm add better-auth aws4fetch defu ufo
pnpm add -D auth
```

- Nuxt downloads the layer, but does not install its dependencies: the app installs them. Keep `better-auth` at the layer's version or newer.
- Upgrade by bumping the tag. Never edit the downloaded copy in `node_modules/.c12/`, and do not vendor the layer into `layers/auth`: a vendored copy misses layer fixes and needs hand merges. If the extension points below cannot do something, change the layer upstream.
- Default setup: magic link login (email and password off), plus the `admin` and `bearer` plugins. Emails go through Amazon SES via `aws4fetch`.
- Put project needs (extra plugins, social providers, roles, hooks, rate limits) in the app's `server/auth.options.ts`, not in the layer. Export better-auth options with `satisfies BetterAuthOptions`; the layer merges them in (alias `#auth-options`, restart dev after creating the file):
  - `plugins` go after the layer's, before `customSession`, and stay typed on `useServerAuth(event).api`.
  - `socialProviders` add to Google from env.
  - `hooks.before` runs before the layer's allowlist (normalize input there). `databaseHooks` run after the allowlist and admin-role hooks (a disallowed user never reaches them; `role` is already `admin` for admin emails).
  - Other options replace the layer's defaults.
- Add better-auth client plugins (such as `organizationClient()` for `organization()`) in the app's `app/auth.client.options.ts`, exporting client options with `satisfies BetterAuthClientOptions` (alias `#auth-client-options`, restart dev after creating it). They go after the layer's, and `useAuth().client` gets their methods. `customSession` types the session with the app's server plugins too, so `session.activeOrganizationId` is typed.
- Override layer pages and components by adding the same file to the app (`app/pages/login.vue`, `app/pages/auth/error.vue`, `app/components/MagicLinkLogin.vue`). App-specific API checks go in the app's own `server/middleware/`.
- Set the client IP source in `server/auth.options.ts`, or the rate limits do not hold. better-auth reads `x-forwarded-for` by default: a single spoofed value gives a new bucket per request, and a header a proxy appended to puts every client in one shared bucket. On Cloudflare (Workers): `advanced: { ipAddress: { ipAddressHeaders: ['cf-connecting-ip'] } }`. Behind your own proxy: `advanced: { ipAddress: { trustedProxies: ['<proxy IP or CIDR>'] } }`.
- Keep the layer's security choices:
  - Magic link tokens are stored hashed.
  - The email links to a confirm page, not the one-time GET verify URL, because mail scanners prefetch links and burn the token.
  - The session sent to the browser never contains `session.token`.

## Server: one auth instance per request

better-auth is built on top of `useDb(event)`, so it shares the request's database pool (see `nuxt-database`).

```ts
// the layer's server/utils/auth.ts
import { betterAuth } from 'better-auth'
import type { H3Event } from 'h3'
import type { Db } from '~~/server/utils/db'
import { createDbClient, useDb } from '~~/server/utils/db'
import { getAuthBaseURL } from './authBaseUrl'
import { createAuthConfig } from './auth.config'

export const createBetterAuth = (db: Db) => betterAuth({
  ...createAuthConfig(db),
  baseURL: getAuthBaseURL(),
})

// The better-auth CLI (`pnpm auth:generate`) imports this module outside Nitro.
const isAuthSchemaCommand = process.argv.some(arg => arg === 'generate')
export const auth = isAuthSchemaCommand
  ? createBetterAuth(createDbClient({ url: process.env.NUXT_DATABASE_URL }))
  : undefined!

// Pass the event when calling from code outside Nitro's async context,
// such as a Vue SSR plugin.
export const useServerAuth = (event: H3Event = useEvent()) => {
  event.context.betterAuth ??= createBetterAuth(useDb(event))
  return event.context.betterAuth
}

declare module 'h3' {
  interface H3EventContext {
    betterAuth?: ReturnType<typeof createBetterAuth>
  }
}
```

- `createAuthConfig(db)` takes the database as an argument and passes it to `drizzleAdapter(db, { provider, usePlural: true })`. It never calls `useDb()` itself. The provider is `pg` unless `NUXT_AUTH_DB_PROVIDER` is set; use `sqlite` on D1.
- The layer enables `nitro.experimental.asyncContext`, which `useEvent()` needs.
- `getAuthBaseURL()` uses `BETTER_AUTH_URL`, then `NUXT_PUBLIC_BASE_URL`, then `runtimeConfig.public.baseURL`, and throws if none is set. It never falls back to the request host, so magic links cannot point at a host the request chose.

## Session helpers

The layer's `server/utils/session.ts` (auto-imported):

| Helper | Result |
|--------|--------|
| `getAuthSession(event)` | Session or `null`. Cached on `event.context.auth`, so a request reads it once. |
| `getUser(event)` | User or `undefined` |
| `requireAuthenticated(event)` | Throws 401 without a session |
| `requireAdmin(event)` | Throws 401 without a session, 403 unless `user.role === 'admin'` |
| `defineAuthenticatedHandler(handler)` | Handler that runs `requireAuthenticated` first |
| `defineAdminHandler(handler)` | Handler that runs `requireAdmin` first |

`getAuthSession` calls `useServerAuth(event).api.getSession({ headers: event.headers, returnHeaders: true })` and forwards any refreshed `set-cookie` headers, so the browser's session cookie cache stays fresh.

## Protecting API routes

Protect routes with middleware first. Use handler wrappers for checks that depend on the route (roles, organization membership).

1. **Prefix rules in config.** The layer's `server/middleware/auth.ts` protects whole prefixes. `/api/account` covers `/api/account/...` but not `/api/account-requests`. A guest gets a 401 with `data.redirect` pointing at the login page.

   ```ts
   // nuxt.config.ts
   runtimeConfig: {
     auth: {
       authenticatedOnlyApiRoutes: '/api/account,/api/orders', // NUXT_AUTH_AUTHENTICATED_ONLY_API_ROUTES
       adminOnlyApiRoutes: '/api/autoadmin', // NUXT_AUTH_ADMIN_ONLY_API_ROUTES
     },
   },
   ```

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

3. **Handler wrappers for roles and ownership.** Build project wrappers on `getAuthSession`, following the same shape:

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

## Pages

Pages need login by default (`authRequiredByDefault: true`). The global route middleware reads `definePageMeta`:

```ts
definePageMeta({ auth: false }) // public page
definePageMeta({ auth: { only: 'guest' } }) // login page: signed-in users are redirected
definePageMeta({ auth: { redirectGuestTo: '/signup' } }) // custom redirect
```

```ts
// nuxt.config.ts
runtimeConfig: {
  public: {
    auth: {
      redirectUserTo: '/',
      redirectNewUserTo: '/',
      redirectErrorTo: '/auth/error',
      redirectGuestTo: '/login',
      authRequiredByDefault: true,
    },
  },
},
```

- Keep `authRequiredByDefault: true`, so a new page is private until marked public. A mostly public content site may turn it off (and mark private pages with `auth: true`), but only after the user confirms.
- Page protection is only for UX. The API must still be protected.

## Client

```ts
const { user, session, loggedIn, signIn, signOut, fetchSession, client } = useAuth()
```

- `user` and `session` are `useState` values filled on the server during SSR, so the first render already knows the user.
- Show login with the layer's `<MagicLinkLogin />` component. It sends a link and a one-time code the user can type.
- Role checks in the UI (`user.value?.role === 'admin'`) only hide controls. The server decides.
- With Tailwind, add the layer to the CSS sources: `@import "#layers/auth/app/assets/css/source.css";` in `main.css`.

## Schema

The auth tables (`users`, `sessions`, `accounts`, `verifications`) are generated into the app's `server/db/auth-schema.ts`, not the layer, because they depend on the app's database provider and plugins. `server/db/schema.ts` re-exports them (`export * from './auth-schema'`). Regenerate them after adding a better-auth plugin:

| Script | Command |
|--------|---------|
| `auth:generate` | `auth generate --config node_modules/.c12/<layer dir>/server/utils/auth.ts --output server/db/auth-schema.ts --yes && eslint --fix server/db/auth-schema.ts` |

`<layer dir>` is the downloaded layer, named like `github_awecode_nuxt_<hash>`. The hash changes with the tag, so update the script when bumping.

Then run `pnpm generate` and apply the migration (see `nuxt-database`). Install the better-auth CLI as a dev dependency (`pnpm add -D auth`).

## Env

| Variable | Use |
|----------|-----|
| `BETTER_AUTH_SECRET` | Signing secret. Required. Set as a Worker secret. |
| `BETTER_AUTH_URL` | Public origin, e.g. `https://example.com` |
| `NUXT_AUTH_DB_PROVIDER` | Drizzle adapter provider: `pg` (default), `sqlite` (SQLite or D1), or `mysql`. Set it in `.env` so the auth schema CLI sees it too. |
| `NUXT_AUTH_ALLOWED_DOMAINS`, `NUXT_AUTH_ALLOWED_EMAILS` | Who can log in (comma separated; an email matching either list passes). Required: nobody can log in until one is set. `*` allows everyone. Checked for every sign-in method. |
| `NUXT_AUTH_ADMIN_EMAILS` | Emails that get the admin role on sign-up, if the email is verified (new users only; existing users are not promoted). |
| `NUXT_AUTH_AUTHENTICATED_ONLY_API_ROUTES`, `NUXT_AUTH_ADMIN_ONLY_API_ROUTES` | Prefix rules |
| `NUXT_AUTH_MAGIC_LINK_SUBJECT` | Magic link email subject. Default "Log in to your account". |
| `NUXT_AUTH_MAGIC_LINK_EXPIRES_IN` | Seconds a magic link stays valid. Default 300. |
| `NUXT_SES_REGION`, `NUXT_SES_ACCESS_KEY_ID`, `NUXT_SES_SECRET_KEY`, `NUXT_SES_FROM_EMAIL` | Email sending |

`BETTER_AUTH_*` keep their own names (no `NUXT_` prefix) because better-auth reads them directly.

## Tests

The `bearer` plugin accepts a raw session token, so e2e tests can sign a user in by inserting a `users` row and a `sessions` row, then sending `Authorization: Bearer <token>`. No email round trip is needed. The prefix route rules accept the bearer token like the session cookie.
