---
name: nuxt-ai
description: AI features in Awecode Nuxt apps on Cloudflare. Covers useAi for one-shot Workers AI calls (binding, AI Gateway, or REST), useVertex for Gemini on Vertex AI (full Vertex through AI Gateway with stored credentials, or Vertex express mode with an API key) including TTS with custom voices, and streaming chat with TanStack AI plus the nuxt-tanstack-ai chat UI layer, tools, and config. Use when adding or changing AI calls, Gemini or Vertex requests, text-to-speech, chat endpoints, chat UI, model choice, or AI Gateway settings.
---

# AI

Three kinds of AI work, each with its own helper. Do not mix them:

- **Workers AI models** (`@cf/...`: embeddings, transcription, open LLMs): `useAi().run(model, params)`.
- **Gemini on Vertex AI** (one-shot text, JSON, TTS): `useVertex().generateContent(model, body)`. Gemini is not a Workers AI model, and its request and response shapes differ, so it never goes through `useAi`.
- **Streaming chat** with a UI: a TanStack AI route plus the `Chat` component from the `nuxt-tanstack-ai` layer.

Projects that already use TanStack AI may call Workers AI through `@tanstack/ai-cloudflare` instead of `useAi`.

Use Cloudflare AI Gateway (logging, caching, rate limits) whenever it is configured.

## Config

```ts
// nuxt.config.ts
runtimeConfig: {
  ai: {
    model: '', // NUXT_AI_MODEL, Gemini model, e.g. gemini-2.5-flash-lite
    vertexApiKey: '', // NUXT_AI_VERTEX_API_KEY, Vertex AI API key for express mode (not an AI Studio key)
    gatewayId: '', // NUXT_AI_GATEWAY_ID
    vertexProjectId: '', // NUXT_AI_VERTEX_PROJECT_ID
    vertexLocation: 'global', // NUXT_AI_VERTEX_LOCATION
  },
  // Shared with the KV HTTP API (see nuxt-cloudflare)
  cloudflare: {
    accountId: '', // NUXT_CLOUDFLARE_ACCOUNT_ID
    token: '', // NUXT_CLOUDFLARE_TOKEN, needs Workers AI and AI Gateway Run permissions
  },
},
```

```jsonc
// wrangler.jsonc
"ai": { "binding": "AI" }
```

Add `AI?: Ai` (from `@cloudflare/workers-types`) to `CloudflareEnv` in `server/utils/cloudflare.ts`.

## useAi: Workers AI calls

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

### Model params

- The params and result shape depend on the model. Read the model's page in the [Workers AI catalog](https://developers.cloudflare.com/workers-ai/models/) before writing the call, and type the result at the call site: `useAi().run<{ response: string }>(model, params)`.
- Long input must fit the model's context window. Trim or split it before calling instead of letting the request fail.

## useVertex: Gemini on Vertex AI

Route, in order:

1. **Gateway fully configured** (`cloudflare.accountId`, `cloudflare.token`, `ai.gatewayId`, `ai.vertexProjectId`, and the Google service account stored in the gateway under Provider Keys): full Vertex through the gateway. The app holds no Google credential.
2. **Otherwise, `ai.vertexApiKey` set:** Vertex express mode, straight to Google. It covers Gemini models, not project resources such as custom voices.
3. **Otherwise:** throw.

Keep `vertexLocation` at `global`. Newer models, such as the Gemini 3 TTS models and `gemini-3.1-flash-lite`, are served only there; a regional location such as `us-central1` returns 404 for them.

Both routes are plain HTTPS, so the same code runs on Workers, in `nuxt dev`, and in Node scripts. Keep HTTPS as the default. The `AI` binding also works once the service account is stored in the gateway: `env.AI.gateway(id).run({ provider: 'google-vertex-ai', endpoint: 'v1/projects/<project>/locations/global/publishers/google/models/<model>:generateContent', headers, query: body })` returns the Vertex response, text and TTS alike. But it needs the binding (no Node scripts), and it only sends POST, so the Voices API list, get, and delete calls still need HTTPS. `env.AI.run('google-vertex-ai/...')` is rejected (7003).

