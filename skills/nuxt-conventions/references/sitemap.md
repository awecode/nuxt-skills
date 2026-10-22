# Sitemap layer for database-driven sites

Use this pattern when a site has too many database pages to prerender. Static and prerendered sites use `@nuxtjs/sitemap` with `zeroRuntime: true` instead.

How it works:

- A scheduled task queries the database, builds the XML, and uploads it to R2. Requests never build sitemaps.
- Files are served from the R2 public URL (CDN), not from the Worker.
- One sitemap index points at child sitemaps. Large child sitemaps are split into numbered files (Google allows 50,000 URLs per file; 20,000 keeps files small). A Google News sitemap allows at most 1,000 entries and only covers the last 2 days.
- Collectors are the only project-specific part. Everything else is generic.

```
layers/sitemap/
├── nuxt.config.ts                 # cron schedule
├── shared/schedule.ts             # SITEMAP_REFRESH_CRON
├── scripts/sitemap-generate.ts    # writes the XML locally for checking
└── server/
    ├── tasks/sitemap/refresh.ts   # Nitro task: sitemap:refresh
    └── utils/
        ├── sitemapUrls.ts         # XML builders, chunking, origins
        ├── sitemapCollect.ts      # database queries (project-specific)
        └── sitemapPublish.ts      # build and upload
```

R2 keys (under `sitemap/`):

| Key | Contents |
|-----|----------|
| `sitemap/sitemap_index.xml` | Index of the child sitemaps |
| `sitemap/articles.xml` | Main content (`articles-1.xml`, `articles-2.xml`, ... over 20,000) |
| `sitemap/news.xml` | Optional Google News sitemap (`news-1.xml`, ... over 1,000) |
| `sitemap/tags.xml` | Tag pages |
| `sitemap/pages.xml` | Static and listing pages |

Env:

- `NUXT_PUBLIC_BASE_URL`: site origin for page `<loc>` URLs.
- `NUXT_R2_PUBLIC_URL`: R2 public origin for the index and child sitemap URLs.

Both are read from `process.env` so the local script works outside Nuxt.

## Schedule

```ts
// layers/sitemap/shared/schedule.ts
/** Every 3 hours at minute 0 UTC. */
export const SITEMAP_REFRESH_CRON = '0 */3 * * *' as const
```

```ts
// layers/sitemap/nuxt.config.ts
import { SITEMAP_REFRESH_CRON } from './shared/schedule'

export default defineNuxtConfig({
  $meta: {
    name: 'sitemap',
  },
  $production: {
    nitro: {
      scheduledTasks: {
        [SITEMAP_REFRESH_CRON]: ['sitemap:refresh'],
      },
    },
  },
})
```

On Workers, also add `SITEMAP_REFRESH_CRON` to the cron triggers (see `nuxt-cloudflare`). The R2 bucket needs a binding named `R2` and a public URL.

## XML builders

```ts
// layers/sitemap/server/utils/sitemapUrls.ts
export type SitemapEntry = {
  loc: string
  lastmod?: string
}

export type NewsSitemapEntry = {
  loc: string
  title: string
  publicationDate: string
}

export const SITEMAP_R2_PREFIX = 'sitemap'
export const SITEMAP_INDEX_KEY = `${SITEMAP_R2_PREFIX}/sitemap_index.xml`
export const SITEMAP_CHUNK_SIZE = 20000
/** Google News allows at most 1,000 `<news:news>` entries per sitemap file. */
export const SITEMAP_NEWS_CHUNK_SIZE = 1000
/** Only articles published within this window belong in the news sitemap. */
export const SITEMAP_NEWS_MAX_AGE_MS = 2 * 24 * 60 * 60 * 1000

export const NEWS_PUBLICATION_NAME = 'Site Name'
export const NEWS_PUBLICATION_LANGUAGE = 'en'

function requiredOrigin(name: string): string {
  const raw = process.env[name] || ''
  if (!raw.trim())
    throw new Error(`${name} is not set`)
  return raw.trim().replace(/\/$/, '')
}

export const siteOrigin = () => requiredOrigin('NUXT_PUBLIC_BASE_URL')
export const r2PublicOrigin = () => requiredOrigin('NUXT_R2_PUBLIC_URL')

function absoluteUrl(path: string): string {
  if (path.startsWith('http'))
    return path
  return `${siteOrigin()}${path.startsWith('/') ? path : `/${path}`}`
}

export function toSitemapEntry(path: string, lastmod?: Date | string | null): SitemapEntry {
  const loc = absoluteUrl(path)
  if (!lastmod)
    return { loc }

  const date = lastmod instanceof Date ? lastmod : new Date(lastmod)
  if (Number.isNaN(date.getTime()))
    return { loc }

  return { loc, lastmod: date.toISOString() }
}

export function toNewsSitemapEntry(
  path: string,
  title: string,
  publishedAt: Date | string,
): NewsSitemapEntry | null {
  const date = publishedAt instanceof Date ? publishedAt : new Date(publishedAt)
  if (Number.isNaN(date.getTime()))
    return null

  const trimmedTitle = title.trim()
  if (!trimmedTitle)
    return null

  return {
    loc: absoluteUrl(path),
    title: trimmedTitle,
    publicationDate: date.toISOString(),
  }
}

export function xmlEscape(value: string): string {
  return value
    .replaceAll('&', '&amp;')
    .replaceAll('<', '&lt;')
    .replaceAll('>', '&gt;')
    .replaceAll('"', '&quot;')
    .replaceAll('\'', '&apos;')
}

export function buildUrlsetXml(entries: SitemapEntry[]): string {
  const urls = entries.map((entry) => {
    const lastmod = entry.lastmod ? `\n    <lastmod>${xmlEscape(entry.lastmod)}</lastmod>` : ''
    return `  <url>\n    <loc>${xmlEscape(entry.loc)}</loc>${lastmod}\n  </url>`
  })
  return `<?xml version="1.0" encoding="UTF-8"?>\n<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">\n${urls.join('\n')}\n</urlset>\n`
}

