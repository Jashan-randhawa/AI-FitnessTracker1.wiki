# 🧪 Testing, Quality Assurance & Observability

FitTrack AI adheres to strict automated testing standards and production observability practices to ensure zero regressions, data integrity, and high uptime.

---

## 🧭 Testing Overview: 872 Automated Tests

The codebase is protected by **872 automated unit, integration, and contract tests**:
- **778 Backend Tests** across 220 test suites running on Node.js 22 LTS native test runner (`node --test`).
- **94 Frontend Tests** across 12 test suites running on Vitest and React Testing Library.

```text
┌────────────────────────────────────────────────────────┐
│                   872 Automated Tests                  │
├──────────────────────────┬─────────────────────────────┤
│   Backend: 778 Tests     │     Frontend: 94 Tests      │
│  (node:test / 220 suites)│  (Vitest / 12 suites)       │
└──────────────────────────┴─────────────────────────────┘
```

---

## ⚙️ 1. Backend Test Suite (`server/`)

Backend tests leverage Node.js's built-in native test runner (`node --test`), eliminating third-party test framework overhead and dependency bloat.

### Running Backend Tests
```bash
cd server
npm test
```

### Coverage Domains
- **Daily AI Budgets & Cost Metering (`aiBudget.test.js`, `aiBudgetEnforcement.test.js`, `aiBudgetMonitoring.test.js`)**:
  - Verifies token normalization across OpenRouter and Gemini providers.
  - Tests atomic MongoDB `$inc` updates and duplicate key race condition recovery (`E11000`).
  - Validates `HTTP 429` quota rejection contracts and `Retry-After` calculation.
  - Verifies Prometheus metric counters for tokens and call exhaustion.
- **Offline Sync & Replay Idempotency (`offlineSync.test.js`, `phaseD-chat-actions.test.js`)**:
  - Validates `IdempotencyKey` atomic claims, duplicate request handling (`409 Conflict`), and payload mismatch rejection (`422 Unprocessable Entity`).
  - Verifies event-time weight conflict resolution (`200 OK` with `X-Conflict: stale-ignored`).
  - Tests date range bounds enforcement (rejecting entries $> 5$ minutes in future or $> 30$ days old).
- **Authentication & Token Rotation (`refreshToken.test.js`, `phase1-datamodel.test.js`, `phase2-session-safety.test.js`)**:
  - Tests refresh token rotation (RTR), family lineage generation, and instant revocation upon replay anomaly detection.
  - Verifies rolling 5-password history protection and bcrypt hashing.
  - Tests `verifyCsrfAndOrigin` middleware guards.
- **Transactional Email Resilience (`passwordReset.test.js`)**:
  - Verifies 60-second active token debouncing.
  - Tests timeout disconnect handling (`brevo_timeout`) without duplicate sends.
  - Verifies anti-enumeration responses.
- **Image Pipeline & Security (`imageValidation.test.js`, `foodSnapVision.test.js`)**:
  - Tests binary magic-byte inspection (JPEG, PNG, WebP) independent of headers.
  - Verifies 4MB buffer caps (`HTTP 413`) and 50 MP resolution limits (`HTTP 400`).

---

## 💻 2. Frontend Test Suite (`client/`)

Frontend tests utilize **Vitest 5.0.5** with `@testing-library/react` and `jsdom`.

### Running Frontend Tests
```bash
cd client
npm test
```

### Coverage Domains
- **Offline Queue Engine & Storage Adapters (`offlineQueue.test.ts`, `offlineSyncQueue.test.ts`)**:
  - Tests IndexedDB storage, schema versioning, and in-memory fallback transitions.
  - Validates Zod mutation schema enforcement prior to queue insertion.
  - Tests FIFO drain mechanics, exponential backoff timers, and session pause (`needs_auth`).
- **Sync UI Components & Optimistic Reconciliation (`syncIndicator.test.tsx`, `offlinePageWiring.test.tsx`)**:
  - Verifies `SyncStatusIndicator` states and `aria-live="polite"` accessibility announcements.
  - Tests optimistic row rendering and temporary `tmp-*` ID replacement upon replay.
  - Tests `LogoutWarningModal` purge guarantees.
- **AI Budget Warning Banners (`aiUsageBanner.test.tsx`)**:
  - Verifies amber alert display at $\ge 80\%$ daily quota and red disabled state at $100\%$ exhaustion.
- **Daily Totals Engine**:
  - Validates $O(N)$ calculation of calories, macronutrients, and streak continuity.

---

## 🚦 3. Automated Server Smoke Test (`smoke-test.js`)

FitTrack AI includes a standalone server boot and endpoint verification script (`server/scripts/smoke-test.js`):
```bash
cd server
npm run test:smoke
```

### What It Verifies
1. Boots an ephemeral test instance or connects to a running server target (`SMOKE_TARGET_URL`).
2. Probes `GET /api/health` to confirm HTTP 200 and healthy MongoDB connection state.
3. Probes `GET /api/news/headlines` to verify headline caching.
4. Validates public article endpoints (`GET /api/blogs`).
5. Confirms that sensitive routes correctly reject unauthenticated requests with `401 Unauthorized`.

---

## 🔄 4. GitHub Actions CI/CD Pipeline

The repository is guarded by a dual-job GitHub Actions workflow (`.github/workflows/ci.yml`) executed on every pull request and push to `main`:

```mermaid
flowchart LR
    Push["Push / PR Event"] --> Security["Security & Dependency Audit\n(npm audit + ci-guard-email.js)"]
    Push --> TestServer["Server Job (Node 22 LTS)\n(npm test + smoke test)"]
    Push --> TestClient["Client Job (Node 22 LTS)\n(npm test + npm run build)"]
    
    Security --> MergeCheck{"All Passed?"}
    TestServer --> MergeCheck
    TestClient --> MergeCheck
    MergeCheck -->|Yes| Deploy["Ready for Deployment"]
```

- **Runtime**: Node.js 22 LTS on Ubuntu Latest.
- **Least-Privilege Scoping**: `permissions: contents: read`.
- **Automated Email Dependency Scanner (`server/scripts/ci-guard-email.js`)**: Prevents forbidden legacy mail packages from being accidentally introduced.
- **CodeQL Integration**: Nightly and per-PR static code analysis.

---

## 📊 5. Production Observability & Prometheus Metrics

FitTrack AI provides comprehensive production metrics exposition via `GET /api/metrics` (protected by `METRICS_TOKEN` Bearer authentication):

### Registered Prometheus Metrics
- `ai_requests_total`: Total AI requests tagged by feature (`fitbot_chat`, `food_snap`, etc.) and status (`success`, `budget_exceeded`, `provider_error`).
- `ai_tokens_total`: Total tokens consumed across prompt, completion, and fallback estimations.
- `ai_provider_calls_total`: Number of upstream calls dispatched to OpenRouter and Gemini.
- `ai_provider_latency_seconds`: Histogram tracking upstream AI response latency.
- `ai_budget_exhausted_total`: Count of daily budget limit encounters.
- `ai_users_near_budget`: Gauge of users currently exceeding 80% daily quota.
- `ai_users_over_budget`: Gauge of users currently blocked at 100% quota.

### Health Check Endpoint (`GET /api/health`)
Returns live application health:
```json
{
  "status": "healthy",
  "uptime": 86420,
  "timestamp": "2026-11-01T08:00:00.000Z",
  "database": {
    "status": "connected",
    "readyState": 1
  }
}
```