```ts
// server/utils/vertex.ts
type GeminiResponse = {
  candidates?: { content?: { parts?: { text?: string, inlineData?: { data?: string, mimeType?: string } }[] }, finishReason?: string }[]
  usageMetadata?: { promptTokenCount?: number, candidatesTokenCount?: number, thoughtsTokenCount?: number }
  error?: { message?: string }
}

function vertexRequest(model: string, options: { requireProject?: boolean, skipCache?: boolean }) {
  const { ai, cloudflare } = useRuntimeConfig()

  if (cloudflare.accountId && cloudflare.token && ai.gatewayId && ai.vertexProjectId) {
    return {
      url: `https://gateway.ai.cloudflare.com/v1/${cloudflare.accountId}/${ai.gatewayId}/google-vertex-ai/v1/projects/${ai.vertexProjectId}/locations/${ai.vertexLocation}/publishers/google/models/${model}:generateContent`,
      // No Google credential: the gateway adds the stored service account.
      headers: {
        'cf-aig-authorization': `Bearer ${cloudflare.token}`,
        'x-goog-user-project': ai.vertexProjectId,
        ...(options.skipCache ? { 'cf-aig-skip-cache': 'true' } : {}),
      } as Record<string, string>,
    }
  }

  if (options.requireProject)
    throw new Error('This Vertex request needs the AI Gateway: set NUXT_CLOUDFLARE_ACCOUNT_ID, NUXT_CLOUDFLARE_TOKEN, NUXT_AI_GATEWAY_ID and NUXT_AI_VERTEX_PROJECT_ID.')

  if (ai.vertexApiKey) {
    return {
      url: `https://aiplatform.googleapis.com/v1beta1/publishers/google/models/${model}:generateContent`,
      headers: { 'x-goog-api-key': ai.vertexApiKey } as Record<string, string>,
    }
  }

  throw new Error('Vertex AI is not configured. Set the AI Gateway fields (NUXT_CLOUDFLARE_ACCOUNT_ID, NUXT_CLOUDFLARE_TOKEN, NUXT_AI_GATEWAY_ID, NUXT_AI_VERTEX_PROJECT_ID), or NUXT_AI_VERTEX_API_KEY.')
}

export function useVertex() {
  return {
    /**
     * Calls Gemini's generateContent and returns the raw response. Throws on
     * any failure. Pass `requireProject` for requests express mode cannot
     * serve, such as TTS with a custom voice.
     */
    async generateContent(model: string, body: Record<string, unknown>, options: { requireProject?: boolean, skipCache?: boolean } = {}): Promise<GeminiResponse> {
      const { url, headers } = vertexRequest(model, options)
      const response = await fetch(url, {
        method: 'POST',
        headers: { ...headers, 'Content-Type': 'application/json' },
        body: JSON.stringify(body),
      })
      const data = await response.json().catch(() => null) as GeminiResponse | null
      if (!response.ok || !data)
        throw new Error(`Vertex AI request failed (${response.status}): ${data?.error?.message || response.statusText}`)
      return data
    },
  }
}
```

```ts
// One-shot JSON
const data = await useVertex().generateContent(useRuntimeConfig().ai.model, {
  systemInstruction: { parts: [{ text: system }] },
  contents: [{ role: 'user', parts: [{ text: input }] }],
  generationConfig: { temperature: 0.3, responseMimeType: 'application/json' },
}, { skipCache: true })
const text = data.candidates?.[0]?.content?.parts?.map(part => part.text ?? '').join('') ?? ''
const result = summarySchema.parse(JSON.parse(text))
```

- Never send a Google key or other `Authorization` header to the gateway. The gateway adds the stored credential only when the request has none.
- A 401 `CREDENTIALS_MISSING` from Google through the gateway usually means no Vertex service account is stored in the gateway (Provider Keys).
- Pass `{ skipCache: true }` for personal or changing input, as with `useAi`.
- Validate JSON output with a Zod schema before using it.
- Usage is in `usageMetadata` (`promptTokenCount`, `candidatesTokenCount`, `thoughtsTokenCount`). Cost tracking, if any, is project code.

### Text-to-speech

TTS is a `generateContent` call with `responseModalities: ['AUDIO']`. The audio is base64 in `candidates[0].content.parts[].inlineData.data`.

```ts
const voice = 'voice_...' // custom voice id, or a prebuilt name such as 'Kore'
const custom = voice.startsWith('voice_')

