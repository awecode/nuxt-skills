---
name: nuxt-conventions
description: Project structure, config, layers, and code style for Awecode Nuxt 4 apps (pnpm, Tailwind v4, @nuxt/eslint, no semicolons). Use when creating or editing files in a Nuxt project, adding modules, layers, runtimeConfig, or touching nuxt.config.ts.
---

# Nuxt Conventions

## Detect the project first

- Check `package.json` for the `nuxt` version. New work targets **Nuxt 4** (`app/` srcDir). Legacy Nuxt 3 apps (`thuprai/frontend`, `ldt/web`) keep root-level `pages/`, `components/`: do not migrate them unless asked.
- Package manager is **pnpm**. Never create `package-lock.json` or `yarn.lock`.
- After adding deps or layers run `pnpm nuxt prepare` (also `postinstall`) so `.nuxt/` types exist.
- Read an existing `AGENTS.md` in the repo and follow it over this skill.

## Layout (Nuxt 4)

```
app/            pages, components, composables, layouts, middleware, plugins, utils, app.config.ts
server/         api/, routes/, middleware/, plugins/, tasks/, utils/, db/ (schema.ts, migrations/)
shared/         code imported by both app and server (zod schemas, constants, types)
layers/<name>/  feature layers, each with its own nuxt.config.ts, app/, server/, shared/
public/
```

- Files under `layers/*` are auto-registered (Nuxt 4). Each layer config is minimal, usually `$meta: { name }` plus layer-specific `runtimeConfig` or `nitro.scheduledTasks`.
- Put a feature (pages + API + schema + components) in its own layer instead of spreading it across root dirs.
- Aliases: `~` = `app/`, `~~` = project root, `#shared`, `#server`, `#layers/<name>`. Prefer the alias style already used in the file.
- Auto-imports cover `app/composables`, `app/utils`, `server/utils`, `shared/utils`. Do not add manual imports for them. Import from `shared/schemas` etc. explicitly.

## nuxt.config.ts

- Environment overrides go in `$development` / `$production`, not `process.env.NODE_ENV` ternaries. Analytics scripts, `nitro.preset`, and image providers live in `$production`.
- Remote layers: `extends: [['github:awecode/<repo>#<tag>', { install: true }]]`. Pin a tag in production.
- `runtimeConfig`: secrets at top level, browser-safe values under `public`. Override with `NUXT_*` / `NUXT_PUBLIC_*` env vars. Never put secrets in `public`, and never read `process.env` in app code (use `useRuntimeConfig()`).
- Keep `compatibilityDate` as is; do not bump it casually.
- Heavy client deps that cause dev reload loops go in `vite.optimizeDeps.include`.

## Style

- `@nuxt/eslint` with `stylistic: { quotes: 'single', semi: false }`. 2-space indent, trailing commas, no semicolons.
- `eslint.config.mjs` uses `withNuxt(...)`. `vue/multi-word-component-names` is off.
- `<script setup lang="ts">` always. Template first, then script, then style.
- Run `pnpm lint:fix` (or `pnpm eslint . --fix`) after edits when the script exists.
- Tailwind v4 via `@tailwindcss/vite` and `app/assets/css/main.css`:

```css
@import 'tailwindcss';
@import '@nuxt/ui';
@source "../../../layers/**/*.{vue,ts}";
@plugin "@tailwindcss/typography";
```

Add an `@source` line for any layer or `shared/` folder that contains class names. Theme tokens go in `@theme`, not `tailwind.config.ts` (v4 projects).

## Don'ts

- No Pinia in new Nuxt 4 code. Use `useState` composables for shared state.
- No `axios`. Use `$fetch` / `useFetch`.
- No hand-edits in `.nuxt/`, `.output/`, or generated migrations.
