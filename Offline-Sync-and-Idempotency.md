# 📶 Offline Logging Queue & Write Idempotency

FitTrack AI provides a resilient, privacy-preserving offline logging architecture. When network connectivity drops, users can continue logging water, weight, meals, and workouts seamlessly. Entries are validated locally, persisted in IndexedDB, rendered optimistically with pending badges, and drained chronologically with durable server-side idempotency once connectivity returns.

---

## 🧭 Architecture Decision Record (ADR): Offline Sync Strategy

### Context
Offline mutation replay in web applications typically follows one of two paradigms:
1. **Service Worker Background Sync**: Offloading replay to a Service Worker via the `SyncManager` API.
2. **Foreground Client Engine**: Replaying queued mutations from the application lifecycle (online listeners, tab visibility, heartbeat polling, and manual sync buttons).

### Decision
**FitTrack AI chose NOT to introduce a Service Worker for mutation replay.**

### Key Rationale
1. **Memory-Only Access Token Architecture**: To eliminate persistent token theft (XSS or malicious storage access), client JWT access tokens are held strictly in JavaScript memory (`client/src/configs/authToken.ts`). A Service Worker running in a background thread cannot access window memory and cannot attach the required `Authorization: Bearer <token>` headers.
2. **Cookie Path Scoping**: Refresh token cookies are `HttpOnly` and scoped strictly to `/api/auth` (`/api/auth/refresh`). A Service Worker cannot intercept or leverage this cookie to authenticate arbitrary mutations against `/api/waterlogs`, `/api/weightlogs`, `/api/foodlogs`, or `/api/activitylogs`.
3. **Safari iOS WebKit Incompatibility**: The Background Sync API (`PeriodicSyncManager` / `SyncManager`) is not supported on WebKit or iOS Safari. Relying on Service Worker background sync would leave mobile web iOS users completely without sync capability.
4. **UI State Reconciliation**: Managing queue reconciliation (updating React state, merging temporary `tmp-*` IDs with server IDs, suppressing SSE duplication) inside the window execution context avoids multi-threaded race conditions and cache invalidation bugs.

### Future Service Worker Guidelines
If a Service Worker or PWA manifest is introduced in future releases:
- The Service Worker must be strictly restricted to static asset caching (app shell: HTML, JS, CSS, fonts, and icons).
- The Service Worker must never intercept, store, retry, or process health logging mutations or authentication tokens. All mutation lifecycles must remain under `client/src/offline/`.

---

## 📋 Data Model & Supported Actions

Only safe, user-scoped health metrics are permitted in the offline queue. AI prompts, profile modifications, and authentication requests are never queued offline.

| Mutation Kind | Action Description | Target Route & Method | Payload Bounds & Validation |
|---|---|---|---|
| `water_add` | Quick water log entry | `POST /api/waterlogs` | `amount`: 1 to 10,000 ml; ISO date |
| `weight_log` | Daily weight weigh-in | `POST /api/weightlogs` | `weightKg`: 20 to 400 kg; ISO date; `localDay` (YYYY-MM-DD); notes |
| `food_add` | Food item logging | `POST /api/foodlogs` | `name`: 1–100 chars; `calories`: 0–20,000 kcal; `protein`/`carbs`/`fat`: 0–2,000 g |
| `activity_add` | Workout session logging | `POST /api/activitylogs` | `activity`: 1–100 chars; `duration`: 1–1,440 min; `caloriesBurned`: 0–10,000 |

### Queued Mutation Structure
```typescript
interface QueuedMutation {
  id: string;                       // Local UUID v4
  userId: string;                   // Scoped user identifier
  kind: OfflineMutationKind;        // 'water_add' | 'weight_log' | 'food_add' | 'activity_add'
  payload: Record<string, unknown>; // Zod-validated payload
  idempotencyKey: string;           // 36-char RFC UUID sent in Idempotency-Key header
  createdAt: number;                // Epoch timestamp in ms
  eventDate: string;                // ISO 8601 string of user interaction time
  localDay?: string;                // YYYY-MM-DD captured at time of logging
  status: 'pending' | 'syncing' | 'failed' | 'needs_auth' | 'conflict' | 'expired';
  attempts: number;                 // Retry counter
  nextAttemptAt?: number;           // Epoch timestamp for next backoff retry
  lastErrorCode?: string;           // HTTP error code or network error string
  localTempId?: string;             // Temporary optimistic row ID ('tmp-*')
}
```

