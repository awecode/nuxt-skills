---
name: nuxt-conventions
description: Core conventions for Awecode Nuxt 4 apps. Covers creating a new project (pnpm, nuxi init, ESLint, and only what the user asks for), the preferred choice for each piece of the stack when it is added, nuxt.config, layers, package scripts, code style, design rules (the Awecode design system for apps, brand guidelines and first-fold rules for websites, favicons), Tailwind v4, data fetching, forms, Nuxt UI, SEO and JSON-LD, background tasks, and testing. Use for any work in a Nuxt project. Load nuxt-database, nuxt-auth, nuxt-cloudflare, or nuxt-ai only when the task asks for a database, auth, Cloudflare, or AI.
---

# Nuxt Stack and Conventions

## New project

When the user asks to set up, init, or scaffold a Nuxt project, do this:

1. Scaffold with the minimal template and pnpm (without corepack):

   ```sh
   pnpm dlx nuxi@latest init <dir> -t minimal --packageManager pnpm
   ```

   Never use `-t ui`, even when Nuxt UI is wanted. That starter adds a landing page and extra icon packs. Add Nuxt UI to the minimal app instead.
2. Set `compatibilityDate` in `nuxt.config.ts` to today's date.
3. Replace `<NuxtWelcome />` in `app/app.vue` with a plain home page.
4. Change the `dev` script to `nuxt dev --host 0.0.0.0`.
5. Add ESLint: run `pnpm dlx nuxi@latest module add eslint`, then apply the config in [Code style](#code-style), add the `lint` and `lint:fix` scripts, and run `pnpm lint:fix`.
6. Add whatever else the user asked for (Nuxt UI, a database, Cloudflare, auth, ...), using the choice in [Stack](#stack) and loading the matching skill.

Add nothing beyond that: no other skills, packages, tests, or scripts the user did not ask for. List what could come next and ask which to add.

## Stack

Add a piece only when the task needs it or the user confirms. When it is added, use this choice:

- Latest Nuxt 4. pnpm for packages (without corepack).
- Database: Drizzle ORM. SQLite (D1 on Workers) for simple sites, Postgres for information systems and larger projects. See `nuxt-database`.
- CSS: Tailwind CSS v4 with the Vite plugin: [Nuxt install guide](https://tailwindcss.com/docs/installation/framework-guides/nuxt).
- Components: Nuxt UI for apps and larger sites.
- Icons: Lucide first (ships with Nuxt UI). `simple-icons` for brand logos Lucide lacks. Heroicons is the alternative set.
- Validation: Zod. Fonts: `@nuxt/fonts`. Images: `@nuxt/image`.
- File uploads: S3-compatible object storage (R2 on Workers).
- Hosting: Cloudflare Workers. See `nuxt-cloudflare`.
- Shared state with `useState`. No Pinia stores.



## Config

- When Nuxt UI is added, `app.vue` is:

```vue
<template>
  <UApp>
    <NuxtLayout>
      <NuxtPage />
    </NuxtLayout>
  </UApp>
</template>
```

- Put environment overrides in `$development` / `$production`, not in `process.env.NODE_ENV` ternaries.
- `runtimeConfig` groups map to `NUXT_*` env vars: `runtimeConfig.s3.bucketName` is `NUXT_S3_BUCKET_NAME`. Writing `process.env.NUXT_X ?? ''` as the default is allowed, except for secrets: `nuxt.config.ts` runs at build time, so the value is copied into the server bundle (on Cloudflare Pages, project secrets are also build variables). Give secrets an empty default; the `NUXT_*` env var still sets them at runtime. Once the project has env vars, keep a `.env.example` with every one.
- Auto-imports cover `app/composables`, `app/utils`, `server/utils`, and `shared/utils`. Do not import from them manually.
- Add heavy client deps that cause dev reload loops to `vite.optimizeDeps.include`.
- Do not hand-edit `.nuxt/`, `.output/`, or generated migrations.



## Layers

- Files under `layers/*` are auto-registered. Keep each layer's `nuxt.config.ts` minimal: `$meta: { name }` plus layer-specific `runtimeConfig` or `nitro.scheduledTasks`.
- Put each feature (pages, components, API, schema) in its own layer instead of spreading it across root directories.
- Aliases: `~` = `app/`, `~~` = project root, `#shared`, `#server`, `#layers/<name>`.
- Remote layers (e.g. `autoadmin`) are extended from GitHub, pinned to their latest release tag (`git ls-remote --tags --refs https://github.com/awecode/<repo>`). Never leave the tag off: that tracks the default branch and changes under you.

```ts
extends: [['github:awecode/autoadmin#<latest-tag>', { install: true }]],
```

- When working on a layer itself, you may point `$development.extends` at a local checkout of it instead. This is optional.



## Package scripts

Use these names. Add a script only when the current task uses it: adding tests adds `test`.


| Script        | Command                   |
| ------------- | ------------------------- |
| `dev`         | `nuxt dev --host 0.0.0.0` |
| `build`       | `nuxt build`              |
| `preview`     | `nuxt preview`            |
| `postinstall` | `nuxt prepare`            |
| `lint`        | `eslint .`                |
| `lint:fix`    | `eslint . --fix`          |
| `typecheck`   | `nuxt typecheck`          |
| `test`        | `vitest run`              |


Database scripts (`generate`, `migrate`, `migrate:d1`) are in `nuxt-database`. Cloudflare scripts (`preview:cf`, `deploy`) are in `nuxt-cloudflare`.

After edits, run `pnpm lint:fix` and `pnpm typecheck` when the scripts exist.

## Code style

- `@nuxt/eslint` in every project. 2-space indent, single quotes, no semicolons, trailing commas:

```ts
// nuxt.config.ts
eslint: { config: { stylistic: { quotes: 'single', semi: false } } },
```

```js
// eslint.config.mjs
// @ts-check
import withNuxt from './.nuxt/eslint.config.mjs'

export default withNuxt({
  rules: {
    'vue/multi-word-component-names': 'off',
  },
})
```

- `withNuxt(antfu({ ... }))` is also accepted. Follow the project's existing config.
- SFCs: `<script setup lang="ts">` first, then `<template>`, then `<style>`.
- Composables: one per file, named after it (`useConfirm.ts` exports `useConfirm`).
- Components: PascalCase, grouped in domain folders (`products/`, `orders/`). App chrome uses an `App` prefix (`AppHeader`, `AppFooter`).



## Design

- **Web apps and information systems** (dashboards, admin panels, internal tools): start from the Awecode design system at https://awecode.com/design-system (use the `awecode-setup` and `awecode-ui` skills when installed). It is a high-level recommendation, not a strict rule. Adapt it to the project (brand colors, fonts and other tokens in `@theme` and `app/app.config.ts`), and deviate where that gives a better user experience. If the page cannot be loaded, ask the user instead of guessing.
- **Websites** (company, marketing and content sites): follow the brand guidelines.
  - Do not waste the first fold: the main content or call to action should show without scrolling.
  - No eyebrow text (a small label above a heading) unless it says something the heading does not.
  - No subtitle or description under a page heading unless the reader needs it.
- **Favicon:** when adding the brand favicon, also replace `public/favicon.ico` from the Nuxt starter. Browsers request `/favicon.ico` on their own for anything without the app's HTML head (JSON, PDFs, images, server error pages), so they would still show the Nuxt icon.

## Styling

`app/assets/css/main.css` starts with `@import 'tailwindcss';`. Add the other lines only when their condition holds:

```css
@import 'tailwindcss';
@import '@nuxt/ui'; /* with Nuxt UI */
@source "../../../layers/**/*.{vue,ts}"; /* once layers/ has class names */
@plugin "@tailwindcss/typography"; /* content sites */
```

- Add an `@source` line for any layer or `shared/` folder that contains class names.
- Put theme tokens (brand color scale, fonts) in `@theme`, not `tailwind.config.ts`.
- Use `@tailwindcss/typography` for content-driven sites.
- Light-only apps disable color mode with `ui: { colorMode: false }` in `nuxt.config.ts`.
- Fonts: `@nuxt/fonts`. Declare the family in `@theme` (`--font-sans`) and let the module resolve it.



## Data fetching

```vue
<script setup lang="ts">
const route = useRoute()

const { data: album, error } = await useFetch(() => `/api/albums/${encodeURIComponent(route.params.slug as string)}`)

if (error.value) {
  throw createError({
    statusCode: error.value.statusCode ?? 404,
    statusMessage: error.value.statusMessage ?? 'Page not found',
    fatal: true,
  })
}

useSeoMeta({
  title: () => album.value?.title ?? 'Gallery',
  description: () => album.value?.description ?? '',
})
</script>
```

- Use `useFetch` (or `useAsyncData` for non-HTTP work) for reads in every app, including client-only dashboards. Never `await $fetch` at the top level of `<script setup>`: during SSR it runs on the server and again in the browser on hydration, its result is not in the payload, and the server call does not forward the user's cookies.
- For reactive params, pass a getter, ref, or computed so the request refetches: `useFetch('/api/items', { query: { page } })`.
- Wrap fetches reused across pages in a composable with an explicit `key`.
- Use `$fetch` for mutations, then `refresh()` the affected `useFetch`.
- Store persisted user preferences with `useCookie`.



## Forms and validation

- A Zod schema used by both a form and an API lives in `shared/schemas/` (or `layers/<name>/shared/schemas/`). Inline it when only one side uses it.
- Client: `<UForm :schema="schema" :state="state" @submit="onSubmit">` with `UFormField name="..."`.
- Server: validate every input with `readValidatedBody(event, schema.parse)`, `getValidatedQuery(event, schema.parse)`, and `getValidatedRouterParams(event, schema.parse)`.
- On failure, show a toast: `useToast().add({ title: 'Could not save', description: message, color: 'error' })`.



## Nuxt UI

- Nuxt UI v4 uses `UFormField`, not `UFormGroup`.
- `app/app.config.ts` sets `ui.colors.primary` (the brand color) and `ui.colors.neutral: 'neutral'` unless the design says otherwise. v4 inputs are `inline-flex` and shrink to content, so make them full width:

```ts
export default defineAppConfig({
  ui: {
    colors: { primary: 'brand', neutral: 'neutral' },
    input: { slots: { root: 'w-full' } },
    textarea: { slots: { root: 'w-full' } },
    select: { slots: { base: 'w-full' } },
    selectMenu: { slots: { base: 'w-full' } },
    formField: { slots: { root: 'w-full' } },
  },
})
```

- `USelect` / `USelectMenu`:
  - `v-model` holds the item's value, not the whole item object.
  - Set `label-key` / `value-key` when items are objects. Do not use the old `option-attribute` / `value-attribute`.
  - When items load after the first render, add `:key` tied to the items.
  - Long labels in a narrow trigger: `:ui="{ content: 'min-w-fit' }"`.
- Icons: `i-lucide-*` names. Brand logos: `i-simple-icons-*`.
- Confirm and prompt dialogs open through `useOverlay` and resolve to the answer. Use `UModal v-model:open` for other modals.

```ts
// app/composables/useConfirm.ts
import ConfirmModal from '~/components/ConfirmModal.vue'

export const useConfirm = () => {
  const modal = useOverlay().create(ConfirmModal)
  return async (props: InstanceType<typeof ConfirmModal>['$props']) =>
    Boolean(await modal.open(props).result)
}
```

`ConfirmModal.vue` wraps `UModal` and emits `close: [confirmed: boolean]`.

## SEO

- On each page, use `useSeoMeta` with getters for reactive values. Use `useHead` only for `link` (canonical), `script`, and `htmlAttrs`.
- Keep site-wide defaults in `app.head` in `nuxt.config.ts`, with a `titleTemplate`.
- Prefer a canonical URL on every page: the site URL (`runtimeConfig.public.siteUrl`) plus the path, without the query string or a trailing slash.
- Set Open Graph tags on every public page with `useSeoMeta`: `ogTitle`, `ogDescription`, `ogImage` (an absolute URL, 1200×630), `ogUrl` (the canonical URL), `ogType`, and `twitterCard: 'summary_large_image'`.
- Mark admin, login, account and other private pages `noindex`. For whole sections, prefer a `routeRules` header (`'/admin/**': { headers: { 'X-Robots-Tag': 'noindex' } }`), which also covers non-HTML responses; for single pages, `useSeoMeta({ robots: 'noindex' })`. Do not block them in `robots.txt` instead: a crawler that cannot fetch a page never sees its `noindex`.
- Prefer URLs without a trailing slash: in links, canonical URLs and sitemaps. Nuxt serves `/path/` and `/path` as the same page, so:
  - Set `experimental: { defaults: { nuxtLink: { trailingSlash: 'remove' } } }` in `nuxt.config.ts`, so `NuxtLink` never renders one.
  - Redirect `/path/` to `/path` with a 301. Nuxt has no setting for this; use a server middleware. Skip `/api/`, because a 301 turns a POST into a GET. (A Cloudflare Redirect Rule on the zone does the same at the edge, but lives outside the repo.)

    ```ts
    // server/middleware/trailing-slash.ts
    export default defineEventHandler((event) => {
      const url = getRequestURL(event)
      if (url.pathname.length > 1 && url.pathname.endsWith('/') && !url.pathname.startsWith('/api/'))
        // Collapse leading slashes too: `//evil.com/` must not become the protocol-relative `//evil.com`.
        return sendRedirect(event, `/${url.pathname.replace(/^\/+|\/+$/g, '')}${url.search}`, 301)
    })
    ```
- Prefer caching public pages: `routeRules` (`prerender` for pages that never change, `swr` or `isr` for pages that do), or the Cloudflare Workers Cache on Workers. Never cache a response that depends on the session; cache only routes whose output is the same for every visitor.
- Add JSON-LD to every public page. Write it by hand in `use<Entity>JsonLd` composables (no SEO module), emit it with `useHead({ script })`, and escape `<` so content cannot close the script tag. Follow the full example in [references/json-ld.md](references/json-ld.md).
- Emit a JSON-LD `BreadcrumbList` on every page with at least two levels (not the home page), even when the page shows no breadcrumbs. Show a visible breadcrumb (`UBreadcrumb`) only when the hierarchy helps users find their way, e.g. category > subcategory > product, or docs sections. Skip it on flat pages like home, about, or a single article.

- Sitemaps:
  - Static and prerendered sites: `@nuxtjs/sitemap` with `zeroRuntime: true`.
  - Large database-driven sites: a `sitemap` layer with a scheduled task (e.g. every 3 hours) that queries the database, builds a sitemap index plus child sitemaps (split at 20,000 URLs, or 1,000 for a Google News sitemap), and uploads them to R2 with `cache-control: public, max-age=3600`. They are served from the R2 public URL, not the Worker. `robots.txt` points to the index: `Sitemap: https://<r2-public-host>/sitemap/sitemap_index.xml`. Full code in [references/sitemap.md](references/sitemap.md).
- `robots.txt` is a static file in `public/`.



## Background tasks

- `server/tasks/<group>/<name>.ts` with `defineTask`, enabled with `nitro.experimental.tasks`.
- Schedule in config: `nitro.scheduledTasks: { '0 * * * *': ['group:name'] }`. Put it inside `$production` when the cron should not run in dev.
- On Workers, every cron also needs a Cron Trigger. The `nitro:config` hook in `nuxt-cloudflare` adds them from `scheduledTasks`.



## Testing

Vitest with `@nuxt/test-utils/e2e`, which builds the app once and runs it as a real server:

```ts
// test/e2e/app.test.ts
import { fileURLToPath } from 'node:url'
import { $fetch, setup } from '@nuxt/test-utils/e2e'
import { describe, expect, it } from 'vitest'

await setup({
  rootDir: fileURLToPath(new URL('../..', import.meta.url)),
  server: true,
  // @nuxt/test-utils cannot build with cloudflare-module (it fails on
  // __STATIC_CONTENT_MANIFEST), so tests build a Node server.
  nuxtConfig: { nitro: { preset: 'node-server' } },
})

describe('albums', () => {
  it('lists albums', async () => {
    expect(await $fetch('/api/albums')).toBeInstanceOf(Array)
  })
})
```

- Add `browser: true` (with `playwright-core`) only for tests that need a page.
- Point tests at a throwaway database through `setup({ env: { NUXT_DATABASE_URL: process.env.NUXT_TEST_DATABASE_URL } })`, never the dev database.
- Without Cloudflare bindings in tests, `useCloudflareEnv()` returns `{}`, so code falls back to `NUXT_DATABASE_URL`, local KV files, and the S3 API.

