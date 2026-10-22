---
name: nuxt-ai
description: AI features in Awecode Nuxt apps on Cloudflare. Covers useAi for one-shot server calls to Workers AI (summaries, extraction, transcription) through the AI binding, AI Gateway, or REST API, and streaming chat with TanStack AI (Gemini through Cloudflare AI Gateway) plus the nuxt-tanstack-ai chat UI layer, tools, and config. Use when adding or changing AI calls, chat endpoints, chat UI, model choice, or AI Gateway settings.
---

# AI

Two kinds of AI work:

- **One-shot calls** on the server (summarize a document, extract fields, transcribe audio): `useAi().run(model, params)` on Workers AI.
- **Streaming chat** with a UI: a TanStack AI route plus the `Chat` component from the `nuxt-tanstack-ai` layer.

Both go through Cloudflare AI Gateway when a gateway id is set, for logging, caching, and rate limits.

## Config

```ts
// nuxt.config.ts
runtimeConfig: {
  ai: {
    model: '', // NUXT_AI_MODEL, chat model, e.g. gemini-2.5-flash-lite
    apiKey: '', // NUXT_AI_API_KEY, Google (Vertex) API key for chat
    gatewayId: '', // NUXT_AI_GATEWAY_ID
    vertexProjectId: '', // NUXT_AI_VERTEX_PROJECT_ID
    vertexLocation: 'global', // NUXT_AI_VERTEX_LOCATION
  },
  // Shared with the KV HTTP API (see nuxt-cloudflare)
  cloudflare: {
    accountId: '', // NUXT_CLOUDFLARE_ACCOUNT_ID
    token: '', // NUXT_CLOUDFLARE_TOKEN, needs Workers AI and AI Gateway permissions
  },
},
```

```jsonc
// wrangler.jsonc
"ai": { "binding": "AI" }
```

Add `AI?: Ai` (from `@cloudflare/workers-types`) to `CloudflareEnv` in `server/utils/cloudflare.ts`.

## useAi: one-shot Workers AI calls

Order: the `AI` binding (through the gateway when `gatewayId` is set), else the AI Gateway REST endpoint, else the Workers AI REST API. The REST paths let scripts and plain Node use the same code.

