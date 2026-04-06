---
name: pwa-offline-first
description: >
  Build production-quality Progressive Web Apps (PWAs) with offline-first architecture. Use this skill
  whenever the user wants to create a PWA, add offline support to a web app, implement IndexedDB
  local storage, build an outbox/sync pattern, add a service worker, integrate QR scanning (including
  offline camera access), or needs help with: offline auth sessions, background sync, precache manifests,
  install-to-homescreen flows, cache-first fetch strategies, or any combination of these patterns.
  Also trigger when the user says things like "make it work offline", "store data locally", "sync when
  reconnected", "add QR scanning", "add PWA support", "offline-capable app", or "works without internet".
  This skill is derived from a battle-tested Next.js + SQLite + IndexedDB production PWA (Parker).
---

# PWA Offline-First Skill

A comprehensive guide for building offline-capable Progressive Web Apps. Derived from a real production project (Parker) using **Next.js 14, SQLite (better-sqlite3), IndexedDB (idb), QR scanning (qr-scanner), JWT auth, and Tailwind CSS**.

## Tech Stack Reference (Parker)

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 14 (Pages Router) |
| Styling | Tailwind CSS |
| Server DB | SQLite via `better-sqlite3` |
| Client DB | IndexedDB via `idb` library |
| Auth | JWT stored in `localStorage` |
| QR | `qr-scanner` npm package + offline fallback |
| QR Generation | `qrcode` npm package |
| SW | Hand-written service worker (`/public/sw.js`) |
| Icons | Google Material Symbols (self-hosted) |

---

## Table of Contents for Reference Files

| File | When to read |
|------|-------------|
| `references/service-worker.md` | Implementing or debugging the SW: caching strategies, install/activate lifecycle, message passing, precache manifests |
| `references/indexeddb.md` | Local data storage: schema design, versioned upgrades, bulk operations, outbox pattern |
| `references/offline-sync.md` | Data synchronization: download/upload endpoints, outbox drain, SW-level API caching, connectivity probing |
| `references/offline-auth.md` | Authentication in offline scenarios: session storage, token expiry, role-based offline access |
| `references/qr-scanner.md` | QR scanning with offline fallback: loading from cache, camera stream lifecycle, mobile fixes |

---

## Quick Decision Guide

**"I need to make my web app installable and work offline"**
→ Read `service-worker.md`. Key: versioned caches, app shell strategy, `skipWaiting` + `claim`.

**"I need to store and query structured data client-side"**
→ Read `indexeddb.md`. Key: `idb` library, versioned schema upgrade, bulk transactions.

**"I need data to survive offline and sync when back online"**
→ Read `offline-sync.md`. Key: outbox pattern, drain-on-reconnect, SW-level API cache.

**"I need auth to work when the server is unreachable"**
→ Read `offline-auth.md`. Key: `localStorage` session with expiry, offline role check.

**"I need QR scanning on mobile including offline"**
→ Read `qr-scanner.md`. Key: Blob URL import from CacheStorage, ref-stable callback.

---

## Core Architectural Principles

### 1. The Offline-First Contract

> The app must be **fully functional** after the first online visit — no half measures.

Three things must work offline:
1. **Navigation** → app shell is served from cache (not the network)
2. **Data reading** → IndexedDB supplies all entity data
3. **Data writing** → writes go to local IndexedDB + outbox, uploaded later

### 2. Cache Versioning

Always use an integer `CACHE_VERSION` constant. Bump it on every deploy that changes cached assets. Two cache buckets:
- `parker-shell-v{N}` — app shell, static assets, QR scanner libs
- `parker-api-v{N}` — last-known-good API responses (`/api/sync/download`)

On `activate`, delete all caches from older versions.

### 3. Client-Reported Connectivity

`navigator.onLine` is unreliable. Validate with a real network probe:

```js
async function verifyConnectivity(timeout = 3000) {
  if (!navigator.onLine) return false;
  const controller = new AbortController();
  const id = setTimeout(() => controller.abort(), timeout);
  try {
    const res = await fetch('/api/ping', { method: 'GET', cache: 'no-store', signal: controller.signal });
    clearTimeout(id);
    return res && (res.status === 204 || res.ok);
  } catch {
    clearTimeout(id);
    return false;
  }
}
```

Send connectivity status to the SW via `postMessage({ type: 'CLIENT_STATUS', online })` so the SW can make informed caching decisions without relying on its own `navigator.onLine`.

### 4. Outbox Pattern

Never block the user on network. Write locally first:

```
User action → Save to IndexedDB (immediate) → Add to outbox store → Return success to UI
                                                     ↓
                                           Background: drain outbox on reconnect
```

### 5. Service Worker Registration

Only register in production (or standalone/PWA mode) to avoid caching dev HMR assets:

