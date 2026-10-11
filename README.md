# nuxt-skills

Concise agent skills for Awecode Nuxt projects, based on the patterns in `nt`, `ldt/is`, `edusanjal`, `thuprai`, and `da`.

| Skill | Covers |
|-------|--------|
| `nuxt-conventions` | Nuxt 4 layout, layers, config, runtimeConfig, code style, Tailwind v4 |
| `nuxt-data-fetching` | `useFetch` vs `$fetch`, state, errors, SEO |
| `nuxt-server-api` | Nitro routes, zod validation, Drizzle, auth wrappers, tasks |
| `nuxt-cloudflare` | Workers preset, wrangler, Hyperdrive, bindings, crons |
| `nuxt-ui` | Nuxt UI v4 forms, selects, overlays, icons |

## Install

Per project:

```sh
mkdir -p .cursor/skills && cp -r ../nuxt-skills/skills/* .cursor/skills/
```

For all projects:

```sh
ln -s ~/pro/nuxt-skills/skills/* ~/.cursor/skills/
```

Other agents (Claude Code, Codex): copy into `.claude/skills/` or `.agents/skills/`.
