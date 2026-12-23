---
name: nuxt-cloudflare
description: Deploying Awecode Nuxt apps to Cloudflare Workers. Covers the cloudflare-module preset, wrangler.jsonc, bindings through useCloudflareEnv, KV with useKv, R2 and S3 object storage, Hyperdrive and D1 bindings, queues, cron triggers, secrets, Worker runtime limits, preview and deploy scripts, and opening the preview and Local Explorer from another machine (LAN or Tailscale). Use when touching wrangler config, nitro.preset, Cloudflare bindings, KV, R2, queues, crons, deploy scripts, or debugging errors that only happen on Workers.
---

# Nuxt on Cloudflare Workers

## Config

```ts
// nuxt.config.ts
import { fileURLToPath } from 'node:url'

export default defineNuxtConfig({
  nitro: {
    // Top level, not in $production: `nuxt dev` then gets local bindings
    // (KV, D1, R2, Hyperdrive) emulated by wrangler.
    preset: 'cloudflare-module',
    cloudflare: {
      deployConfig: true,
      nodeCompat: true,
    },
    rollupConfig: {
      external: ['pg-native', 'cloudflare:sockets'],
    },
    experimental: {
      asyncContext: true,
      tasks: true,
    },
  },
  $production: {
    nitro: {
      entry: fileURLToPath(new URL('./server/cloudflare-entry.ts', import.meta.url)),
    },
  },
  hooks: {
    // Workers only runs a scheduled task when a Cron Trigger with the same
    // expression exists, and Nitro does not add them. Build the list from
    // every scheduledTasks key, including layers and $production.
    'nitro:config'(nitroConfig) {
      nitroConfig.cloudflare ??= {}
      nitroConfig.cloudflare.wrangler ??= {}
      nitroConfig.cloudflare.wrangler.triggers = { crons: Object.keys(nitroConfig.scheduledTasks ?? {}) }
    },
  },
})
```

- Spell the preset `cloudflare-module`. `nitro.preset` wins over `NITRO_PRESET`, so do not set the env var in scripts.
- `deployConfig: true` makes the build write `.output/server/wrangler.json`. It merges `wrangler.jsonc` with `nitro.cloudflare.wrangler` and sets `main`, `assets`, and `nodejs_compat` itself. Do not set `main` or `assets` in `wrangler.jsonc`.
- If the deploy reads a wrangler file of its own instead of the generated `.output/server/wrangler.json` (a build command that copies `wrangler.<env>.toml` to `wrangler.toml`, or Pages), that file must list `nodejs_compat`. Without it, pages render but server routes that need the request context fail with "Nitro request context is not available" (auth is usually the first to break).
- Nitro does not create Cron Triggers from `scheduledTasks`. The `nitro:config` hook above does, so a new task only needs its `scheduledTasks` entry. Do not also list `triggers` in `wrangler.jsonc`: the two lists are merged, which duplicates crons.
- Wrangler must be a dev dependency: `nuxt dev` uses it for local bindings.
- pnpm 11 and later block dependency build scripts, which wrangler's `workerd` needs. Run `pnpm approve-builds`, or allow it in `pnpm-workspace.yaml`:

  ```yaml
  allowBuilds:
    workerd: true
  ```

### wrangler.jsonc

New projects use `wrangler.jsonc`. Existing `wrangler.toml` projects keep toml.

```jsonc
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "<worker-name>",
  // Keep vars set in the dashboard on deploy
  "keep_vars": true,
  "compatibility_flags": ["nodejs_compat"],
  // Only the custom domain serves the app
  "workers_dev": false,
  "preview_urls": false,
  // "observability": { "enabled": true },
  "kv_namespaces": [{ "binding": "KV", "id": "<kv-id>" }],
  "r2_buckets": [{ "binding": "R2", "bucket_name": "<bucket>" }]
  // Hyperdrive and D1: see nuxt-database
}
```

- `workers_dev` and `preview_urls` stay `false`: those addresses skip the Access rules, firewall and rate limits set on the custom domain. Set them in this file, not in the dashboard. Without `workers_dev: false` (or a `routes` entry), the next deploy turns `workers.dev` back on.
- Until the project has a custom domain, `workers_dev` can be `true`, but then the app needs its own login on everything private.
- If the team needs preview addresses, set `preview_urls: true` and put them behind Cloudflare Access (Worker > Access > "Previews only").

### Custom entry

