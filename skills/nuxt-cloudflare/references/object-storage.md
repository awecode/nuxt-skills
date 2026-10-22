# Object storage (R2 binding, S3 fallback)

Uploads go to the R2 binding on Workers (and in `nuxt dev`, where wrangler emulates it). Without a binding, the same code talks to any S3-compatible bucket over HTTP, signed with `aws4fetch`. That includes R2's own S3 endpoint from Node.

Rules:

- Never overwrite a key. When a name is taken, add `-1`, `-2`, ... before the extension.
- Because keys never change, serve them with `Cache-Control: public, max-age=31536000, immutable`.
- Check keys for `.` and `..` segments.
- Return the key and its public URL. Store the key in the database, and build URLs from `publicUrl`.
- Write explicit return types in auto-imported server utils. Inferred backend types slow down Nitro's typed `$fetch` routes.

```ts
// nuxt.config.ts
runtimeConfig: {
  s3: {
    accessKey: '', // NUXT_S3_ACCESS_KEY
    secretKey: '', // NUXT_S3_SECRET_KEY
    bucketName: '', // NUXT_S3_BUCKET_NAME
    endpointUrl: '', // NUXT_S3_ENDPOINT_URL
    region: 'auto', // NUXT_S3_REGION
    publicUrl: '', // NUXT_S3_PUBLIC_URL (needed with the R2 binding too)
  },
},
```

## Keys

```ts
// server/storage/keys.ts
// Percent-encodes each segment for HTTP URLs, keeping `/`. Not for R2 binding keys.
export const encodeObjectKeyForUrl = (key: string): string =>
  key.split('/').map(segment => encodeURIComponent(segment)).join('/')

// A key without leading or trailing slashes. Refuses `.` and `..` segments.
export const normalizePath = (path: string): string => {
  const normalized = path.replaceAll('\\', '/').replace(/^\/+|\/+$/g, '')
  const parts = normalized.split('/').filter(Boolean)
  if (parts.some(part => part === '.' || part === '..'))
    throw new Error('Invalid storage path segment.')
  return parts.join('/')
}

export const publicUrlFor = (publicUrl: string, key: string): string =>
  `${publicUrl.endsWith('/') ? publicUrl : `${publicUrl}/`}${encodeObjectKeyForUrl(key)}`
```

## R2 backend

```ts
// server/storage/r2.ts
import type { R2Bucket } from '@cloudflare/workers-types'

// R2 stores content headers as httpMetadata and the rest as customMetadata.
const httpMetadataKeys: Record<string, string> = {
  'content-type': 'contentType',
  'content-disposition': 'contentDisposition',
  'content-language': 'contentLanguage',
  'content-encoding': 'contentEncoding',
  'cache-control': 'cacheControl',
}

export const r2Backend = (bucket: R2Bucket) => ({
  exists: async (key: string): Promise<boolean> => (await bucket.head(key)) !== null,

  put: async (key: string, body: Uint8Array, headers: Record<string, string>): Promise<void> => {
    const httpMetadata: Record<string, string> = {}
    const customMetadata: Record<string, string> = {}
    for (const [name, value] of Object.entries(headers)) {
      const metadataKey = httpMetadataKeys[name.toLowerCase()]
      if (metadataKey)
        httpMetadata[metadataKey] = value
      else if (name.toLowerCase() !== 'content-length')
        customMetadata[name] = value
    }
    const result = await bucket.put(key, body, {
      httpMetadata,
      ...(Object.keys(customMetadata).length ? { customMetadata } : {}),
    })
    if (!result)
      throw new Error('Could not upload to R2.')
  },
})
```

## S3 backend