/** Google News sitemap: https://developers.google.com/search/docs/crawling-indexing/sitemaps/news-sitemap */
export function buildNewsUrlsetXml(entries: NewsSitemapEntry[]): string {
  const urls = entries.map(entry => [
    '  <url>',
    `    <loc>${xmlEscape(entry.loc)}</loc>`,
    '    <news:news>',
    '      <news:publication>',
    `        <news:name>${xmlEscape(NEWS_PUBLICATION_NAME)}</news:name>`,
    `        <news:language>${xmlEscape(NEWS_PUBLICATION_LANGUAGE)}</news:language>`,
    '      </news:publication>',
    `      <news:publication_date>${xmlEscape(entry.publicationDate)}</news:publication_date>`,
    `      <news:title>${xmlEscape(entry.title)}</news:title>`,
    '    </news:news>',
    '  </url>',
  ].join('\n'))
  return [
    '<?xml version="1.0" encoding="UTF-8"?>',
    '<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9"',
    '    xmlns:news="http://www.google.com/schemas/sitemap-news/0.9">',
    ...urls,
    '</urlset>',
    '',
  ].join('\n')
}

export function buildSitemapIndexXml(sitemaps: SitemapEntry[]): string {
  const items = sitemaps.map((entry) => {
    const lastmod = entry.lastmod ? `\n    <lastmod>${xmlEscape(entry.lastmod)}</lastmod>` : ''
    return `  <sitemap>\n    <loc>${xmlEscape(entry.loc)}</loc>${lastmod}\n  </sitemap>`
  })
  return `<?xml version="1.0" encoding="UTF-8"?>\n<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">\n${items.join('\n')}\n</sitemapindex>\n`
}

export function chunkEntries<T>(items: T[], size: number): T[][] {
  if (items.length <= size)
    return [items]
  const chunks: T[][] = []
  for (let i = 0; i < items.length; i += size)
    chunks.push(items.slice(i, i + size))
  return chunks
}
```

## Collectors (project-specific)

Select only the columns the sitemap needs. Use the most recent change as `lastmod`.

Collectors take the database as an argument instead of calling `useDb()`. The task runs outside a request and the local script runs outside Nuxt, so neither has a request-scoped client. Keep imports explicit here for the same reason.

```ts
// layers/sitemap/server/utils/sitemapCollect.ts
import { and, asc, desc, eq, gte, isNotNull, sql } from 'drizzle-orm'
import { articles, tags } from '~~/server/db/schema'
import type { Db } from '~~/server/utils/db'
import {
  SITEMAP_NEWS_MAX_AGE_MS,
  toNewsSitemapEntry,
  toSitemapEntry,
  type NewsSitemapEntry,
  type SitemapEntry,
} from './sitemapUrls'

const STATIC_SITEMAP_PATHS = ['/', '/about', '/contact', '/archive']

