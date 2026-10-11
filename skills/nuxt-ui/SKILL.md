---
name: nuxt-ui
description: Building interfaces with Nuxt UI v4 components (UForm, USelect, UTable, UModal, toasts, icons) and Tailwind v4. Use when writing or fixing Vue templates that use U* components, forms, icons, or theming in a Nuxt app.
---

# Nuxt UI v4

Check the version in `package.json` first. v4 docs: https://ui.nuxt.com/docs. Legacy apps on `@nuxt/ui` v2 (`thuprai/frontend`, `ldt/web`) use different prop names: do not copy v4 syntax into them.

## Forms

```vue
<template>
  <UForm :schema="leaveSchema" :state="state" @submit="onSubmit">
    <UFormField label="Reason" name="reason">
      <UInput v-model="state.reason" />
    </UFormField>
    <UButton type="submit" label="Save" />
  </UForm>
</template>

<script setup lang="ts">
import type { FormSubmitEvent } from '@nuxt/ui'
import { leaveSchema } from '#shared/schemas'

const state = reactive({ reason: '' })

async function onSubmit(e: FormSubmitEvent<typeof state>) {
  await $fetch('/api/leave', { method: 'POST', body: e.data })
}
</script>
```

- Use the same zod schema as the server handler. `UFormField` `name` must match the state key path.
- v4 uses `UFormField`, not `UFormGroup`.

## Select and radio

- `items` can be primitives (`['A', 'B']`) or `{ label, value }[]`. Other keys: set `label-key` / `value-key`.
- `v-model` holds the **value**, not the whole item object.
- `option-attribute` / `value-attribute` are v2 props and do nothing in v4.
- Items that load after mount: add a `:key` tied to `items.length` so the menu updates.
- Narrow trigger with long labels: `:ui="{ content: 'min-w-fit' }"`.

## Other components

- Customize via the `ui` prop or `app.config.ts` `ui: { ... }`, not by overriding internal classes with `!important`.
- Colors: `color="primary" | "neutral" | "error" | ...`, `variant="solid" | "outline" | "soft" | "ghost"`. Brand color maps to `primary` in `app.config.ts`.
- Toasts: `const toast = useToast()`, then `toast.add({ title, description, color })`.
- Overlays: `UModal` / `USlideover` with `v-model:open`. For programmatic modals use `useOverlay()`.
- Tables: `UTable` with `:data` and `:columns` (TanStack column defs, `accessorKey`, `header`, `cell`).

## Icons

- Iconify via `@nuxt/icon`. Use the collection already used in the file: `i-lucide-arrow-left` or `lucide:arrow-left`. Lucide is the default set.
- Install the collection locally (`@iconify-json/lucide`) instead of relying on the CDN.

## Color mode

- Most apps force light mode (`colorMode.preference: 'light'`). Still add `dark:` variants where the surrounding code does.
