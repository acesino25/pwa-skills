# Service Worker Reference

Derived from `/public/sw.js` in the Parker PWA project.

---

## Complete Service Worker Template

```js
// IMPORTANT: bump CACHE_VERSION on every deploy that changes static assets
const CACHE_VERSION = 1;
const CACHE_NAME = `app-shell-v${CACHE_VERSION}`;
const API_CACHE  = `app-api-v${CACHE_VERSION}`;

// Static URLs to precache on install
const OFFLINE_URLS = [
  '/app.html',
  '/',
  '/dashboard',
  '/offline.html',
  '/manifest.json',
  '/icon-192.png',
  '/icon-512.png',
  '/qr-scanner.min.js',
  '/qr-scanner-worker.min.js',
  '/styles/globals.css',
  '/offline-sync-fallback.json',
];

// Track per-client online status (clientId → boolean)
const __clientStatus = new Map();

// Broadcast a message to all window clients
async function broadcast(message) {
  const all = await self.clients.matchAll({ includeUncontrolled: true, type: 'window' });
  for (const c of all) {
    try { c.postMessage(message); } catch (_) {}
  }
}
```

---

## Message Handler

The SW listens for three message types from the page:

```js
self.addEventListener('message', async (event) => {
  const data = event.data;
  if (!data) return;

  // 1. Client reports its validated online status
  if (data.type === 'CLIENT_STATUS' && event.source?.id) {
    __clientStatus.set(event.source.id, Boolean(data.online));
    event.source.postMessage({ type: 'CLIENT_STATUS_ACK', online: Boolean(data.online), at: Date.now() });
  }

  // 2. Page requests immediate activation of the waiting SW
  if (data.type === 'SKIP_WAITING') {
    await self.skipWaiting();
    await broadcast({ type: 'SW_SKIP_WAITING', at: Date.now() });
  }

  // 3. Debug ping — returns current state
  if (data.type === 'SW_PING' && event.source?.id) {
    event.source.postMessage({
      type: 'SW_PONG',
      online: self.navigator.onLine,
      cachedKeys: await caches.keys(),
    });
  }
});
```

---

## Install Event — Cache the App Shell

```js
self.addEventListener('install', (event) => {
  self.skipWaiting(); // Activate immediately, don't wait for existing tabs to close

  event.waitUntil((async () => {
    const cache = await caches.open(CACHE_NAME);

    // Cache static URLs individually — don't let one failure block the rest
    for (const url of OFFLINE_URLS) {
      try {
        await cache.add(url);
        await broadcast({ type: 'SW_ASSET_PROGRESS', url, status: 'cached' });
      } catch (e) {
        await broadcast({ type: 'SW_ASSET_PROGRESS', url, status: 'failed', error: String(e) });
      }
    }

    // Cache Next.js static chunks from generated precache manifest
    try {
      const resp = await fetch('/precache-manifest.json', { cache: 'no-store' });
      if (resp.ok) {
        const list = await resp.json();
        for (const u of list) {
          try { await cache.add(u); } catch (_) {}
        }
      }
    } catch (_) {
      // precache-manifest.json may not exist in older deployments
    }

    // Notify clients
    const keys = await cache.keys();
    const hasNext = keys.some(k => k.url.includes('/_next/'));
    await broadcast({ type: 'SW_INSTALLED', cachedCount: keys.length, hasNext });
  })());
});
```

---

## Activate Event — Clean Old Caches

```js
self.addEventListener('activate', (event) => {
  event.waitUntil((async () => {
    // Delete caches from previous versions
    const cacheNames = await caches.keys();
    const old = cacheNames.filter(n =>
      (n.startsWith('app-shell-') || n.startsWith('app-api-')) &&
      n !== CACHE_NAME && n !== API_CACHE
    );
    await Promise.all(old.map(n => caches.delete(n)));

    // Immediately control all open tabs
    await self.clients.claim();

    // Notify clients of activation
    const clients = await self.clients.matchAll({ type: 'window' });
    for (const c of clients) {
      try { c.postMessage({ type: 'SW_ACTIVATED', version: CACHE_VERSION, at: Date.now() }); } catch (_) {}
    }
  })());
});
```

