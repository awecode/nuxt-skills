---
name: nuxt-cloudflare
description: Deploying Nuxt/Nitro to Cloudflare Workers with wrangler, Hyperdrive Postgres, KV, R2, D1, and cron triggers. Use when touching wrangler.toml, nitro.preset, Cloudflare bindings, deploy scripts, or debugging Worker-only runtime errors.
---

# Nuxt on Cloudflare Workers

## Config

```ts
export default defineNuxtConfig({
  $production: {
    nitro: { preset: 'cloudflare-module' },
  },
  nitro: {
    rollupConfig: { external: ['pg-native', 'cloudflare:sockets'] },
    cloudflare: {
      nodeCompat: true,
      deployConfig: true,
      wrangler: { triggers: { crons: ['0 * * * *'] } },
    },
  },
})
```

- Preset is `cloudflare-module` (Workers with static assets). Not Pages unless the project already uses it.
- `wrangler.toml` holds bindings and `[vars]`, with `compatibility_flags = ["nodejs_compat"]` and `main = ".output/server/index.mjs"`.
- Every `nitro.scheduledTasks` cron must also appear in `cloudflare.wrangler.triggers.crons`.

## Runtime rules

- Workers have no persistent process. **Do not cache a DB client in module scope.** Create it per request:

```ts
export function useDb() {
  const hyperdrive = process.env.HYPERDRIVE || globalThis.__env__?.HYPERDRIVE
  const url = hyperdrive?.connectionString ?? process.env.NUXT_DATABASE_URL
  return drizzle({ connection: { connectionString: url }, schema, casing: 'snake_case' })
}
```

- Bindings (`KV`, `R2`, `HYPERDRIVE`, `DB`) come from `event.context.cloudflare.env` in handlers. Wrap access in a `server/utils` helper with a local fallback for `nuxt dev`.
- No filesystem writes, no `child_process`, no native addons. Check new deps work on Workers before adding them. For S3/R2 signing use `aws4fetch`, not the AWS SDK.
- Long work after the response: `event.waitUntil(promise)`.
- CPU and subrequest limits apply. Batch DB queries, avoid N+1 loops.

## Commands

- Local Worker preview: `pnpm build && wrangler --cwd .output dev --local` (or the project's `preview:cf` script).
- Deploy: use the project's `deploy` / `cdeploy` / `deploy:prod` script. It usually runs migrations first. Never run `wrangler deploy` or remote D1 migrations without the user asking.
- Secrets: `wrangler secret put NAME`. Never commit them to `wrangler.toml` `[vars]`.
