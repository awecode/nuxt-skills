# Preview and Local Explorer over LAN or Tailscale

`wrangler dev` serves Local Explorer (`/cdn-cgi/local/explorer`), a UI for the local D1, KV, and R2 data. Opened from another machine (a LAN IP or Tailscale host), it fails in two ways:

- Every `/cdn-cgi/` request returns 403 unless its `Host` and `Origin` are `localhost`, `127.0.0.1`, or `[::1]`. `--ip 0.0.0.0`, `--local-upstream`, and `--routes` do not lift this.
- The explorer page calls `crypto.randomUUID()`, which browsers only provide on HTTPS or localhost.

Only set this up when the user wants to open the preview from another machine. Otherwise `preview:cf` stays plain `wrangler dev` (see the Scripts section in `SKILL.md`).

The fix is a small proxy: wrangler listens on `127.0.0.1`, and the proxy listens on `0.0.0.0`, rewrites `Host`, `Origin`, and `Referer` to wrangler's origin, passes WebSocket upgrades through, and adds a `randomUUID` polyfill to the explorer's HTML.

```json
// package.json
"preview:cf": "nuxt build && node scripts/wrangler-dev.mjs"
```

```js
// scripts/wrangler-dev.mjs
import { spawn } from 'node:child_process'
import http from 'node:http'
import { dirname, resolve } from 'node:path'
import { fileURLToPath } from 'node:url'

const root = resolve(dirname(fileURLToPath(import.meta.url)), '..')
const wranglerHost = '127.0.0.1'
const wranglerPort = 18787
const publicPort = Number(process.env.PORT) || 8787
const origin = `http://${wranglerHost}:${wranglerPort}`
// Same local state as `nuxt dev` and `wrangler d1 migrations apply --local`.
const persistTo = resolve(root, '.wrangler/state')

const wrangler = spawn('pnpm', [
  'exec',
  'wrangler',
  'dev',
  '-c',
  '.output/server/wrangler.json',
  '--ip',
  wranglerHost,
  '--port',
  String(wranglerPort),
  '--persist-to',
  persistTo,
], { stdio: 'inherit', cwd: root })

// Local Explorer calls crypto.randomUUID(), which browsers omit on plain
// HTTP except localhost.
const explorerPolyfill = `<script>
if (!globalThis.crypto)
  globalThis.crypto = {}
if (typeof globalThis.crypto.randomUUID !== 'function') {
  globalThis.crypto.randomUUID = function () {
    const bytes = new Uint8Array(16)
    if (typeof globalThis.crypto.getRandomValues === 'function')
      globalThis.crypto.getRandomValues(bytes)
    else {
      for (let i = 0; i < bytes.length; i++)
        bytes[i] = Math.floor(Math.random() * 256)
    }
    bytes[6] = (bytes[6] & 0x0f) | 0x40
    bytes[8] = (bytes[8] & 0x3f) | 0x80
    const hex = [...bytes].map(b => b.toString(16).padStart(2, '0')).join('')
    return hex.slice(0, 8) + '-' + hex.slice(8, 12) + '-' + hex.slice(12, 16) + '-' + hex.slice(16, 20) + '-' + hex.slice(20)
  }
}
</script>`

function rewriteHeaders(headers, { disableCompression = false } = {}) {
  const next = { ...headers }
  next.host = `${wranglerHost}:${wranglerPort}`
  if (next.origin)
    next.origin = origin
  if (next.referer)
    next.referer = String(next.referer).replace(/^https?:\/\/[^/]+/, origin)
  if (disableCompression)
    next['accept-encoding'] = 'identity'
  return next
}

function isExplorerPage(url = '') {
  return url.startsWith('/cdn-cgi/local/explorer')
}

function injectExplorerPolyfill(html) {
  if (html.includes('globalThis.crypto.randomUUID'))
    return html
  if (html.includes('<head>'))
    return html.replace('<head>', `<head>\n\t\t${explorerPolyfill}`)
  return explorerPolyfill + html
}

const server = http.createServer((req, res) => {
  const explorer = isExplorerPage(req.url)
  const proxy = http.request({
    hostname: wranglerHost,
    port: wranglerPort,
    path: req.url,
    method: req.method,
    headers: rewriteHeaders(req.headers, { disableCompression: explorer }),
  }, (incoming) => {
    const html = explorer && String(incoming.headers['content-type'] ?? '').includes('text/html')
    if (!html) {
      res.writeHead(incoming.statusCode ?? 502, incoming.headers)
      incoming.pipe(res)
      return
    }

    const chunks = []
    incoming.on('data', chunk => chunks.push(chunk))
    incoming.on('end', () => {
      const body = injectExplorerPolyfill(Buffer.concat(chunks).toString('utf8'))
      const headers = { ...incoming.headers }
      delete headers['content-length']
      delete headers['content-encoding']
      res.writeHead(incoming.statusCode ?? 502, headers)
      res.end(body)
    })
  })

  proxy.on('error', (error) => {
    res.writeHead(502, { 'content-type': 'text/plain' })
    res.end(error.message)
  })

  req.pipe(proxy)
})

server.on('upgrade', (req, socket, head) => {
  const proxy = http.request({
    hostname: wranglerHost,
    port: wranglerPort,
    path: req.url,
    method: req.method,
    headers: rewriteHeaders(req.headers),
  })

  proxy.on('upgrade', (proxyRes, proxySocket, proxyHead) => {
    socket.write('HTTP/1.1 101 Switching Protocols\r\n')
    for (const [key, value] of Object.entries(proxyRes.headers)) {
      if (value)
        socket.write(`${key}: ${Array.isArray(value) ? value.join(', ') : value}\r\n`)
    }
    socket.write('\r\n')
    if (proxyHead.length)
      proxySocket.unshift(proxyHead)
    if (head.length)
      socket.unshift(head)
    proxySocket.pipe(socket)
    socket.pipe(proxySocket)
  })

  proxy.on('error', () => socket.destroy())
  proxy.end()
})

server.listen(publicPort, '0.0.0.0', () => {
  console.log(`Preview on http://0.0.0.0:${publicPort} (Local Explorer Host rewritten to localhost)`)
})

function shutdown() {
  wrangler.kill()
  server.close()
}

process.on('SIGINT', shutdown)
process.on('SIGTERM', shutdown)
wrangler.on('exit', (code) => {
  server.close()
  process.exit(code ?? 1)
})
```

- The Worker sees `127.0.0.1:18787` as its host, so code that builds absolute URLs from the request gets that origin. Set `NUXT_PUBLIC_BASE_URL` (or the app's equivalent) when links must use the LAN or Tailscale address.
- Only run this on trusted networks: it opens the explorer, which can read and change all local data, to anyone who can reach the port.
