---
name: nuxt-conventions
description: Tech stack, project structure, config, layers, and code style for Awecode Nuxt apps (pnpm, Drizzle, SQLite/Postgres, Tailwind v4, Nuxt UI, @nuxt/eslint, no semicolons). Use when starting a Nuxt project, creating or editing files in one, choosing a database or library, adding modules or layers, or touching nuxt.config.ts.
---

# Nuxt Stack and Conventions

## General

- Use the latest Nuxt version and follow its conventions.
- When starting a fresh project, set `compatibilityDate` to today's date.
- Nuxt scaffolds `app.vue` with `<NuxtWelcome />`. Replace it with `<NuxtPage />`.
- Put environment overrides in `$development` / `$production`, not in `process.env.NODE_ENV` ternaries.
- Auto-imports cover `app/composables`, `app/utils`, `server/utils`, and `shared/utils`. Do not import from them manually.
- Use `useState` composables for shared state.
- Add heavy client deps that cause dev reload loops to `vite.optimizeDeps.include`.
- Do not hand-edit `.nuxt/`, `.output/`, or generated migrations.
- `process.env` only in `server/utils/db.ts`-style bootstrap code and CLI scripts.
- Prefer validating input on server API: `readValidatedBody(event, schema.parse)`, `getValidatedQuery(event, schema.parse)`, `getValidatedRouterParams(event, schema.parse)`.
- Schemas shared between server and client (API and forms) live in `shared/schemas/` and are imported by both `UForm` and the handler.
- Background jobs: `server/tasks/<group>/<name>.ts` with `defineTask`, enabled via `nitro.experimental.tasks`. Schedule in config: `nitro.scheduledTasks: { '0 * * * *': ['group:name'] }` (inside `$production` when cron should not run in dev).



## Tech Stack

- pnpm for package management (without corepack)
- SQLite for simple websites and small projects
- Postgres for information systems and larger projects
- Drizzle ORM
- Latest Tailwind CSS with the Vite plugin: [Nuxt install guide](https://tailwindcss.com/docs/installation/framework-guides/nuxt)
- Nuxt UI for information systems and larger websites
- S3 or S3-compatible object storage
- Lucide icons
- Zod

On Cloudflare Workers, production uses D1 in place of SQLite, and Postgres through Hyperdrive.

## Layers

- Files under `layers/*` are auto-registered. Keep each layer config minimal, usually `$meta: { name }` plus layer-specific `runtimeConfig` or `nitro.scheduledTasks`.
- Put each feature (pages, API, schema, components) in its own layer instead of spreading it across root directories.
- Remote layers: `extends: [['github:awecode/<repo>#<tag>', { install: true }]]`. Pin a tag in production.
- Aliases: `~` = `app/`, `~~` = project root, `#shared`, `#server`, `#layers/<name>`.



## Style

- `@nuxt/eslint` with `stylistic: { quotes: 'single', semi: false }`. 2-space indent, trailing commas, no semicolons.
- `eslint.config.mjs` uses `withNuxt(...)`. `vue/multi-word-component-names` is off.
- Always use `<script setup lang="ts">`. Order: template, script, style.
- Run `pnpm lint:fix` (or `pnpm eslint . --fix`) after edits when the script exists.
- Tailwind v4 via `@tailwindcss/vite` and `app/assets/css/main.css`:

```css
@import 'tailwindcss';
@import '@nuxt/ui';
@source "../../../layers/**/*.{vue,ts}";
@plugin "@tailwindcss/typography";
```

Drop the `@nuxt/ui` import in projects without Nuxt UI. Add an `@source` line for any layer or `shared/` folder that contains class names. Put theme tokens in `@theme`, not `tailwind.config.ts`. Install and use `@tailwindcss/typography` for content-driven sites.

## Page pattern

```vue
<script setup lang="ts">
const slug = useRoute().params.slug as string

const { data: album, error } = await useFetch(`/api/album/${encodeURIComponent(slug)}`)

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

- For reactive params, pass a ref, getter, or computed so the request refetches, e.g. `useFetch('/api/items', { query: { page } })` where `page` is a ref.
- Store persisted user preferences with `useCookie`.



## SEO and head

- On each page, use `useSeoMeta` with getters for reactive values. Use `useHead` only for `link`, `script`, and `htmlAttrs`.
- Keep site-wide defaults in `app.head` in `nuxt.config.ts`, usually with a `titleTemplate`.
- Add appropriate JSON-LD structured data to every public page, including a `BreadcrumbList`.



## Database (Drizzle + Postgres)

- Get the client with the auto-imported `useDb()` (`server/utils/db.ts` or `layers/base/server/utils/db.ts`). Never create a new `drizzle()` elsewhere.
- Schema in `server/db/schema.ts` (layers may define their own `schema.ts` that the root re-exports). Drizzle 0.x uses `casing: 'snake_case'`: write camelCase TS keys, no manual column names. Drizzle 1.0 and above use `snakeCase.table`.
- Prefer the query builder (`select/insert/update/delete` with `eq`, `and`, `inArray`) and `.returning()`. Use `db.transaction` for multi-table writes.
- Migrations: edit the schema, then `pnpm db:generate`, review the SQL, then `pnpm db:migrate`. Never hand-edit generated migration files or `meta/` snapshots.

## Nuxt UI

- Reuse Zod schema in forms and API to enable both client and server-side validation
- Nuxt UI v4+ uses `UFormField`, not `UFormGroup`.
- Set `label-key` / `value-key` in USelect components if needed.
- Narrow trigger with long labels: `:ui="{ content: 'min-w-fit' }"`.