---

## Fetch Handler — Full Strategy

The fetch handler implements four different strategies based on request type:

```js
self.addEventListener('fetch', (event) => {
  const url = new URL(event.request.url);

  // Determine online state, preferring client-reported status
  let isOnline = true;
  try {
    if (event.clientId && __clientStatus.has(event.clientId)) {
      isOnline = __clientStatus.get(event.clientId);
    } else {
      isOnline = typeof self.navigator?.onLine === 'boolean' ? self.navigator.onLine : true;
    }
  } catch (_) {}

  // ── Strategy 1: Sync download API — network-first, cache fallback ──
  if (url.pathname === '/api/sync/download' && event.request.method === 'GET') {
    event.respondWith((async () => {
      if (!isOnline) {
        const cached = await caches.match(event.request, { cacheName: API_CACHE });
        if (cached) return cached;
        const fallback = await caches.match('/offline-sync-fallback.json');
        if (fallback) return fallback;
        return new Response(
          JSON.stringify({ personas: [], vehiculos: [], plazas: [], assignments: [], credenciales: [] }),
          { headers: { 'Content-Type': 'application/json' }, status: 503 }
        );
      }
      try {
        const resp = await fetch(event.request);
        const apiCache = await caches.open(API_CACHE);
        apiCache.put(event.request, resp.clone()).catch(() => {});
        return resp;
      } catch (_) {
        const cached = await caches.match(event.request, { cacheName: API_CACHE });
        if (cached) return cached;
        return new Response(JSON.stringify({ error: 'offline', personas: [], vehiculos: [], plazas: [], assignments: [], credenciales: [] }),
          { headers: { 'Content-Type': 'application/json' }, status: 503 });
      }
    })());
    return;
  }

  // ── Strategy 2: Other API requests — pass through; offline → 503 ──
  if (url.pathname.startsWith('/api/')) {
    if (!isOnline) {
      event.respondWith((async () => {
        const cached = await caches.match(event.request);
        if (cached) return cached;
        return new Response(JSON.stringify({ error: 'offline', data: [] }),
          { headers: { 'Content-Type': 'application/json' }, status: 503 });
      })());
    }
    return;
  }

  // ── Strategy 3: Navigation — cache-first, network fallback, then offline.html ──
  if (event.request.mode === 'navigate') {
    event.respondWith((async () => {
      // Try exact URL, then pathname, then app.html for root routes
      const isRoot = ['/', '/app.html', '/index.html'].includes(url.pathname);
      const keys = isRoot
        ? [event.request.url, url.pathname, '/app.html', '/index.html']
        : [event.request.url, url.pathname];

      for (const key of keys) {
        const cached = await caches.match(key);
        if (cached) return cached;
      }

      if (!isOnline) {
        return (await caches.match('/offline.html')) ||
          new Response('<html><body><h1>Offline — open the app online first</h1></body></html>',
            { headers: { 'Content-Type': 'text/html' }, status: 503 });
      }

      try {
        const resp = await fetch(event.request);
        if (resp.ok) {
          const cache = await caches.open(CACHE_NAME);
          cache.put(event.request, resp.clone()).catch(() => {});
          cache.put(url.pathname, resp.clone()).catch(() => {});
        }
        return resp;
      } catch (_) {
        return (await caches.match('/offline.html')) ||
          new Response('<html><body><h1>Error</h1></body></html>', { status: 503 });
      }
    })());
    return;
  }

  // ── Strategy 4: Static assets (/_next/, /styles/, qr-scanner) — cache-first ──
  if (url.pathname.startsWith('/_next/') || url.pathname.startsWith('/styles/') || url.pathname.startsWith('/qr-scanner')) {
    event.respondWith((async () => {
      const cached = await caches.match(event.request);
      if (cached) return cached;
      if (!isOnline) return new Response('', { status: 504 });
      try {
        const resp = await fetch(event.request);
        const c = await caches.open(CACHE_NAME);
        c.put(event.request, resp.clone()).catch(() => {});
        return resp;
      } catch (_) {
        return new Response('', { status: 504 });
      }
    })());
    return;
  }

  // ── Strategy 5: Everything else — cache-first ──
  event.respondWith((async () => {
    const cached = await caches.match(event.request);
    if (cached) return cached;
    if (!isOnline) return new Response('', { status: 504 });
    try {
      const resp = await fetch(event.request);
      if (resp.ok) {
        const c = await caches.open(CACHE_NAME);
        c.put(event.request, resp.clone()).catch(() => {});
      }
      return resp;
    } catch (_) {
      return new Response('', { status: 504 });
    }
  })());
});
```