Workers Assets gives 404s the same year-long `Cache-Control` as real files, so a `/_nuxt/` chunk requested during a deploy can stay a 404 in browsers. Wrap Nitro's entry.

Add `nitropack` as a direct dependency (`pnpm add nitropack`, same major as Nuxt's): pnpm does not hoist it, so the import below does not resolve or typecheck without it. Nitro's handler uses the `@cloudflare/workers-types` `Request`, `Headers`, and `Response`, which clash with the DOM types, hence the casts:

```ts
// server/cloudflare-entry.ts
import nitroWorker from 'nitropack/presets/cloudflare/runtime/cloudflare-module'

const fetchWorker = nitroWorker.fetch

// Nitro's Worker entry, except a missing `/_nuxt/*` file is never cached.
export default {
  ...nitroWorker,
  async fetch(request: Request, env: unknown, context: unknown) {
    if (!fetchWorker)
      throw new Error('Nitro Worker fetch is missing')

    const response = await fetchWorker(request as never, env as never, context as never)
    if (response.status !== 404 || !new URL(request.url).pathname.startsWith('/_nuxt/'))
      return response

    const headers = new Headers(response.headers as unknown as HeadersInit)
    headers.set('Cache-Control', 'no-store')
    return new Response(response.body as BodyInit | null, { status: 404, headers })
  },
}
```

## Bindings

Bindings are objects. They are on `event.context.cloudflare.env` during a request and on `globalThis.__env__` in every handler (requests, crons, queues). They are never on `process.env`.

Read them through one helper:

```ts
// server/utils/cloudflare.ts
import type { Ai, D1Database, Hyperdrive, KVNamespace, Queue, R2Bucket } from '@cloudflare/workers-types'
import type { H3Event } from 'h3'

// Every binding is optional: callers check the one they need and throw a
// clear error, and code that does not need Cloudflare still runs in Node.
export interface CloudflareEnv {
  HYPERDRIVE?: Hyperdrive
  DB?: D1Database
  KV?: KVNamespace
  R2?: R2Bucket
  JOBS_QUEUE?: Queue
  AI?: Ai
}

export function useCloudflareEnv(event?: H3Event): CloudflareEnv {
  return event?.context.cloudflare?.env
    ?? (globalThis as { __env__?: CloudflareEnv }).__env__
    ?? {}
}
```

- Add each binding in `wrangler.jsonc` to `CloudflareEnv`, with the same name.
- `@cloudflare/workers-types` is a dev dependency.
- Pass the event when you have one: `useCloudflareEnv(event)`.

## KV

```ts
// server/utils/kv.ts
import { createStorage } from 'unstorage'
import cloudflareKVBindingDriver from 'unstorage/drivers/cloudflare-kv-binding'
import cloudflareKVHTTPDriver from 'unstorage/drivers/cloudflare-kv-http'
import fsDriver from 'unstorage/drivers/fs'

export type KvBackend = 'binding' | 'http' | 'fs'

let fsFallback: ReturnType<typeof createStorage> | undefined

// The binding on Workers and in `nuxt dev`. The HTTP API when only
// credentials are set (scripts, Node). Local files when neither is.
export function resolveKvBackend(): KvBackend {
  if (useCloudflareEnv().KV)
    return 'binding'
  const { accountId, token, kvNamespaceId } = useRuntimeConfig().cloudflare
  if (accountId && token && kvNamespaceId)
    return 'http'
  return 'fs'
}

export function useKv() {
  const backend = resolveKvBackend()

  if (backend === 'binding')
    return createStorage({ driver: cloudflareKVBindingDriver({ binding: useCloudflareEnv().KV! }) })

  if (backend === 'http') {
    const { accountId, token, kvNamespaceId } = useRuntimeConfig().cloudflare
    return createStorage({
      driver: cloudflareKVHTTPDriver({ accountId, namespaceId: kvNamespaceId, apiToken: token }),
    })
  }

  fsFallback ??= createStorage({ driver: fsDriver({ base: '.data/kv' }) })
  return fsFallback
}

export type Kv = ReturnType<typeof useKv>
```

```ts
// nuxt.config.ts
runtimeConfig: {
  // For the KV HTTP API only. Not needed with the binding.
  cloudflare: {
    accountId: '', // NUXT_CLOUDFLARE_ACCOUNT_ID
    token: '', // NUXT_CLOUDFLARE_TOKEN
    kvNamespaceId: '', // NUXT_CLOUDFLARE_KV_NAMESPACE_ID
  },
},
```

Keys live in one place, named `domain:qualifier`:

```ts
// shared/kvKeys.ts
export const KV_KEYS = {
  mostReadLatest: 'most-read:latest',
  weatherLatest: 'weather:latest',
  variation: (slug: string) => `variation:${slug}`,
} as const
```

- Use KV for data that is read often and written rarely: cron results, cached API responses, small config. Not for data that needs queries or transactions.
- Store JSON with `setItem(key, value)` and read with `getItem<T>(key)`. Return a safe default when a key is missing.
- A typical pattern: a scheduled task writes, requests only read.
- KV is eventually consistent (a write can take up to 60 seconds to show elsewhere) and allows about one write per second per key. Do not use it for counters or read-after-write flows.
- Expiring keys: `setItem(key, value, { ttl: seconds })`, at least 60.
- The file fallback is for local Node only (scripts, tests). On Workers, a missing `KV` binding means a broken config, and file writes fail.
- `.data/` is gitignored.

## Object storage (R2 and S3)

- On Workers, use the R2 binding. Fall back to the S3 API (signed with `aws4fetch`, never the AWS SDK) when there is no binding.
- Config: `runtimeConfig.s3 { accessKey, secretKey, bucketName, endpointUrl, region, publicUrl }` from `NUXT_S3_*`. `publicUrl` is needed either way.
- Never overwrite a key. Pick a free name (`photo.jpg`, `photo-1.jpg`, ...) and serve it with `Cache-Control: public, max-age=31536000, immutable`.
- Full code: [references/object-storage.md](references/object-storage.md).

## Queues

Produce from a handler, consume in a Nitro plugin:

```ts
// Producer
await useCloudflareEnv(event).JOBS_QUEUE!.send({ type: 'resize', key })
```

```ts
// server/plugins/queue.ts
import type { MessageBatch } from '@cloudflare/workers-types'

export default defineNitroPlugin((nitroApp) => {
  nitroApp.hooks.hook('cloudflare:queue', async ({ batch }: { batch: MessageBatch }) => {
    await withDb(async (db) => {
      for (const message of batch.messages) {
        try {
          await handleJob(db, batch.queue, message.body)
          message.ack()
        }
        catch (error) {
          console.error('Queue job failed', { queue: batch.queue, id: message.id, attempt: message.attempts, error })
          message.retry({ delaySeconds: Math.min(2 ** message.attempts, 300) })
        }
      }
    })
  })
})
```

- Declare producers and consumers in `wrangler.jsonc`. Give each consumer `max_retries` and a `dead_letter_queue`.
- Jobs must be safe to run twice.
- Queue consumers have no request event, so use `withDb` on Postgres, or `useDb()` on D1 (see `nuxt-database`).

## Runtime rules

- No filesystem writes, `child_process`, or native addons. Check a new dependency runs on Workers before adding it.
- Do not cache a Postgres client in module scope (see `nuxt-database`).
- Work that may finish after the response: `event.waitUntil(promise)`.
- CPU time and subrequests per request are limited (see `nuxt-database` for avoiding N+1 queries).

## Env and secrets

- Text config is `NUXT_*` env vars. Locally in `.env`, in production as Worker vars or secrets.
- Secrets: `wrangler secret put NAME`. Never put them in `wrangler.jsonc` `vars`.
- `keep_vars: true` keeps vars set in the dashboard when deploying.

## Scripts

| Script | Command |
|--------|---------|
| `preview:cf` | `nuxt build && wrangler dev -c .output/server/wrangler.json --persist-to .wrangler/state` |
| `deploy` | `nuxt build && wrangler deploy -c .output/server/wrangler.json` |

- Point wrangler at the generated `.output/server/wrangler.json`, which has the built Worker, assets, and merged config. The root `wrangler.jsonc` alone is not deployable.
- `--persist-to .wrangler/state` makes the preview use the same local D1, KV, and R2 data as `nuxt dev` and local migrations. Without it, wrangler keeps a separate copy under `.output/server/.wrangler`.
- Add `.wrangler/` to `.gitignore`. It holds that local data, and the Nuxt starter's `.gitignore` does not list it.
- `preview:cf` also serves Local Explorer (`/cdn-cgi/local/explorer`) for the local data. It only works from localhost. To open the preview and explorer from another machine (LAN or Tailscale), follow [references/remote-preview.md](references/remote-preview.md).
- Run migrations separately (see `nuxt-database`).
- Never run `deploy`, `wrangler deploy`, or remote migrations unless the user asks.
