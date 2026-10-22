# JSON-LD composables

Full example, adapted from `nt/layers/article/app/composables/useArticleJsonLd.ts`. Copy the shape for other entities (`useAuthorJsonLd`, `useCategoryJsonLd`, `useProductJsonLd`).

Rules:

- One `use<Entity>JsonLd` composable per entity type. It takes `MaybeRefOrGetter` inputs so it reacts when data loads.
- Build plain objects in pure `build*` functions, then emit them in one `useHead({ script: computed(...) })` call.
- Every page with at least two levels also emits a `BreadcrumbList`. Skip it on the home page.
- Make every URL absolute with `useRequestURL().origin`.
- Leave out empty fields with `...(value ? { key: value } : {})` instead of writing `null`.
- Escape `<` in the JSON so content cannot close the script tag.
- Give each script a stable `key` so client navigation replaces it instead of adding duplicates.

## Breadcrumb util

```ts
// app/utils/breadcrumbJsonLd.ts
export type BreadcrumbItem = {
  name: string
  path: string
}

export function buildBreadcrumbJsonLd(items: BreadcrumbItem[], origin: string) {
  return {
    '@context': 'https://schema.org',
    '@type': 'BreadcrumbList',
    'itemListElement': items.map((item, index) => ({
      '@type': 'ListItem' as const,
      'position': index + 1,
      'name': item.name,
      'item': new URL(item.path.startsWith('/') ? item.path : `/${item.path}`, origin).href,
    })),
  }
}
```

## Script helper

```ts
// app/utils/jsonLdScript.ts
export function jsonLdScript(key: string, data: unknown) {
  return {
    type: 'application/ld+json',
    key,
    innerHTML: JSON.stringify(data).replace(/</g, '\\u003c'),
  }
}
```

## Article composable

`siteName` and `siteLogo` come from `app.config.ts`. Use `NewsArticle` instead of `Article` on news sites.