```js
const isStandalone = window.matchMedia('(display-mode: standalone)').matches || window.navigator.standalone;
const shouldRegister = process.env.NODE_ENV === 'production' || isStandalone;
if (shouldRegister) navigator.serviceWorker.register('/sw.js');
```

Allow override for dev testing with `localStorage.setItem('allowSWInDev', '1')`.

---

## Project Structure Pattern

```
/public/
  sw.js                        ← service worker (hand-written)
  manifest.json                ← PWA web app manifest
  offline.html                 ← shown when offline AND not cached
  app.html                     ← standalone PWA entry point
  precache-manifest.json       ← generated at build time (Next.js static chunks)
  offline-sync-fallback.json   ← static fallback for /api/sync/download when offline
  qr-scanner.min.js            ← qr-scanner library (copied from node_modules)
  qr-scanner-worker.min.js     ← qr-scanner web worker (copied from node_modules)
  icon-192.png                 ← required PWA icon
  icon-512.png                 ← required PWA icon

/lib/
  idb-client.js               ← IndexedDB wrapper (openDB, saveBulk, outbox)
  offlineSession.js           ← localStorage session with expiry
  useCurrentUser.js           ← React hook: online auth + offline fallback
  useAuth.js                  ← Route-level auth guards (useAdminAuth, useQRAuth)

/pages/api/sync/
  download.js                 ← GET: dump all entities for client-side cache
  upload.js                   ← POST: flush outbox (accesos/events) to server

/scripts/
  copy-qr-worker.js           ← postinstall: copies qr-scanner files to /public
  generate-precache-manifest.js ← reads .next/build-manifest.json → precache-manifest.json
```

---

## Manifest Template

```json
{
  "name": "App Name",
  "short_name": "ShortName",
  "start_url": "/app.html",
  "scope": "/",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#ffffff",
  "description": "Offline-capable PWA",
  "icons": [
    { "src": "/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "/logo.svg", "sizes": "192x192", "type": "image/svg+xml" }
  ]
}
```

- `start_url` should be a static HTML file (not a Next.js route) for maximum offline reliability
- Include both PNG icons and an SVG for flexibility
- `display: standalone` hides browser chrome when installed

---

## Next.js Config for PWA

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  images: { unoptimized: true },  // avoids image optimization issues offline
  // i18n if needed:
  i18n: { defaultLocale: 'es', locales: ['es', 'en'] },
  trailingSlash: false,
}
```

---

## Build Script Integration

Add to `package.json`:
```json
{
  "scripts": {
    "build": "next build && node scripts/generate-precache.js",
    "postinstall": "node scripts/copy-qr-worker.js",
    "generate-precache": "node scripts/generate-precache-manifest.js"
  }
}
```

The `postinstall` script ensures the QR scanner worker is available in `/public` after every `npm install`.

---

## Critical Static Files

### `/public/offline-sync-fallback.json`

Provide an empty fallback for when `/api/sync/download` is requested while fully offline with no cached response:

```json
{ "personas": [], "vehiculos": [], "plazas": [], "assignments": [], "credenciales": [] }
```

### `/public/app.html`

A minimal static HTML that loads the Next.js app. Used as `start_url` so the PWA shell is always available from cache:

```html
<!doctype html>
<html>
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>App</title>
  <script>window.location.replace('/');</script>
</head>
</html>
```

---

## Roles and Offline Access

Define roles in DB and mirror in JWT payload. Example roles:
- `super_admin` — full access
- `admin` — management access
- `qr_scanner` — limited to QR scan dashboard only

Offline auth checks role from the stored session (`localStorage`), not from the server. This means:
- Roles must be embedded in the JWT/session at login time
- The offline session stores `{ userData: { rol, name, ... }, authToken, expiresAt }`

---

## Key Pitfalls Encountered in Production

1. **SW registers in dev → breaks HMR**: Always guard SW registration with `NODE_ENV === 'production'`.
2. **`navigator.onLine` lies**: Use a real network probe (`/api/ping` returning 204).
3. **QR scanner flickers on mobile**: Don't open `getUserMedia` yourself before `QrScanner.start()`. Let the library own the camera stream.
4. **IndexedDB `versionchange` transaction conflict**: Never call `db.transaction()` inside the `upgrade` callback — use the `tx` parameter instead.
5. **Multiple stores in one transaction**: Use `saveBulkMultiple()` with a multi-store transaction for atomic saves; fall back to individual saves on error.
6. **Next.js i18n + PWA**: Set `trailingSlash: false` and test `start_url` carefully — i18n prefix can break the PWA cache key.
7. **Cache version drift**: If you forget to bump `CACHE_VERSION`, users get stale assets indefinitely.
8. **SW `skipWaiting` race**: Always call `clients.claim()` in `activate` to take control of existing pages immediately.