---

## 💾 Storage Layer & Privacy Safeguards

- **Primary Adapter**: IndexedDB (`fittrack_offline_v2` database, `mutations_v2` object store) indexed by `userId` and `createdAt`.
- **Fallback Adapter**: In-memory `MemoryStorageAdapter` for environments where IndexedDB is blocked (such as private browsing restrictions). Plaintext `localStorage` is explicitly avoided for health metrics.
- **Strict Privacy**: No passwords, tokens, email addresses, or user profiles are stored in the offline queue.
- **User Scoping**: Every database query is filtered strictly by the authenticated user's ID (`userId`). Switching accounts on the same browser prevents data cross-contamination.
- **Logout Privacy Guard (`LogoutWarningModal`)**: If a user attempts to log out with pending items in the queue, a modal prompts them:
  - **Sync First**: Attempts to replay all pending items immediately if online.
  - **Discard and Log Out**: Completely purges local offline items (`deleteQueue(userId)`) to prevent sensitive data leakage on shared devices.
- **Session Expiry Handling**: If the user's access token expires while offline, mutations are marked `needs_auth` and preserved safely in IndexedDB until the user re-authenticates.

---

## 🔄 Replay Engine & Server Idempotency

Mutations are replayed strictly in FIFO order (oldest `createdAt` first). Each outgoing request includes:
- `Idempotency-Key`: UUID v4 matching the mutation's key.
- `X-Timezone`: User's local timezone (e.g., `America/New_York`).

### Server Idempotency Middleware (`server/src/middleware/idempotency.js`)
Mounted on all health write endpoints:
- **Atomic Claim**: Performs an atomic insert into the `IdempotencyKey` collection using a compound unique index `{ user: 1, key: 1 }`.
- **In-Flight Deduplication**: If a duplicate request arrives while the original operation is still processing, the server returns `409 Conflict` with code `IDEMPOTENCY_IN_PROGRESS` and `Retry-After: 1`.
- **Replayed Responses**: Completed operations cache the HTTP status code and response payload. Future replays return the cached response with the header `Idempotency-Replayed: true`.
- **Payload Verification**: If the same key is reused with a different HTTP method, route, or request payload, the server returns `422 Unprocessable Entity` (`IDEMPOTENCY_KEY_REUSED`).
- **Durable Retention**: `IdempotencyKey` entries carry an `expiresAt` field indexed with a 7-day TTL (`IDEMPOTENCY_TTL_HOURS`, default 168 hours).

---

## ⚖️ Event-Time Weight Conflict Resolution

Because weight logs have a single-entry constraint per user per calendar day (`localDay`):
1. When an offline weigh-in replays for an existing same-day record, the server compares the incoming event's `date` timestamp with the existing record's timestamp.
2. If the incoming event is **older** than the stored record, the server ignores the write, leaves `User.weight` untouched, suppresses SSE broadcasts, and returns `200 OK` with the header `X-Conflict: stale-ignored`.
3. If the incoming event is **newer**, the server updates the record and synchronizes `User.weight`.

---

## 🖥️ UI Components & User Feedback

1. **`SyncStatusIndicator`**:
   - Header badge displaying real-time status: `synced` (emerald), `syncing` (blue pulse), `offline` (slate), `waiting` (amber), `needs_auth` (rose), or `attention` (red).
   - Screen-reader accessible with `aria-live="polite"` status announcements.
2. **`SyncQueueSheet`**:
   - Responsive bottom sheet allowing users to view pending entries, see exact error causes, trigger manual retries, or discard stalled items.
3. **Optimistic Row Reconciliation**:
   - Logs render immediately with temporary IDs (`tmp-*`) and amber "Pending" badges.
   - When the replay engine completes, an event swaps the temporary ID for the permanent MongoDB ObjectId without screen jitter or duplicate entries.
