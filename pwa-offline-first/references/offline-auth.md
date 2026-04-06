# Offline Authentication Reference

Derived from `/lib/offlineSession.js`, `/lib/useCurrentUser.js`, and `/lib/useAuth.js` in the Parker PWA.

The key challenge: JWTs are validated server-side, but when offline the server is unreachable.  
Solution: **cache the session in `localStorage` at login time** with a TTL.

---

## Auth Architecture

```
Online login flow:
  User → POST /api/auth/login → server validates creds → returns JWT + userData
    → client stores JWT in localStorage ('authToken')
    → client stores offline session { userData, authToken, expiresAt } in localStorage
    → client marks offlineReady

Offline subsequent visits:
  App loads → check for authToken → server unreachable → read offlineSession
    → if valid (not expired) → set currentUser from session
    → if expired or missing → redirect to login (server is required)
```

---

## Offline Session Manager

```js
// lib/offlineSession.js
const SESSION_KEY = 'app_offline_session';
const DEFAULT_EXPIRY_HOURS = 24;

export class OfflineSessionManager {
  static storeSession(userData, authToken, expiryHours = DEFAULT_EXPIRY_HOURS) {
    try {
      const session = {
        userData,
        authToken,
        createdAt: Date.now(),
        expiresAt: Date.now() + expiryHours * 3_600_000,
        version: 1,
      };
      localStorage.setItem(SESSION_KEY, JSON.stringify(session));
      return session;
    } catch (e) {
      console.error('Failed to store offline session:', e);
      return null;
    }
  }

  static getSession() {
    try {
      const raw = localStorage.getItem(SESSION_KEY);
      if (!raw) return null;
      const session = JSON.parse(raw);
      if (Date.now() > session.expiresAt) {
        this.clearSession();
        return null;
      }
      return session;
    } catch (e) {
      this.clearSession(); // Remove corrupted data
      return null;
    }
  }

  static clearSession() {
    try { localStorage.removeItem(SESSION_KEY); } catch (_) {}
  }

  static isSessionValid() {
    return !!this.getSession();
  }

  static getTimeRemaining() {
    const session = this.getSession();
    if (!session) return 0;
    return Math.max(0, session.expiresAt - Date.now());
  }

  static getTimeRemainingText() {
    const ms = this.getTimeRemaining();
    if (ms <= 0) return 'expired';
    const hours = Math.floor(ms / 3_600_000);
    const minutes = Math.floor((ms % 3_600_000) / 60_000);
    if (hours > 0) return `${hours}h ${minutes}m`;
    return `${minutes}m`;
  }
}

// Convenience exports
export const storeOfflineSession = (u, t, h) => OfflineSessionManager.storeSession(u, t, h);
export const getOfflineSession  = ()         => OfflineSessionManager.getSession();
export const clearOfflineSession = ()        => OfflineSessionManager.clearSession();
```

---

## Login Endpoint

Store the offline session immediately after a successful login:

```js
// pages/api/auth/login.js
import jwt from 'jsonwebtoken';
import bcrypt from 'bcryptjs';
import { getDb } from '../../../lib/db';

export default function handler(req, res) {
  if (req.method !== 'POST') return res.status(405).end();
  const { username, password } = req.body || {};

  const db = getDb();
  const user = db.prepare('SELECT * FROM Usuario WHERE username = ?').get(username);
  if (!user) return res.status(401).json({ error: 'Invalid credentials' });

  const valid = bcrypt.compareSync(password, user.password_hash);
  if (!valid) return res.status(401).json({ error: 'Invalid credentials' });

  const token = jwt.sign(
    { id: user.id, username: user.username, rol: user.rol },
    process.env.JWT_SECRET || 'dev_secret',
    { expiresIn: '7d' }
  );

  // ⚠️ Include all fields needed for offline auth in the userData payload
  const userData = { id: user.id, username: user.username, rol: user.rol, nombre: user.nombre };

  res.status(200).json({ token, user: userData });
}
```

Client-side, after receiving the response:
```js
// After successful login
localStorage.setItem('authToken', token);
storeOfflineSession(userData, token, 24); // expires in 24h
```

---

## `useCurrentUser` Hook

