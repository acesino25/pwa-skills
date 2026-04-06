# QR Scanner Reference

Derived from `/components/QRScanner.js` in the Parker PWA project.  
Library: [`qr-scanner`](https://github.com/nimiq/qr-scanner) (v1.4.x)

The main challenge: the library must work **offline** — both the module and its web worker need to be available from CacheStorage, not just `node_modules`.

---

## Setup: Copy Worker to /public

The `qr-scanner` library ships with a separate web worker file. It must be accessible at a known URL so the SW can cache it.

```js
// scripts/copy-qr-worker.js  (runs via "postinstall" in package.json)
const fs   = require('fs');
const path = require('path');

const src = path.join(__dirname, '../node_modules/qr-scanner/qr-scanner-worker.min.js');
const dst = path.join(__dirname, '../public/qr-scanner-worker.min.js');

if (fs.existsSync(src)) {
  fs.copyFileSync(src, dst);
  console.log('QR scanner worker copied to /public');
} else {
  console.warn('qr-scanner worker not found — run npm install first');
}
```

Also copy the main module if you want offline fallback from CacheStorage:
```js
const srcMain = path.join(__dirname, '../node_modules/qr-scanner/qr-scanner.min.js');
const dstMain = path.join(__dirname, '../public/qr-scanner.min.js');
if (fs.existsSync(srcMain)) fs.copyFileSync(srcMain, dstMain);
```

`package.json`:
```json
{
  "scripts": {
    "postinstall": "node scripts/copy-qr-worker.js"
  },
  "devDependencies": {
    "qr-scanner": "^1.4.2"
  }
}
```

---

## Complete QRScanner Component

```jsx
// components/QRScanner.js
import { useRef, useEffect, useState, useCallback } from 'react';

export default function QRScanner({ onDetected, onClose }) {
  const videoRef     = useRef(null);
  const scannerRef   = useRef(null);
  const [cameraError, setCameraError] = useState(null);
  const [source, setSource]           = useState('loading');

  // ─── Store callback in a ref (CRITICAL for mobile stability) ───
  // If `onDetected` is an inline arrow in the parent, every parent re-render
  // creates a new function reference. Without this ref, the useEffect would
  // re-run on every parent state change → camera stop + restart → visible flicker.
  const onDetectedRef = useRef(onDetected);
  useEffect(() => { onDetectedRef.current = onDetected; }, [onDetected]);

  useEffect(() => {
    let cancelled = false;
    let blobUrls  = [];

    async function init() {
      if (!videoRef.current) return;

      let QrScanner = null;

      // ── Strategy 1: Import from npm package (fast, works online) ──
      try {
        QrScanner = (await import('qr-scanner')).default;
        setSource('package');
      } catch (err) {
        // ── Strategy 2: Load from CacheStorage (works offline) ──
        try {
          if (typeof caches !== 'undefined') {
            const modResp = await caches.match('/qr-scanner.min.js');
            if (modResp) {
              const src  = await modResp.text();
              const blob = new Blob([src], { type: 'application/javascript' });
              const url  = URL.createObjectURL(blob);
              blobUrls.push(url);
              QrScanner = (await import(/* webpackIgnore: true */ url)).default;
              setSource('cache-blob');
            }
          }
        } catch (e2) {
          console.warn('Cache import failed', e2);
        }

        // ── Strategy 3: Load from /public URL (works if SW cached it) ──
        if (!QrScanner) {
          try {
            QrScanner = (await import(/* webpackIgnore: true */ '/qr-scanner.min.js')).default;
            setSource('public-url');
          } catch (e3) {
            console.error('All QrScanner load strategies failed', e3);
            setCameraError('QR scanner not available offline. Open the app online first.');
            return;
          }
        }
      }

      if (cancelled) return;

      // ── Configure worker URL ──
      // Point QrScanner at cached worker. Order: CacheStorage blob → /public URL.
      try {
        let workerUrl = '/qr-scanner-worker.min.js';
        try {
          const wr = await caches.match('/qr-scanner-worker.min.js');
          if (wr) {
            const wsrc  = await wr.text();
            const wblob = new Blob([wsrc], { type: 'application/javascript' });
            workerUrl   = URL.createObjectURL(wblob);
            blobUrls.push(workerUrl);
          }
        } catch (_) {}
        QrScanner.WORKER_PATH = workerUrl;
      } catch (_) {}

      if (cancelled) return;

      // ── Create scanner ──
      try {
        const scanner = new QrScanner(
          videoRef.current,
          (result) => {
            // Use the ref — never close over `onDetected` directly
            const data = typeof result === 'object' ? result.data : result;
            if (data) onDetectedRef.current?.(data);
          },
          {
            preferredCamera: 'environment',   // Back camera on mobile
            highlightScanRegion: true,
            highlightCodeOutline: true,
          }
        );
        scannerRef.current = scanner;
        await scanner.start();
        setSource(prev => prev === 'loading' ? 'ready' : prev);
      } catch (e) {
        if (!cancelled) setCameraError(`Camera error: ${e.message}`);
      }
    }

    init();

    return () => {
      cancelled = true;
      // Stop and destroy scanner
      try { scannerRef.current?.stop(); }    catch (_) {}
      try { scannerRef.current?.destroy(); } catch (_) {}
      scannerRef.current = null;
      // Revoke blob URLs
      for (const u of blobUrls) {
        try { URL.revokeObjectURL(u); } catch (_) {}
      }
    };
  }, []); // Empty deps — onDetected is stabilized via ref above

  if (cameraError) {
    return (
      <div className="flex flex-col items-center justify-center p-6 text-center">
        <p className="text-red-500 mb-4">{cameraError}</p>
        <button onClick={onClose} className="btn">Close</button>
      </div>
    );
  }

  return (
    <div className="relative">
      <video ref={videoRef} className="w-full rounded" />
      <button
        onClick={onClose}
        className="absolute top-2 right-2 bg-black/50 text-white rounded-full p-1"
      >
        ✕
      </button>
      {source === 'loading' && (
        <div className="absolute inset-0 flex items-center justify-center bg-black/40">
          <span className="text-white">Starting camera…</span>
        </div>
      )}
    </div>
  );
}
```

---

## Using QRScanner in a Parent Component

```jsx
import { useState, useCallback } from 'react';
import QRScanner from '../components/QRScanner';

export default function Dashboard() {
  const [scanning, setScanning] = useState(false);

  // useCallback is fine here because QRScanner stores it in a ref
  const handleDetected = useCallback((qrData) => {
    setScanning(false);
    processQRCode(qrData);
  }, []);

  return (
    <div>
      <button onClick={() => setScanning(true)}>Scan QR</button>
      {scanning && (
        <QRScanner
          onDetected={handleDetected}
          onClose={() => setScanning(false)}
        />
      )}
    </div>
  );
}
```

---

## QR Code Generation (for credentials)

Use the `qrcode` npm package server-side to generate QR codes as Data URLs:

```js
import QRCode from 'qrcode';

// Generate a base64 PNG data URL
const dataUrl = await QRCode.toDataURL(JSON.stringify({
  credencial_id: cred.id,
  persona_id: cred.persona_id,
  token: cred.token,
}), {
  width: 300,
  margin: 2,
  errorCorrectionLevel: 'H',
});

// dataUrl = "data:image/png;base64,..."
// Use directly in <img src={dataUrl} />
```

Signing the QR payload with a secret (prevent forgery):
```js
// lib/api/qr/sign-handler.js
import crypto from 'crypto';

export function signPayload(payload, secret) {
  const data = JSON.stringify(payload);
  const sig  = crypto.createHmac('sha256', secret).update(data).digest('hex');
  return { ...payload, sig };
}

export function verifyPayload(payload, secret) {
  const { sig, ...rest } = payload;
  const expected = crypto.createHmac('sha256', secret).update(JSON.stringify(rest)).digest('hex');
  return crypto.timingSafeEqual(Buffer.from(sig, 'hex'), Buffer.from(expected, 'hex'));
}
```

---

## SW Caching for QR Scanner Assets

Make sure these are in `OFFLINE_URLS` in the service worker:
```js
'/qr-scanner.min.js',
'/qr-scanner-worker.min.js',
```

And use cache-first strategy for them (already handled by the generic `url.pathname.startsWith('/qr-scanner')` rule in the SW fetch handler).

---

## Common QR Scanner Pitfalls

| Pitfall | Fix |
|---------|-----|
| Camera flickering on every parent render | Store `onDetected` in a `useRef`, empty `useEffect` deps |
| Worker 404 offline | Copy worker to `/public`, cache with SW |
| "NotAllowedError" on mobile | Ensure HTTPS (PWA requirement); prompt user for camera permission |
| Two competing camera streams | Don't call `getUserMedia` yourself — let `QrScanner` own the stream |
| Blob URL memory leak | Track blob URLs and call `URL.revokeObjectURL` in effect cleanup |
| Scanner not destroyed on navigate | Always call `.stop()` then `.destroy()` in useEffect cleanup return |
| `webpackIgnore` needed for dynamic import | Any `import()` with a runtime path needs `/* webpackIgnore: true */` |

---

## Camera Permission Request Pattern

Request permission proactively so the user isn't surprised when the scanner opens:

```js
async function requestCameraPermission() {
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: 'environment' } });
    // Immediately stop — just checking permission
    stream.getTracks().forEach(t => t.stop());
    return true;
  } catch (e) {
    console.warn('Camera permission denied', e);
    return false;
  }
}
```

Check permission state before showing the scan button:
```js
const result = await navigator.permissions.query({ name: 'camera' });
const hasPermission = result.state !== 'denied';
```