export async function collectArticleSitemapEntries(db: Db): Promise<SitemapEntry[]> {
  const rows = await db
    .select({ slug: articles.slug, publishedAt: articles.publishedAt, updatedAt: articles.updatedAt })
    .from(articles)
    .where(eq(articles.published, true))
    .orderBy(desc(articles.publishedAt))

  return rows.map(article =>
    toSitemapEntry(`/${article.slug}`, article.updatedAt ?? article.publishedAt),
  )
}

/** Published articles from the last 2 days for the Google News sitemap. */
export async function collectNewsSitemapEntries(db: Db): Promise<NewsSitemapEntry[]> {
  const since = new Date(Date.now() - SITEMAP_NEWS_MAX_AGE_MS)
  const rows = await db
    .select({ slug: articles.slug, title: articles.title, publishedAt: articles.publishedAt })
    .from(articles)
    .where(and(
      eq(articles.published, true),
      isNotNull(articles.publishedAt),
      gte(articles.publishedAt, since),
    ))
    .orderBy(desc(articles.publishedAt))

  return rows
    .map(article => article.publishedAt
      ? toNewsSitemapEntry(`/${article.slug}`, article.title, article.publishedAt)
      : null)
    .filter((entry): entry is NewsSitemapEntry => entry !== null)
}

export async function collectTagSitemapEntries(db: Db): Promise<SitemapEntry[]> {
  const rows = await db
    .select({ slug: tags.slug, updatedAt: tags.updatedAt })
    .from(tags)
    .orderBy(asc(tags.slug))

  return rows.map(tag => toSitemapEntry(`/tag/${tag.slug}`, tag.updatedAt))
}

type SitemapRow = {
  loc: string
  lastmod: Date | string | null
}

// Listing pages from several tables in one round trip (Postgres).
export async function collectPageSitemapEntries(db: Db): Promise<SitemapEntry[]> {
  const { rows } = await db.execute<SitemapRow>(sql`
    SELECT '/category/' || slug AS loc, updated_at AS lastmod
    FROM categories

    UNION ALL

    -- Author pages change when the author publishes, not only when the profile is edited.
    SELECT '/author/' || a.slug, GREATEST(a.updated_at, max(r.published_at))
    FROM authors a
    LEFT JOIN articles_to_authors x ON x.author_id = a.id
    LEFT JOIN articles r ON r.id = x.article_id AND r.published AND r.published_at <= NOW()
    GROUP BY a.id
  `)

  return [
    ...STATIC_SITEMAP_PATHS.map(path => toSitemapEntry(path)),
    ...rows.map(row => toSitemapEntry(row.loc, row.lastmod)),
  ]
}
```

## Build and upload

```ts
// layers/sitemap/server/utils/sitemapPublish.ts
import type { Db } from '~~/server/utils/db'
import {
  collectArticleSitemapEntries,
  collectNewsSitemapEntries,
  collectPageSitemapEntries,
  collectTagSitemapEntries,
} from './sitemapCollect'
import {
  SITEMAP_CHUNK_SIZE,
  SITEMAP_INDEX_KEY,
  SITEMAP_NEWS_CHUNK_SIZE,
  SITEMAP_R2_PREFIX,
  buildNewsUrlsetXml,
  buildSitemapIndexXml,
  buildUrlsetXml,
  chunkEntries,
  r2PublicOrigin,
  type SitemapEntry,
} from './sitemapUrls'

const XML_CACHE_CONTROL = 'public, max-age=3600'

export type SitemapFile = {
  key: string
  xml: string
}

function publicUrl(key: string): string {
  return `${r2PublicOrigin()}/${key}`
}

function latest(values: (string | undefined)[]): string | undefined {
  let result: string | undefined
  for (const value of values) {
    if (value && (!result || value > result))
      result = value
  }
  return result
}

