# nuxt-skills

Agent skills for Awecode Nuxt 4 projects: our stack, conventions, and the code patterns we reuse across projects. They work with Claude Code, Cursor, Codex, and other agents that read `SKILL.md` files.

| Skill | Covers |
|-------|--------|
| `nuxt-conventions` | Core skill. New project, stack choices, config, layers, package scripts, code style, Tailwind v4, data fetching, forms, Nuxt UI, SEO and JSON-LD, sitemaps, background tasks, testing |
| `nuxt-database` | Drizzle on Postgres (Hyperdrive) or D1, `useDb` / `withDb` / `createDbClient`, schema per layer, ids, migrations, pagination, Drizzle 1.0 |
| `nuxt-auth` | better-auth through the `nuxt-better-auth-layer` extended from GitHub, customizing it, `useServerAuth`, API and page protection, autoadmin, Cloudflare Access as the login, auth schema, env |
| `nuxt-cloudflare` | Workers preset, `wrangler.jsonc`, `useCloudflareEnv`, KV (`useKv`), R2 and S3 storage, queues, cron triggers, secrets, deploy |
| `nuxt-ai` | `useAi` for Workers AI, `useVertex` for Gemini on Vertex (AI Gateway or express mode) and TTS, chat with TanStack AI, the `nuxt-tanstack-ai` chat UI |

`nuxt-conventions` applies to any Nuxt work. The others load when a task touches their topic. Longer examples live in each skill's `references/` folder and are read only when needed.

For UI work in web apps, also install the [Awecode design system](https://awecode.com/design-system) skills (`awecode-setup`, `awecode-ui`, `awecode-ui-review`) from [awecode/design-system](https://github.com/awecode/design-system):

```sh
npx skills add awecode/design-system
```

## Install

With the [skills CLI](https://github.com/vercel-labs/skills), which asks which agents to install for:

```sh
npx skills add awecode/nuxt-skills
```

Or by hand. Clone the repo once, anywhere:

```sh
git clone https://github.com/awecode/nuxt-skills.git
```

Then link the skills for every project, or copy them into one project:

| Agent | All projects | One project |
|-------|--------------|-------------|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| Cursor | `~/.cursor/skills/` | `.cursor/skills/` |
| Codex and others | `~/.agents/skills/` | `.agents/skills/` |

```sh
# All projects (Claude Code shown): updates arrive with `git pull`
mkdir -p ~/.claude/skills && ln -s "$PWD"/nuxt-skills/skills/* ~/.claude/skills/

# One project: run from the project root, replacing <path> with the clone
mkdir -p .claude/skills && cp -r <path>/nuxt-skills/skills/* .claude/skills/
```

## Editing

- Each skill is `skills/<name>/SKILL.md`. Its frontmatter (`name`, `description`) between the `---` lines is how agents find it. Keep it intact: some markdown formatters rewrite it, so exclude `skills/**/SKILL.md` from them.
- Keep skills project-independent: no project names or local paths.
- Write rules, not history. Put long code examples in `references/`.