```js
// lib/useCurrentUser.js
import { useState, useEffect } from 'react';
import { getOfflineSession } from './offlineSession';

export function useCurrentUser() {
  const [currentUser, setCurrentUser] = useState(null);
  const [loading, setLoading] = useState(true);
  const [isOffline, setIsOffline] = useState(false);

  useEffect(() => {
    async function fetchCurrentUser() {
      const token = localStorage.getItem('authToken');
      const offline = !navigator.onLine;
      setIsOffline(offline);

      // No token → check for valid offline session
      if (!token) {
        const session = getOfflineSession();
        if (session) {
          setCurrentUser(session.userData);
          setIsOffline(true);
        }
        setLoading(false);
        return;
      }

      // Offline with token → use cached session
      if (offline) {
        const session = getOfflineSession();
        if (session) setCurrentUser(session.userData);
        setLoading(false);
        return;
      }

      // Online → validate with server
      try {
        const res = await fetch('/api/auth/me', {
          headers: { Authorization: `Bearer ${token}` },
        });
        if (res.ok) {
          const data = await res.json();
          setCurrentUser(data.user);
          // Refresh offline session with latest server data
          storeOfflineSession(data.user, token, 24);
        } else {
          // Token invalid on server
          localStorage.removeItem('authToken');
          clearOfflineSession();
          setCurrentUser(null);
        }
      } catch (e) {
        // Network error (despite navigator.onLine) → fall back to offline session
        const session = getOfflineSession();
        if (session) {
          setCurrentUser(session.userData);
          setIsOffline(true);
        }
      } finally {
        setLoading(false);
      }
    }

    fetchCurrentUser();
  }, []);

  return { currentUser, loading, isOffline };
}
```

---

## Route Guards

```js
// lib/useAuth.js
import { useEffect } from 'react';
import { useRouter } from 'next/router';
import { useCurrentUser } from './useCurrentUser';

// For admin pages
export function useAdminAuth(allowedRoles = ['super_admin', 'admin']) {
  const { currentUser, loading, isOffline } = useCurrentUser();
  const router = useRouter();

  useEffect(() => {
    if (loading) return;
    if (!currentUser) { router.push('/admin/login'); return; }
    if (!allowedRoles.includes(currentUser.rol)) {
      // Fallback: qr_scanner role goes to dashboard
      router.push(currentUser.rol === 'qr_scanner' ? '/dashboard' : '/admin/login');
    }
  }, [currentUser, loading, router, allowedRoles]);

  return { currentUser, loading, isOffline };
}

// For QR scanner pages
export function useQRAuth() {
  const { currentUser, loading, isOffline } = useCurrentUser();
  const router = useRouter();

  useEffect(() => {
    if (loading) return;
    const allowed = ['qr_scanner', 'admin', 'super_admin'];
    if (!currentUser || !allowed.includes(currentUser.rol)) {
      router.push('/admin/login');
    }
  }, [currentUser, loading, router]);

  return { currentUser, loading, isOffline };
}
```

Usage:
```jsx
export default function DashboardPage() {
  const { currentUser, loading, isOffline } = useQRAuth();
  if (loading) return <p>Loading...</p>;
  if (!currentUser) return null; // redirect in progress
  return <Dashboard user={currentUser} isOffline={isOffline} />;
}
```

---

## Logout

```js
// pages/api/auth/logout.js
export default function handler(req, res) {
  // Stateless JWT — just clear client-side storage
  res.status(200).json({ ok: true });
}
```

Client-side `useLogout` hook:
```js
// lib/useLogout.js
import { useRouter } from 'next/router';
import { clearOfflineSession } from './offlineSession';

export function useLogout() {
  const router = useRouter();

  return async function logout() {
    localStorage.removeItem('authToken');
    clearOfflineSession();
    try {
      await fetch('/api/auth/logout', { method: 'POST' });
    } catch (_) {}
    router.push('/admin/login');
  };
}
```

---

## Key Security Considerations

1. **`localStorage` is readable by JS on the same origin** — acceptable for offline-first enterprise apps but note the tradeoff vs `httpOnly` cookies.
2. **JWT secret must be in an environment variable** (`process.env.JWT_SECRET`). Never hardcode.
3. **Offline session TTL**: 24 hours by default. Shorten for high-security use cases.
4. **Role is embedded in the session** — server cannot revoke a role mid-session while offline. Design around this (e.g. short TTL, or show "limited mode" warning).
5. **Never expose the password hash or sensitive fields** in the JWT payload or offline session.

---

## Roles Reference

| Role | Permissions |
|------|-------------|
| `super_admin` | Full admin access + user management |
| `admin` | Admin access excluding user management |
| `qr_scanner` | Dashboard only — scan QR codes, log access events |

Add roles to the JWT payload and mirror them in the offline session `userData`.