/** Build all sitemap XML files without uploading. */
export async function buildSitemapFiles(db: Db) {
  const [articles, news, tags, pages] = await Promise.all([
    collectArticleSitemapEntries(db),
    collectNewsSitemapEntries(db),
    collectTagSitemapEntries(db),
    collectPageSitemapEntries(db),
  ])

  const now = new Date().toISOString()
  const indexEntries: SitemapEntry[] = []
  const files: SitemapFile[] = []

  function add(key: string, xml: string, lastmod: string | undefined) {
    files.push({ key, xml })
    indexEntries.push({ loc: publicUrl(key), lastmod: lastmod ?? now })
  }

  const articleChunks = chunkEntries(articles, SITEMAP_CHUNK_SIZE)
  for (const [i, chunk] of articleChunks.entries()) {
    const name = articleChunks.length === 1 ? 'articles' : `articles-${i + 1}`
    add(`${SITEMAP_R2_PREFIX}/${name}.xml`, buildUrlsetXml(chunk), latest(chunk.map(e => e.lastmod)))
  }

  // Always publish news.xml, even when nothing was published in the last 2 days.
  const newsChunks = chunkEntries(news, SITEMAP_NEWS_CHUNK_SIZE)
  for (const [i, chunk] of newsChunks.entries()) {
    const name = newsChunks.length === 1 ? 'news' : `news-${i + 1}`
    add(`${SITEMAP_R2_PREFIX}/${name}.xml`, buildNewsUrlsetXml(chunk), latest(chunk.map(e => e.publicationDate)))
  }

  add(`${SITEMAP_R2_PREFIX}/tags.xml`, buildUrlsetXml(tags), latest(tags.map(e => e.lastmod)))
  add(`${SITEMAP_R2_PREFIX}/pages.xml`, buildUrlsetXml(pages), latest(pages.map(e => e.lastmod)))

  files.push({ key: SITEMAP_INDEX_KEY, xml: buildSitemapIndexXml(indexEntries) })

  return {
    files,
    index: publicUrl(SITEMAP_INDEX_KEY),
    articles: articles.length,
    news: news.length,
    tags: tags.length,
    pages: pages.length,
  }
}

export async function publishSitemapsToR2(db: Db) {
  const r2 = useCloudflareEnv().R2
  if (!r2)
    throw new Error('R2 binding is not configured.')

  const result = await buildSitemapFiles(db)
  for (const file of result.files) {
    await r2.put(file.key, file.xml, {
      httpMetadata: {
        contentType: 'application/xml; charset=utf-8',
        cacheControl: XML_CACHE_CONTROL,
      },
    })
  }
  return { ...result, fileCount: result.files.length }
}
```

`useCloudflareEnv()` is the binding accessor from `nuxt-cloudflare`. Tasks have no request event, so it falls back to `globalThis.__env__`.

## Task

`withDb` opens a client for the task and closes it afterwards (see `nuxt-database`).

```ts
// layers/sitemap/server/tasks/sitemap/refresh.ts
export default defineTask({
  meta: {
    name: 'sitemap:refresh',
    description: 'Build sitemaps from the database and upload them to R2',
  },
  async run() {
    const result = await withDb(db => publishSitemapsToR2(db))
    return { result: 'Success', ...result }
  },
})
```

## Local check

Writes the XML to `.sitemap-out/` (add it to `.gitignore`) without uploading. Run with `pnpm sitemap:generate`:

```json
"sitemap:generate": "tsx --tsconfig ./.nuxt/tsconfig.server.json layers/sitemap/scripts/sitemap-generate.ts"
```

```ts
// layers/sitemap/scripts/sitemap-generate.ts
import 'dotenv/config'
import { mkdir, writeFile } from 'node:fs/promises'
import { dirname, resolve } from 'node:path'
import { drizzle } from 'drizzle-orm/node-postgres'
import * as schema from '~~/server/db/schema'
import { buildSitemapFiles } from '../server/utils/sitemapPublish'
import { SITEMAP_INDEX_KEY } from '../server/utils/sitemapUrls'

const outDir = resolve(process.cwd(), '.sitemap-out')

// CLI scripts run outside Nuxt, so they build their own client from the env.
const db = drizzle({ connection: process.env.NUXT_DATABASE_URL!, schema, casing: 'snake_case' })

async function main() {
  const result = await buildSitemapFiles(db)
  for (const file of result.files) {
    const target = resolve(outDir, file.key)
    await mkdir(dirname(target), { recursive: true })
    await writeFile(target, file.xml, 'utf8')
  }

  console.log(`Wrote ${result.files.length} files to ${outDir}`)
  console.log(`  articles: ${result.articles}, news: ${result.news}, tags: ${result.tags}, pages: ${result.pages}`)
  console.log(`  open: file://${resolve(outDir, SITEMAP_INDEX_KEY)}`)
}

main()
  .catch((error) => {
    console.error(error instanceof Error ? error.message : error)
    process.exitCode = 1
  })
  .finally(() => db.$client.end())
```

`tsx --tsconfig ./.nuxt/tsconfig.server.json` resolves the `~~` alias. Nuxt auto-imports do not exist here, which is why every import in the collectors and builders is explicit.

## robots.txt

```
Sitemap: https://<r2-public-host>/sitemap/sitemap_index.xml
```