```ts
// server/utils/ai.ts
type AiParams = Record<string, unknown>

interface RestResponse {
  result?: unknown
  success?: boolean
  errors?: { message?: string }[]
}

async function runOverRest(url: string, headers: Record<string, string>, params: AiParams) {
  const response = await fetch(url, {
    method: 'POST',
    headers: { ...headers, 'Content-Type': 'application/json' },
    body: JSON.stringify(params),
  })
  const body = await response.json().catch(() => null) as RestResponse | null
  if (!response.ok || !body || body.success === false) {
    const reason = body?.errors?.map(error => error.message).filter(Boolean).join(', ')
    throw new Error(`Workers AI request failed (${response.status}): ${reason || response.statusText}`)
  }
  return body.result
}

export function useAi() {
  return {
    /**
     * Runs a Workers AI model (e.g. `@cf/google/gemma-4-26b-a4b-it`) and
     * returns its result. Throws on any failure. The params shape depends on
     * the model.
     */
    async run<T = unknown>(model: string, params: AiParams, options: { skipCache?: boolean } = {}): Promise<T> {
      const { ai, cloudflare } = useRuntimeConfig()
      const binding = useCloudflareEnv().AI

      if (binding) {
        const gateway = ai.gatewayId ? { gateway: { id: ai.gatewayId, skipCache: options.skipCache } } : undefined
        return await binding.run(model as never, params as never, gateway) as T
      }

      if (!cloudflare.accountId || !cloudflare.token) {
        throw new Error('Workers AI is not configured. Add the AI binding, or set NUXT_CLOUDFLARE_ACCOUNT_ID and NUXT_CLOUDFLARE_TOKEN.')
      }

      const auth = { Authorization: `Bearer ${cloudflare.token}` }
      if (!ai.gatewayId)
        return await runOverRest(`https://api.cloudflare.com/client/v4/accounts/${cloudflare.accountId}/ai/run/${model}`, auth, params) as T

      return await runOverRest(`https://gateway.ai.cloudflare.com/v1/${cloudflare.accountId}/${ai.gatewayId}/workers-ai/${model}`, {
        ...auth,
        // Needed when the gateway has authentication turned on.
        'cf-aig-authorization': `Bearer ${cloudflare.token}`,
        ...(options.skipCache ? { 'cf-aig-skip-cache': 'true' } : {}),
      }, params) as T
    },
  }
}
```

- Throw, do not return `{ success: false }`. Callers wrap the call in their own error handling.
- Pass `{ skipCache: true }` for personal or changing input, so the gateway never serves another user's cached answer.
- Long jobs (whole documents, audio) belong in a queue consumer or scheduled task, not a request (see `nuxt-cloudflare`).

### Params by model family

| Model family | Params | Result |
|--------------|--------|--------|
| Chat models (`@cf/meta/*`, `@cf/google/*`) | `{ messages: [{ role: 'system', content }, { role: 'user', content }] }` | `{ response: string }` |
| `@cf/openai/gpt-oss-*` | `{ instructions, input }` | Responses API output |
| Summarization (`@cf/facebook/bart-large-cnn`) | `{ input_text, max_length }` | `{ summary: string }` |
| Speech to text (`@cf/openai/whisper-*`) | `{ audio: base64 }` | `{ text: string }` |

Check the model's page in the Workers AI catalog before relying on a shape.

### Context limits

Keep a table of context windows (in tokens) for the models the project uses, and trim input before calling:

```ts
export const CONTEXT_LIMITS: Record<string, number> = {
  '@cf/meta/llama-3.3-70b-instruct-fp8-fast': 24000,
  '@cf/openai/gpt-oss-120b': 128000,
  '@cf/google/gemma-4-26b-a4b-it': 256000,
}

// About 4 characters per token, minus room for the prompt and the answer.
export function trimToContext(text: string, model: string, reserveTokens = 2000) {
  const limit = CONTEXT_LIMITS[model]
  if (!limit)
    return text
  return text.slice(0, Math.max(0, (limit - reserveTokens) * 4))
}
```

## Chat

### Server route

```ts
// server/utils/chatAdapter.ts
import type { GEMINI_MODELS } from '@tanstack/ai-gemini'
import { createGeminiChat } from '@tanstack/ai-gemini'

// Gemini on Vertex, through AI Gateway when a gateway id is set.
export function createChatAdapter(options: { skipCache?: boolean } = {}) {
  const { ai, cloudflare } = useRuntimeConfig()
  if (!ai.apiKey || !ai.model)
    throw createError({ statusCode: 500, statusMessage: 'NUXT_AI_API_KEY and NUXT_AI_MODEL must be set.' })

  // The gateway's Vertex route needs the projects/<id>/locations/<loc> path,
  // which @google/genai only builds when a project is set.
  const viaGateway = Boolean(ai.gatewayId && ai.vertexProjectId && cloudflare.accountId && cloudflare.token)
  return createGeminiChat(ai.model as (typeof GEMINI_MODELS)[number], ai.apiKey, {
    vertexai: true,
    project: ai.vertexProjectId,
    location: ai.vertexLocation,
    ...(viaGateway
      ? {
          baseURL: `https://gateway.ai.cloudflare.com/v1/${cloudflare.accountId}/${ai.gatewayId}/google-vertex-ai`,
          defaultHeaders: {
            'cf-aig-authorization': `Bearer ${cloudflare.token}`,
            ...(options.skipCache ? { 'cf-aig-skip-cache': 'true' } : {}),
          },
        }
      : {}),
  })
}
```

```ts
// server/api/chat.post.ts
import { chat, chatParamsFromRequestBody, toServerSentEventsResponse } from '@tanstack/ai'

export default defineEventHandler(async (event) => {
  const { messages, threadId, runId, forwardedProps } = await chatParamsFromRequestBody(await readBody(event))

  const stream = chat({
    adapter: createChatAdapter({ skipCache: true }),
    messages,
    threadId,
    runId,
    systemPrompts: ['You are the assistant for <site>. Be concise and practical.'],
    tools: [],
  })

  setResponseHeaders(event, {
    'Content-Type': 'text/event-stream',
    'Cache-Control': 'no-cache, no-transform',
    'Connection': 'keep-alive',
  })
  return toServerSentEventsResponse(stream)
})
```

- Always parse the body with `chatParamsFromRequestBody`. It returns `messages`, `threadId`, `runId`, and `forwardedProps` (extra data the client sends).
- System prompts live on the server. Never accept a `system` message from the client.
- Treat `forwardedProps` as user input: validate it with Zod before using it.
- Protect the route with auth or a rate limit (see `nuxt-auth`). Every message costs money.
- Without a gateway (or without `vertexProjectId`), the same adapter calls Vertex directly with the API key.

### Tools

- Define tools once with `toolDefinition(...)` in `shared/` so both sides import it.
- Server tools (database lookups, private APIs): pass the `.server(...)` implementation in the route's `tools`.
- Client tools (read the page, change UI state): pass the `.client(...)` implementation to `<Chat :tools>`, and pass the definition in the route's `tools` too.
- Server tools check the user's permissions themselves. The model chooses which tools to call.

### UI

The `nuxt-tanstack-ai` layer provides `Chat` (built on `@tanstack/ai-vue` and Nuxt UI) and `useChatLogging`. Extend it like other remote layers (see `nuxt-conventions`):

```ts
$development: {
  extends: ['../nuxt-tanstack-ai/.playground'],
},
$production: {
  extends: [['github:awecode/nuxt-tanstack-ai#vX.Y.Z', { install: true }]],
},
```

```vue
<script setup lang="ts">
const chatRef = useTemplateRef('chatRef')
const { user } = useAuth()
</script>

<template>
  <Chat
    ref="chatRef"
    endpoint="/api/chat"
    placeholder="Ask something..."
    assistant-name="Assistant"
    :user-name="user?.name"
  >
    <!-- Shown while the thread is empty -->
    <UButton variant="soft" color="neutral" @click="chatRef!.sendMessage('What can you do?')">
      What can you do?
    </UButton>
  </Chat>
</template>
```

- Props: `endpoint` (default `/api/chat`), `threadId`, `initialMessages`, `forwardedProps`, `tools`, `placeholder`, `assistantName`, `assistantImage`, `userName`, `userImage`, `showToolUsage`, `stickyPrompt`.
- Exposed on the ref: `sendMessage`, `append`, `stop`, `reload`, `clear`, `threadId`, `messages`.
- Events: `send`, `chunk`, `finish`, `tool-call-output`.
- To save transcripts, use `useChatLogging({ messages, threadId, onLog })` with `@send` and `@finish`.
- The layer pins exact `@tanstack/ai*` versions. Keep the app's versions the same as the layer's.