---

## Precache Manifest Generator Script

Run after `next build` to extract critical chunk URLs:

```js
// scripts/generate-precache-manifest.js
const fs = require('fs');
const path = require('path');

function generatePrecacheManifest() {
  const buildManifestPath = path.join(__dirname, '../.next/build-manifest.json');
  const outputPath = path.join(__dirname, '../public/precache-manifest.json');

  if (!fs.existsSync(buildManifestPath)) {
    console.warn('Build manifest not found. Run `npm run build` first.');
    return;
  }

  const buildManifest = JSON.parse(fs.readFileSync(buildManifestPath, 'utf-8'));
  const criticalPages = ['/', '/_app', '/dashboard', '/selection', '/admin/login'];
  const criticalAssets = new Set();

  ['polyfillFiles', 'rootMainFiles', 'lowPriorityFiles'].forEach(key => {
    (buildManifest[key] || []).forEach(f => criticalAssets.add(`/_next/${f}`));
  });

  criticalPages.forEach(page => {
    (buildManifest.pages?.[page] || []).forEach(f => criticalAssets.add(`/_next/${f}`));
  });

  const manifest = Array.from(criticalAssets).sort();
  fs.writeFileSync(outputPath, JSON.stringify(manifest, null, 2));
  console.log(`Generated precache-manifest.json: ${manifest.length} entries`);
}

generatePrecacheManifest();
```

---

## Page-Side SW Registration (in `_app.js`)

```js
useEffect(() => {
  if (typeof window === 'undefined' || !('serviceWorker' in navigator)) return;

  const isStandalone = window.matchMedia('(display-mode: standalone)').matches
    || window.navigator.standalone;
  const allowInDev = localStorage.getItem('allowSWInDev') === '1';
  const shouldRegister = process.env.NODE_ENV === 'production' || allowInDev || isStandalone;

  if (shouldRegister) {
    navigator.serviceWorker.register('/sw.js').catch(e => console.warn('SW register failed', e));
  }

  // Forward SW messages to a window-level event bus
  navigator.serviceWorker.addEventListener('message', (ev) => {
    window.dispatchEvent(new CustomEvent('sw-message', { detail: ev.data }));
  });
}, []);
```

---

## Diagnostic `offline.html`

Always include a standalone offline page with runtime diagnostics:

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8"/>
  <meta name="viewport" content="width=device-width,initial-scale=1"/>
  <title>Offline</title>
</head>
<body>
  <h1>No internet connection</h1>
  <p>Open the app online first to cache it for offline use.</p>
  <div id="diag" style="font-size:12px;margin-top:16px"></div>
  <script>
    (async () => {
      const d = document.getElementById('diag');
      d.innerHTML += `navigator.onLine: ${navigator.onLine}<br>`;
      d.innerHTML += `SW controller: ${navigator.serviceWorker?.controller ? 'yes' : 'no'}<br>`;
      if ('caches' in window) {
        const keys = await caches.keys();
        d.innerHTML += `Caches: ${keys.join(', ') || '(none)'}<br>`;
      }
    })();
  </script>
</body>
</html>
```

---

## SW Update Flow (Page-Side)

When the SW reports `SW_ACTIVATED`, prompt the user to reload:

```js
window.addEventListener('sw-message', (ev) => {
  const d = ev.detail;
  if (d?.type === 'SW_ACTIVATED') {
    // Show a "New version available — reload?" banner
    // Or auto-reload if on a safe page
    window.location.reload();
  }
});
```

To force-update a waiting SW:
```js
const reg = await navigator.serviceWorker.getRegistration();
reg?.waiting?.postMessage({ type: 'SKIP_WAITING' });
```