const data = await useVertex().generateContent(ttsModel, {
  contents: [{ role: 'user', parts: [{ text }] }],
  generationConfig: {
    responseModalities: ['AUDIO'],
    speechConfig: {
      voiceConfig: custom ? { voice } : { prebuiltVoiceConfig: { voiceName: voice } },
    },
  },
}, { requireProject: custom })
```

- Custom voices (`voice_...`) belong to a Vertex project, so they need the gateway route: pass `requireProject: true`. Express mode cannot select them.
- Custom voices need a Gemini 3 TTS model, such as `gemini-3.8-flash-tts`.
- Some TTS models return a WAV file, others raw 16-bit 24 kHz mono PCM. Check for the `RIFF` header and add a WAV header when it is missing.
- Generate audio in a queue consumer or scheduled task, then store it in R2 (see `nuxt-cloudflare`).

### Custom voices

Custom voices are Vertex project resources, managed with the Voices API (`v1beta1` only, `global` location). It needs the service account, so call it through the gateway with the same headers as `vertexRequest`. API keys are rejected.

```
https://gateway.ai.cloudflare.com/v1/<account>/<gateway>/google-vertex-ai/v1beta1/projects/<project>/locations/global/voices
```

| Action | Request |
|--------|---------|
| Design a voice from a description | `POST .../voices` with `{ "store": true, "voice": { "type": "VOICE_TYPE_PROMPTED", "displayName": "Narrator", "languageCode": "en-US", "prompted": { "input": "<description of the voice>" } } }`. The response has the `id` (`voice_...`) and `sampleAudio` (base64). |
| List | `GET .../voices?type=prompted&type=replicated`, following `nextPageToken`. Send `cf-aig-skip-cache: true` so the gateway does not return a cached list. |
| Get, delete | `GET` or `DELETE .../voices/<id>` |

- Voices created in Google AI Studio (Gemini API) are a separate store: their ids are not found on Vertex.

## Chat

### Server route

Chat follows the same route order as [useVertex](#usevertex-gemini-on-vertex-ai).

Gateway fully configured: stream from the gateway's Vertex endpoint with only the Cloudflare token:

```
POST https://gateway.ai.cloudflare.com/v1/<account>/<gateway>/google-vertex-ai/v1/projects/<project>/locations/<location>/publishers/google/models/<model>:streamGenerateContent?alt=sse
cf-aig-authorization: Bearer <NUXT_CLOUDFLARE_TOKEN>
x-goog-user-project: <project>
cf-aig-skip-cache: true          (personal prompts)
```

- The stock `createGeminiChat` cannot send this: on Workers, `@google/genai` requires a Google key and always adds `x-goog-api-key`. A custom TanStack adapter that calls this endpoint with `fetch` is needed. The `nuxt-tanstack-ai` layer will ship it. Until then, use express mode below.

Otherwise, with `NUXT_AI_VERTEX_API_KEY`: Vertex express mode, straight to Google:

```ts
// server/utils/chatAdapter.ts
import type { GEMINI_MODELS } from '@tanstack/ai-gemini'
import { createGeminiChat } from '@tanstack/ai-gemini'

export function createChatAdapter() {
  const { ai } = useRuntimeConfig()
  if (!ai.vertexApiKey || !ai.model)
    throw createError({ statusCode: 500, statusMessage: 'NUXT_AI_VERTEX_API_KEY and NUXT_AI_MODEL must be set.' })

  return createGeminiChat(ai.model as (typeof GEMINI_MODELS)[number], ai.vertexApiKey, { vertexai: true })
}
```

```ts
// server/api/chat.post.ts
import { chat, chatParamsFromRequestBody, toServerSentEventsResponse } from '@tanstack/ai'

export default defineEventHandler(async (event) => {
  const { messages, threadId, runId } = await chatParamsFromRequestBody(await readBody(event))

  const stream = chat({
    adapter: createChatAdapter(),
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

### Tools

- Define tools once with `toolDefinition(...)` in `shared/` so both sides import it.
- Server tools (database lookups, private APIs): pass the `.server(...)` implementation in the route's `tools`.
- Client tools (read the page, change UI state): pass the `.client(...)` implementation to `<Chat :tools>`, and pass the definition in the route's `tools` too.
- Server tools check the user's permissions themselves. The model chooses which tools to call.

### UI

The `nuxt-tanstack-ai` layer provides `Chat` (built on `@tanstack/ai-vue` and Nuxt UI) and `useChatLogging`. Extend it with a pinned tag:

```ts
extends: [['github:awecode/nuxt-tanstack-ai#v1.0.0', { install: true }]],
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
