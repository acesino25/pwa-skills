# Offline Sync Reference

The sync subsystem bridges the **server SQLite DB** and the **client IndexedDB**.  
It has two directions:
- **Download** (`/api/sync/download`) — server → client (bulk entity snapshot)
- **Upload** (`/api/sync/upload`) — client → server (outbox drain)

---

## Architecture Overview

```
┌──────────────────────────────────────────────────┐
│  Server (SQLite / better-sqlite3)                │
│  Tables: Persona, Vehiculo, PlazaEstacionamiento │
│          AsignacionPlaza, Credencial, Acceso      │
└───────────────┬──────────────┬───────────────────┘
                │ GET           │ POST
         /api/sync/download   /api/sync/upload
                │              │
┌───────────────▼──────────────▼───────────────────┐
│  Service Worker                                  │
│  - Caches /api/sync/download response            │
│  - Returns cached copy when offline              │
│  - Serves fallback JSON when no cache            │
└───────────────┬──────────────┬───────────────────┘
                │              │
┌───────────────▼──────────────▼───────────────────┐
│  IndexedDB (client)                              │
│  Stores: personas, vehiculos, plazas,            │
│          assignments, credenciales, accesos      │
│  Outbox: pending uploads                         │
└──────────────────────────────────────────────────┘
```

---

## Download Endpoint (`GET /api/sync/download`)

Returns a complete snapshot of all entities needed for offline operation.

```js
// pages/api/sync/download.js
import { getDb } from '../../../lib/db';

export default function handler(req, res) {
  if (req.method !== 'GET') return res.status(405).end();
  const db = getDb();

  const personas     = db.prepare('SELECT * FROM Persona').all();
  const vehiculos    = db.prepare('SELECT * FROM Vehiculo').all();
  const plazas       = db.prepare('SELECT * FROM PlazaEstacionamiento WHERE activa = 1').all();
  const credenciales = db.prepare(
    'SELECT * FROM Credencial WHERE fecha_expiracion IS NULL OR fecha_expiracion > ?'
  ).all(new Date().toISOString());

  // Handle multiple possible assignment table schemas gracefully
  let assignments = [];
  try {
    const rows = db.prepare(
      'SELECT id, persona_id, plaza_id, plaza_codigo, released_at FROM PlazaAsignacion WHERE released_at IS NULL'
    ).all();
    assignments = rows.map(r => ({ ...r, active: true }));
  } catch (_) {}

  try {
    const rows = db.prepare(
      'SELECT id, persona_id, plaza_id, fecha_asignacion, activa FROM AsignacionPlaza WHERE activa = 1'
    ).all();
    assignments = assignments.concat(rows.map(r => ({ ...r, active: !!r.activa })));
  } catch (_) {}

  res.status(200).json({ personas, vehiculos, plazas, credenciales, assignments });
}
```

**Key points:**
- Always handle multiple possible schema variants gracefully with try/catch
- Filter inactive records on the server side — don't send dead data
- Return consistent key names regardless of source table (`active` not `activa`)

---

## Upload Endpoint (`POST /api/sync/upload`)

Receives batched offline events from the client outbox.

```js
// pages/api/sync/upload.js
import { getDb } from '../../../lib/db';
import crypto from 'crypto';

export default function handler(req, res) {
  if (req.method !== 'POST') return res.status(405).end();
  const { accesos } = req.body || {};
  if (!Array.isArray(accesos)) return res.status(400).json({ error: 'accesos array required' });

  const db = getDb();
  const insert = db.prepare(`
    INSERT OR REPLACE INTO Acceso
      (id, persona_id, vehiculo_id, fecha_hora, autorizado, metodo, notes, patente, manual_note)
    VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)
  `);

  const now = new Date().toISOString();
  const inserted = [];

  const runTx = db.transaction((items) => {
    for (const a of items) {
      const id = a.id || crypto.randomUUID();
      insert.run(id, a.persona_id ?? null, a.vehiculo_id ?? null, a.fecha_hora ?? now,
        a.autorizado ? 1 : 0, a.metodo ?? 'manual', a.notes ?? null,
        a.patente ?? null, a.manual_note ?? null);
      inserted.push(id);
    }
  });

  try {
    runTx(accesos);
    res.status(200).json({ inserted });
  } catch (e) {
    console.error('sync upload error', e);
    res.status(500).json({ error: e.message });
  }
}
```

**Key points:**
- Use `INSERT OR REPLACE` for idempotency — re-uploading is safe
- Use a single SQLite transaction for the entire batch (speed + atomicity)
- Generate server-side UUID if the client didn't provide one
- Return the list of inserted IDs so the client can confirm success

---

## Client-Side Sync Flow (in `_app.js`)

Performed on boot and on reconnection:

```js
async function performInitialSync() {
  try {
    // 1. Download fresh data from server
    const resp = await fetch('/api/sync/download', { cache: 'no-store' });
    if (!resp.ok) throw new Error(`sync/download failed: ${resp.status}`);

    const data = await resp.json();

    // 2. Save all entities to IndexedDB atomically
    await saveBulkMultiple({
      personas:     data.personas     || [],
      vehiculos:    data.vehiculos     || [],
      plazas:       data.plazas        || [],
      assignments:  data.assignments   || [],
      credenciales: data.credenciales  || [],
    });

    // 3. Record sync timestamp
    await saveLastSyncMeta({ syncedAt: new Date().toISOString(), count: (data.personas || []).length });

    // 4. Mark offline-ready so the next cold-start knows data exists
    localStorage.setItem('offlineReady', '1');

    // 5. Drain any pending outbox items
    await drainOutbox().catch(e => console.warn('outbox drain failed', e));

    console.log('Sync complete');
  } catch (e) {
    console.warn('performInitialSync failed', e);
    // Not fatal — app continues with whatever is in IndexedDB
  }
}
```

### When to call `performInitialSync`

```js
// On app boot (if online and not on main/landing page)
if (navigator.onLine && !isLandingPage) {
  performInitialSync();
}

// On reconnect
window.addEventListener('online', () => {
  if (!isLandingPage) performInitialSync();
});

// After login (ensure data is fresh)
// After completing a major admin action
```

### Why skip sync on main/landing page

The landing/login page doesn't need entity data. Triggering sync there adds latency and can cause redirect loops if auth hasn't been established yet.

---

## Connectivity Probe (`/api/ping`)

A dedicated lightweight endpoint the client uses to validate real internet connectivity (`navigator.onLine` is not sufficient):

```js
// pages/api/ping.js
export default function handler(req, res) {
  res.status(204).end();
}
```

Usage:
```js
async function isReallyOnline(timeout = 3000) {
  if (!navigator.onLine) return false;
  const controller = new AbortController();
  const id = setTimeout(() => controller.abort(), timeout);
  try {
    const res = await fetch('/api/ping', { cache: 'no-store', signal: controller.signal });
    clearTimeout(id);
    return res.status === 204 || res.ok;
  } catch {
    clearTimeout(id);
    return false;
  }
}
```

---

## Periodic Connectivity Status to SW

Report real online status to the service worker so it can use client-validated connectivity in fetch decisions:

```js
const sendClientStatus = async () => {
  const online = await isReallyOnline(2500).catch(() => false);
  if (navigator.serviceWorker?.controller) {
    navigator.serviceWorker.controller.postMessage({ type: 'CLIENT_STATUS', online });
  }
  window.dispatchEvent(new CustomEvent('client-online-status', { detail: { online } }));
};

// Run immediately + on network events + every 60s
sendClientStatus();
window.addEventListener('online',  sendClientStatus);
window.addEventListener('offline', sendClientStatus);
setInterval(sendClientStatus, 60_000);
```

---

## Offline Sync Fallback File

`/public/offline-sync-fallback.json` — static file committed to the repo.  
Served by the SW when `/api/sync/download` is requested offline and no cached API response exists:

```json
{
  "personas": [],
  "vehiculos": [],
  "plazas": [],
  "assignments": [],
  "credenciales": []
}
```

The client gracefully handles empty arrays — the app renders in a "no data" state rather than crashing.

---

## Offline Boot Check

On cold start when offline, determine if the app can run before showing the UI:

```js
async function checkOfflineReadiness() {
  if (navigator.onLine) return true;

  // 1. Trust a flag set by a previous successful sync
  if (localStorage.getItem('offlineReady') === '1') return true;

  // 2. Inspect CacheStorage for critical assets
  if ('caches' in window) {
    const names = await caches.keys();
    for (const name of names) {
      const c = await caches.open(name);
      const reqs = await c.keys();
      const hasAssets = reqs.some(r =>
        r.url.includes('/_next/') ||
        r.url.includes('/qr-scanner.min.js') ||
        r.url.includes('/styles/globals.css')
      );
      if (hasAssets) return true;
    }
  }

  // 3. Not ready — show "must open online first" message
  return false;
}
```

---

## Sync State UI Pattern

Show users when data was last synced and whether they're working offline:

```jsx
function SyncStatus() {
  const [syncMeta, setSyncMeta] = useState(null);
  const [isOffline, setIsOffline] = useState(!navigator.onLine);

  useEffect(() => {
    getLastSyncMeta().then(setSyncMeta);
    const handler = (e) => setIsOffline(!e.detail.online);
    window.addEventListener('client-online-status', handler);
    return () => window.removeEventListener('client-online-status', handler);
  }, []);

  if (isOffline) {
    return (
      <span className="text-yellow-600 text-sm">
        ⚠ Offline
        {syncMeta?.syncedAt && ` — last sync: ${new Date(syncMeta.syncedAt).toLocaleString()}`}
      </span>
    );
  }
  return null;
}
```