```ts
// server/storage/s3.ts
import { AwsClient } from 'aws4fetch'
import { encodeObjectKeyForUrl } from './keys'

export type S3Config = {
  accessKey: string
  secretKey: string
  bucketName: string
  endpointUrl: string
  region: string
}

export const isS3Configured = (config: Partial<S3Config>): config is S3Config =>
  Boolean(config.accessKey && config.secretKey && config.bucketName && config.endpointUrl && config.region)

export const s3Backend = (config: S3Config) => {
  const client = new AwsClient({
    accessKeyId: config.accessKey,
    secretAccessKey: config.secretKey,
    service: 's3',
    region: config.region,
    // Fail within about a second (aws4fetch defaults to 10 retries, ~25 s).
    retries: 2,
  })
  const objectUrl = (key: string) =>
    `${config.endpointUrl.replace(/\/$/, '')}/${config.bucketName}/${encodeObjectKeyForUrl(key)}`

  return {
    exists: async (key: string): Promise<boolean> => {
      const response = await client.fetch(objectUrl(key), { method: 'HEAD' })
      if (response.status === 404 || response.status === 403)
        return false
      if (!response.ok)
        throw new Error(`Could not check object storage: ${response.status} ${response.statusText}`)
      return true
    },

    put: async (key: string, body: Uint8Array, headers: Record<string, string>): Promise<void> => {
      const response = await client.fetch(objectUrl(key), {
        method: 'PUT',
        body,
        headers: { ...headers, 'x-amz-content-sha256': 'UNSIGNED-PAYLOAD' },
      })
      if (!response.ok)
        throw new Error(`Could not upload to object storage: ${response.status} ${response.statusText}`)
    },
  }
}
```

## Upload

```ts
// server/utils/objectStorage.ts
import type { H3Event } from 'h3'
import { normalizePath, publicUrlFor } from '../storage/keys'
import { r2Backend } from '../storage/r2'
import { isS3Configured, s3Backend } from '../storage/s3'

type Backend = {
  exists: (key: string) => Promise<boolean>
  put: (key: string, body: Uint8Array, headers: Record<string, string>) => Promise<void>
}

const MAX_CLASH_ATTEMPTS = 1000

// The R2 binding when there is one, else the S3 API from runtimeConfig.s3.
function objectStorage(event: H3Event): { backend: Backend, publicUrl: string } {
  const { s3 } = useRuntimeConfig(event)
  const bucket = useCloudflareEnv(event).R2
  const backend = bucket ? r2Backend(bucket) : isS3Configured(s3) ? s3Backend(s3) : null
  if (!backend || !s3.publicUrl) {
    throw new Error(
      'Object storage is not configured. Bind an R2 bucket named R2, or set NUXT_S3_ACCESS_KEY, NUXT_S3_SECRET_KEY, '
      + 'NUXT_S3_BUCKET_NAME, NUXT_S3_ENDPOINT_URL and NUXT_S3_REGION. Set NUXT_S3_PUBLIC_URL either way.',
    )
  }
  return { backend, publicUrl: s3.publicUrl }
}

// Stores the file under `filename` (photo.jpg), or photo-1.jpg, photo-2.jpg, ...
// when that key is taken. Nothing is overwritten.
export async function uploadToObjectStorage(
  event: H3Event,
  body: Uint8Array,
  { filename, contentType }: { filename: string, contentType: string },
): Promise<{ key: string, url: string }> {
  const { backend, publicUrl } = objectStorage(event)
  const base = normalizePath(filename)
  const dot = base.lastIndexOf('.')
  const [name, extension] = dot > 0 ? [base.slice(0, dot), base.slice(dot)] : [base, '']

  let key = base
  for (let counter = 1; await backend.exists(key); counter++) {
    if (counter > MAX_CLASH_ATTEMPTS)
      throw new Error(`Could not find a free name for ${base} after ${MAX_CLASH_ATTEMPTS} attempts.`)
    key = `${name}-${counter}${extension}`
  }

  await backend.put(key, body, {
    'Content-Type': contentType,
    'Content-Disposition': 'inline',
    'Content-Length': String(body.byteLength),
    // A key is never written twice, so its content never changes.
    'Cache-Control': 'public, max-age=31536000, immutable',
  })
  return { key, url: publicUrlFor(publicUrl, key) }
}
```

## Handler

```ts
// server/api/uploads/index.post.ts
const MAX_BYTES = 8 * 1024 * 1024

export default defineEventHandler(async (event) => {
  const form = await readMultipartFormData(event)
  const file = form?.find(part => part.name === 'file' && part.filename)
  if (!file?.filename || !file.type?.startsWith('image/'))
    throw createError({ statusCode: 400, statusMessage: 'An image file is required.' })
  if (file.data.byteLength > MAX_BYTES)
    throw createError({ statusCode: 413, statusMessage: 'The file is larger than 8 MB.' })

  return uploadToObjectStorage(event, new Uint8Array(file.data), {
    filename: `uploads/${file.filename}`,
    contentType: file.type,
  })
})
```

Protect upload routes with auth (see `nuxt-auth`).