```ts
// app/composables/useArticleJsonLd.ts
import type { MaybeRefOrGetter } from 'vue'

export type ArticleJsonLdAuthor = {
  slug: string
  name: string
  description?: string | null
  image?: string | null
  twitterProfile?: string | null
}

export type ArticleJsonLdInput = {
  title: string
  subtitle?: string | null
  byline?: string | null
  excerpt?: string | null
  featureImage?: string | null
  headerImage?: string | null
  publishedAt?: string | Date | null
  updatedAt?: string | Date | null
  authors?: ArticleJsonLdAuthor[]
  tags?: { slug: string, name: string }[]
  categories?: { slug: string, name: string }[]
}

type JsonLdAuthor
  = | {
    '@type': 'Person'
    'name': string
    'url'?: string
    'description'?: string
    'image'?: string
    'sameAs'?: string[]
    'worksFor'?: { '@type': 'Organization', 'name': string, 'url': string }
  }
  | { '@type': 'Organization', 'name': string }

function toAbsoluteUrl(url: string, origin: string): string {
  try {
    return new URL(url, origin).href
  }
  catch {
    return url
  }
}

function toIsoDate(value: string | Date | null | undefined): string | undefined {
  if (value == null || value === '')
    return undefined
  const date = value instanceof Date ? value : new Date(value)
  if (Number.isNaN(date.getTime()))
    return undefined
  return date.toISOString()
}

function buildPersonAuthor(
  author: ArticleJsonLdAuthor,
  origin: string,
  siteName: string,
): Extract<JsonLdAuthor, { '@type': 'Person' }> {
  const image = author.image?.trim()
    ? toAbsoluteUrl(author.image.trim(), origin)
    : undefined
  const sameAs = author.twitterProfile?.trim()
    ? [author.twitterProfile.trim()]
    : undefined

  return {
    '@type': 'Person',
    'name': author.name,
    'url': new URL(`/author/${author.slug}`, origin).href,
    ...(author.description?.trim() ? { description: author.description.trim() } : {}),
    ...(image ? { image } : {}),
    ...(sameAs ? { sameAs } : {}),
    'worksFor': {
      '@type': 'Organization',
      'name': siteName,
      'url': new URL('/', origin).href,
    },
  }
}

// Linked authors win. Without them, fall back to the byline: the site itself
// for editorial pieces, a Person for a plain name, nothing for phrases
// like "By X in Y" that are not a name.
function buildAuthors(
  article: ArticleJsonLdInput,
  origin: string,
  siteName: string,
): JsonLdAuthor[] {
  if (article.authors?.length)
    return article.authors.map(author => buildPersonAuthor(author, origin, siteName))

  const byline = article.byline?.trim()
  if (!byline)
    return []

  const lower = byline.toLowerCase()
  if (lower === 'editorial' || lower === siteName.toLowerCase())
    return [{ '@type': 'Organization', 'name': siteName }]

  if (/\bby\b/i.test(byline) || /\bin\b/i.test(byline))
    return []

  return [{ '@type': 'Person', 'name': byline }]
}

// Tells voice assistants which parts of the page to read aloud.
function buildSpeakable(article: ArticleJsonLdInput) {
  const cssSelector = ['.article-headline']
  if (article.subtitle?.trim())
    cssSelector.push('.article-standfirst')

  return {
    '@type': 'SpeakableSpecification' as const,
    cssSelector,
  }
}

function buildArticleJsonLd(
  article: ArticleJsonLdInput,
  slug: string,
  origin: string,
  siteName: string,
  siteLogo: string,
) {
  const pageUrl = new URL(`/${slug}`, origin).href
  const images = [article.featureImage, article.headerImage]
    .filter((url): url is string => !!url?.trim())
    .map(url => toAbsoluteUrl(url, origin))

  const datePublished = toIsoDate(article.publishedAt)
  const dateModified = toIsoDate(article.updatedAt) ?? datePublished
  const articleSection = article.categories?.[0]?.name
  const authors = buildAuthors(article, origin, siteName)

  return {
    '@context': 'https://schema.org',
    '@type': 'Article',
    'headline': article.title,
    ...(article.subtitle?.trim() ? { alternativeHeadline: article.subtitle.trim() } : {}),
    ...(article.excerpt?.trim() ? { description: article.excerpt.trim() } : {}),
    ...(images.length ? { image: images } : {}),
    ...(datePublished ? { datePublished } : {}),
    ...(dateModified ? { dateModified } : {}),
    ...(authors.length ? { author: authors } : {}),
    'publisher': {
      '@type': 'Organization',
      'name': siteName,
      'logo': {
        '@type': 'ImageObject',
        'url': new URL(siteLogo, origin).href,
      },
    },
    'mainEntityOfPage': {
      '@type': 'WebPage',
      '@id': pageUrl,
    },
    'speakable': buildSpeakable(article),
    ...(articleSection ? { articleSection } : {}),
    ...(article.tags?.length
      ? { keywords: article.tags.map(tag => tag.name).join(', ') }
      : {}),
  }
}

function buildArticleBreadcrumbJsonLd(
  article: ArticleJsonLdInput,
  slug: string,
  origin: string,
) {
  const category = article.categories?.[0]

  return buildBreadcrumbJsonLd([
    { name: 'Home', path: '/' },
    ...(category
      ? [{ name: category.name, path: `/category/${category.slug}` }]
      : []),
    { name: article.title, path: `/${slug}` },
  ], origin)
}

export function useArticleJsonLd(
  article: MaybeRefOrGetter<ArticleJsonLdInput | null | undefined>,
  slug: MaybeRefOrGetter<string>,
) {
  const requestURL = useRequestURL()
  const appConfig = useAppConfig()

  useHead({
    script: computed(() => {
      const value = toValue(article)
      const articleSlug = toValue(slug)
      if (!value)
        return []

      return [
        jsonLdScript('article-jsonld', buildArticleJsonLd(
          value,
          articleSlug,
          requestURL.origin,
          appConfig.siteName,
          appConfig.siteLogo,
        )),
        jsonLdScript('article-breadcrumb-jsonld', buildArticleBreadcrumbJsonLd(
          value,
          articleSlug,
          requestURL.origin,
        )),
      ]
    }),
  })
}
```

## Usage

```vue
<script setup lang="ts">
const slug = useRoute().params.slug as string
const { data: article } = await useFetch(`/api/articles/${encodeURIComponent(slug)}`)

useArticleJsonLd(article, () => slug)
</script>
```
