---
name: nuxt-data-fetching
description: Data fetching, state, errors, and SEO in Nuxt pages and components (useFetch, $fetch, useState, createError, useSeoMeta). Use when writing pages, components, or composables that load or mutate data, or set page meta.
---

# Nuxt Data Fetching

## Choose the right tool

| Situation | Use |
|-----------|-----|
| Load data during render (SSR + hydration) | `await useFetch('/api/...')` |
| Non-fetch async work during render | `await useAsyncData(key, () => ...)` |
| User actions (submit, delete, click) | `$fetch` |
| Non-blocking data below the fold | `useLazyFetch` or `useFetch(..., { lazy: true })` |

Never call `$fetch` at the top level of `<script setup>` for initial data: it runs twice (server and client) and does not hydrate.

## Page pattern

```vue
<script setup lang="ts">
const route = useRoute()
const slug = route.params.slug as string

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

- Reactive params: pass a getter or computed so it refetches, e.g. `useFetch('/api/items', { query: { page } })` with `page` a ref.
- Use `pick` or `transform` to trim large payloads that get serialized into the HTML.
- Keep `useFetch` keys unique if two calls hit the same URL with different meaning (`key: 'x'`).
- After a mutation, call `refresh()` from the `useFetch` result instead of refetching manually.

## Mutations

```ts
async function save() {
  try {
    await $fetch(`/api/organization/${slug}/leave-request`, { method: 'POST', body: state })
    toast.add({ title: 'Saved' })
    await refresh()
  }
  catch (err: any) {
    toast.add({ title: 'Error', description: err.data?.statusMessage ?? 'Something went wrong', color: 'error' })
  }
}
```

Reuse the project's wrapper if one exists (e.g. `useApi` in `app/composables/api.ts`).

## State

- Shared state: `useState('key', () => initial)` inside a composable in `app/composables/`. Never a module-level `ref` (it leaks between SSR requests).
- Persisted user prefs: `useCookie`.
- `localStorage`, `window`, `document`: only inside `onMounted` or `if (import.meta.client)`.

## SEO and head

- Per page: `useSeoMeta` with getters for reactive values. Use `useHead` only for `link`/`script`/`htmlAttrs`.
- Site-wide defaults live in `nuxt.config.ts` `app.head`, often with a `titleTemplate`.
- Page-level options (layout, middleware, auth): `definePageMeta`.

## Navigation

- Internal links: `<NuxtLink>`. Programmatic: `await navigateTo(path)`. External redirects: `navigateTo(url, { external: true })`.
- Some apps set `experimental.defaults.nuxtLink.trailingSlash: 'append'`; keep trailing slashes consistent with that.
