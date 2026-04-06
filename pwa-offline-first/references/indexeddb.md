# IndexedDB Reference

Derived from `/lib/idb-client.js` in the Parker PWA project.  
Uses the [`idb`](https://github.com/jakearchibald/idb) library — a thin Promise wrapper over raw IndexedDB.

---

## Installation

```bash
npm install idb
```

---

## Opening the Database (with versioned upgrade)

```js
import { openDB } from 'idb';

const DB_NAME = 'myapp-offline-db';
const DB_VERSION = 3;  // Increment when schema changes

export async function openLocalDb() {
  return openDB(DB_NAME, DB_VERSION, {
    upgrade(db, oldVersion, newVersion, tx) {
      // ─── Create stores (idempotent) ───
      if (!db.objectStoreNames.contains('users'))       db.createObjectStore('users',       { keyPath: 'id' });
      if (!db.objectStoreNames.contains('items'))       db.createObjectStore('items',       { keyPath: 'id' });
      if (!db.objectStoreNames.contains('outbox'))      db.createObjectStore('outbox',      { keyPath: 'id' });
      if (!db.objectStoreNames.contains('syncMeta'))    db.createObjectStore('syncMeta',    { keyPath: 'key' });

      // ─── Version migrations ───
      // CRITICAL: use `tx` (the upgrade transaction), NOT db.transaction()
      // Calling db.transaction() during the versionchange throws InvalidStateError
      if (oldVersion < 2) {
        try {
          const s = tx.objectStore('items');
          if (!s.indexNames.contains('user_id')) {
            s.createIndex('user_id', 'user_id', { unique: false });
          }
        } catch (e) {
          // best-effort: swallow so upgrade can continue
        }
      }

      if (oldVersion < 3) {
        // e.g. add a status index
        try {
          const s = tx.objectStore('items');
          if (!s.indexNames.contains('status')) {
            s.createIndex('status', 'status', { unique: false });
          }
        } catch (e) {}
      }
    }
  });
}
```

### Rules for the `upgrade` callback

1. **Always check `objectStoreNames.contains()`** before `createObjectStore` — upgrades may run multiple times across version jumps.
2. **Use the `tx` parameter** for index creation, never `db.transaction()`.
3. **Wrap each section in try/catch** — a failed index creation should not abort the entire upgrade.
4. **Increment `DB_VERSION`** when adding stores, adding indexes, or changing keyPaths.

---

## Standard Store Design (Parker pattern)

Each domain entity gets its own store with `id` as keyPath:

| Store | Purpose |
|-------|---------|
| `personas` | People/users downloaded from server |
| `vehiculos` | Vehicles associated to persons |
| `plazas` | Parking spots |
| `assignments` | Active plaza assignments |
| `credenciales` | QR credentials per person |
| `accesos` | Access events (written offline) |
| `outbox` | Pending uploads (drained when online) |
| `syncMeta` | Sync timestamps and config flags |

---

## CRUD Operations

### Single item write
```js
export async function putItem(storeName, item) {
  const db = await openLocalDb();
  return db.put(storeName, item);
}
```

### Bulk write (single store)
```js
export async function saveBulk(storeName, items) {
  const db = await openLocalDb();
  const tx = db.transaction(storeName, 'readwrite');
  for (const it of items) tx.store.put(it);
  await tx.done;
}
```

### Bulk write (multiple stores, atomic)

Use when syncing from the server — write all entities at once:

```js
export async function saveBulkMultiple(storesMap) {
  // storesMap = { personas: [...], vehiculos: [...], plazas: [...] }
  const db = await openLocalDb();
  const storeNames = Object.keys(storesMap).filter(k =>
    Array.isArray(storesMap[k]) && storesMap[k].length > 0
  );
  if (storeNames.length === 0) return;

  const tx = db.transaction(storeNames, 'readwrite');
  try {
    for (const name of storeNames) {
      const s = tx.objectStore(name);
      for (const it of storesMap[name]) s.put(it);
    }
    await tx.done;
  } catch (e) {
    // Fallback: individual store transactions
    for (const name of storeNames) {
      try {
        const items = storesMap[name];
        const tx2 = db.transaction(name, 'readwrite');
        for (const it of items) tx2.store.put(it);
        await tx2.done;
      } catch (e2) {
        console.warn(`saveBulkMultiple fallback failed for ${name}`, e2);
      }
    }
  }
}
```

### Read all items from a store
```js
export async function getAll(storeName) {
  const db = await openLocalDb();
  return db.getAll(storeName);
}
```

### Read single item by key
```js
export async function getById(storeName, id) {
  const db = await openLocalDb();
  return db.get(storeName, id);
}
```

### Delete item
```js
export async function deleteItem(storeName, id) {
  const db = await openLocalDb();
  return db.delete(storeName, id);
}
```

### Query by index
```js
export async function getByIndex(storeName, indexName, value) {
  const db = await openLocalDb();
  const tx = db.transaction(storeName, 'readonly');
  return tx.store.index(indexName).getAll(value);
}
```

---

## Outbox Pattern

The outbox is the key to offline write support. Any write that needs to reach the server goes through it:

```js
// Write locally AND add to outbox
export async function addEventOffline(event) {
  const db = await openLocalDb();
  const id = event.id || crypto.randomUUID();
  event.id = id;
  event.saved_at = new Date().toISOString();

  // Write to data store immediately (user sees it right away)
  await db.put('accesos', event);
  // Also add to outbox for later upload
  await db.put('outbox', event);
  return id;
}

// Drain outbox when online
export async function drainOutbox() {
  const db = await openLocalDb();
  const items = await db.getAll('outbox');
  if (!items.length) return [];

  const res = await fetch('/api/sync/upload', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ accesos: items }),
  });
  if (!res.ok) throw new Error(`Upload failed: ${res.status}`);

  // Remove uploaded items from outbox
  const tx = db.transaction('outbox', 'readwrite');
  for (const it of items) tx.store.delete(it.id);
  await tx.done;

  return await res.json();
}
```

---

## Sync Metadata

Track when data was last synced to show staleness to users:

```js
export async function saveLastSyncMeta(meta) {
  const db = await openLocalDb();
  await db.put('syncMeta', {
    key: 'lastSync',
    ...meta,
    savedAt: new Date().toISOString(),
  });
}

export async function getLastSyncMeta() {
  try {
    const db = await openLocalDb();
    return (await db.get('syncMeta', 'lastSync')) || null;
  } catch (e) {
    return null;
  }
}

// Generic key-value config store
export async function saveSyncMeta(key, data) {
  const db = await openLocalDb();
  await db.put('syncMeta', { key, data, savedAt: new Date().toISOString() });
}

export async function getSyncMeta(key) {
  try {
    const db = await openLocalDb();
    const record = await db.get('syncMeta', key);
    return record?.data ?? null;
  } catch (e) {
    return null;
  }
}
```

---

## Common Pitfalls

| Pitfall | Fix |
|---------|-----|
| Calling `db.transaction()` inside `upgrade` callback | Use the `tx` argument provided to `upgrade(db, oldVersion, newVersion, tx)` |
| `InvalidStateError` when upgrading | Same as above — don't open new transactions during versionchange |
| Opening multiple concurrent DB connections | Cache the `openDB` promise; don't call `openLocalDb()` in tight loops |
| Data loss after schema change | Always increment `DB_VERSION` and test the upgrade path |
| Performance with large datasets | Use `getAll()` sparingly; add indexes for frequently queried fields |
| Corrupt `outbox` after crash | Use `try/catch` around outbox reads; skip malformed entries |
