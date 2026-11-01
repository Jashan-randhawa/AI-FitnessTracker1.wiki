# 📑 Engineering Audits, RFCs & Release Changelog

This document maintains the historical changelog of version releases alongside the technical audits, Request for Comments (RFCs), and architectural evaluations conducted across the FitTrack AI lifecycle.

---

## 📋 Release Changelog

## [Unreleased]

---

### [[2.7.0](https://github.com/Jashan-randhawa/AI-FitnessTracker1/releases/tag/v2.7.0)] — 2026-11-01 (Offline Sync, AI Budgets & Hardening)
- **🔄 Offline Logging Queue & Write Idempotency**:
  - Implemented shared idempotency middleware (`server/src/middleware/idempotency.js`) mounted on `POST /api/waterlogs`, `/api/weightlogs`, `/api/foodlogs`, and `/api/activitylogs`.
  - Added atomic unique index claims on `{ user: 1, key: 1 }` preventing concurrent race duplicates with `409 Conflict` (`IDEMPOTENCY_IN_PROGRESS`).
  - Added durable 7-day TTL index on `expiresAt` with migration script (`server/scripts/migrate-idempotency-index.js`).
  - Implemented event-time weight conflict resolution: same-day weigh-ins are evaluated chronologically; older entries are acknowledged with `200 OK` and `X-Conflict: stale-ignored` without overwriting database state or triggering SSE noise.
  - Implemented client-side offline queue engine (`client/src/offline/`) with IndexedDB storage (`fittrack_offline_v2`), in-memory fallback, and FIFO replay with exponential backoff and jitter.
  - Added accessible UI feedback: `SyncStatusIndicator` with `aria-live="polite"`, `SyncQueueSheet` bottom sheet, and `LogoutWarningModal` with secure local queue purging.
- **🤖 Per-User Daily AI Quotas & Usage Metering**:
  - Implemented `AiUsageDaily` Mongoose model with UTC-day anchoring (`YYYY-MM-DD`), compound unique indexing, and 35-day TTL index.
  - Added pure `aiBudget.service.js` with atomic `$inc` updates, concurrent race mitigation (`E11000`), and fallback cost estimation floors.
  - Mounted `enforceAiBudget` middleware across all AI routes, evaluating quotas before external provider dispatch and returning `HTTP 429 Too Many Requests` (`AI_DAILY_BUDGET_EXCEEDED`) with `Retry-After` seconds.
  - Added request-scoped `AsyncLocalStorage` usage collector to track tokens across model retries, provider failovers, and JSON repairs.
  - Registered low-overhead Prometheus metrics (`ai_requests_total`, `ai_tokens_total`, `ai_budget_exhausted_total`) and exposed authenticated endpoints `GET /api/ai/usage` and `GET /api/ai/admin/top-consumers`.
  - Integrated in-app amber ($\ge 80\%$) and red ($100\%$) usage banners in `AIAssistant.tsx`.
- **📸 Food Snap v2 Image Pipeline**:
  - Added client-side image downscaling (`imageResize.ts`) to $\le 1,024$px, EXIF auto-rotation, transparent background canvas flattening, and stepped JPEG compression.
  - Implemented server-side binary magic-byte inspection (`imageValidation.js`) enforcing JPEG, PNG, and WebP formats, 4MB buffer ceilings, and 50 MP dimension limits.
- **🔒 Session Hardening & Token Rotation**:
  - Migrated client access tokens from `localStorage` to in-memory variables.
  - Added single-flight Axios refresh interceptor in `client/src/configs/api.ts` to deduplicate concurrent 401s.
  - Implemented refresh token rotation (RTR) with family lineage tracking and replay attack detection.

---

### [2.6.0] — 2026-10-27
- **🔐 Admin-Only Blog Writes**: Created `requireAdmin` middleware restricting article creation, updates, and deletion to authenticated accounts with `{ isAdmin: true }` in MongoDB.
- **🧩 React Compiler Compliance**: Refactored `AIAssistant.tsx` and custom hooks to satisfy React Compiler rules for optimized memoization.
- **📦 Dependency Upgrades**: Updated `lucide-react` 1.61, `framer-motion` 14.6, `recharts` 3.10, and `mongoose` 9.
- **🧪 Test Suite Expansion**: Expanded automated backend and frontend test suite to 635 unit tests.

---

### [2.4.0] — 2026-10-01
- **🛡️ Brevo HTTPS Transactional Email Resilience (F1–F5)**:
  - F1: Synchronous double-click interceptor (`useRef`) in `ForgotPassword.tsx`.
  - F2: 60-second active token debouncing in `passwordReset.service.js`.
  - F3: Timeout disconnect safety halting immediately without blind retries.
  - F4: Atomic multi-command (INCR + TTL) Redis rate limiting with memory fallback.
  - F5: Uniform anti-enumeration response contracts.

---

### [2.2.0] — 2026-09-15
- **🧠 FitBot Contextual Fitness Coaching**:
  - Implemented server-built fitness context service (`fitnessContext.service.js`).
  - Added Zod schema validation for structured meal and activity planner outputs.
  - Established clinical safety boundaries refusing extreme caloric deficits ($< 1,000$ kcal).
  - Introduced automated model fallback from `openai/gpt-4o-mini` to `google/gemini-2.0-flash-001`.

---

### [2.0.0] — 2026-08-01
- **⚡ Next-Gen Modernization**:
  - Migrated frontend to React 19, TypeScript ~5.9, Tailwind CSS v4, and Vite 8.
  - Migrated backend to Express 5 and Node.js 22 LTS.
  - Decoupled core modules into 7 standalone packages published to GitHub Packages.

---

### [1.0.0] — 2026-06-01
- **🎉 Initial Public Release**:
  - Core nutrition logging, activity logging, and hydration tracking.
  - Dual Google OAuth and password sign-in.
  - Interactive dashboard with dynamic goal rings and streak tracking.

---

## 📑 Canonical Engineering Reports & RFC Index

For granular architectural audits, design specifications, and formal verification evidence, refer to the canonical RFCs maintained in the repository:

| Report Document | Focus Area | Key Architectural Deliverables |
|---|---|---|
| [**ENGINEERING_REPORTS.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/ENGINEERING_REPORTS.md) | Technical Index | Complete index of engineering audits and design RFCs |
| [**ai-budget-audit.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/ai-budget-audit.md) | AI Cost Controls | Per-user daily token budgets, `AiUsageDaily` ledger, and latency bounds |
| [**offline-sync.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/offline-sync.md) | Offline Resilience | ADR on Service Worker exclusion, IndexedDB queue, and server write idempotency |
| [**fitbot-phase-1-audit.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/fitbot-phase-1-audit.md) | Biometric Context | Fitness context data model, timezone derivation, and privacy scoping |
| [**fitbot-phase-2-chat-reliability.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/fitbot-phase-2-chat-reliability.md) | Chat Reliability | Message deduplication, client cancellation with `AbortController`, and retry queues |
| [**fitbot-phase-3-contracts.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/fitbot-phase-3-contracts.md) | Schema Contracts | Zod 4 request/response validation schemas for structured meal and activity plans |
| [**fitbot-phase-4-contextual-coaching.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/fitbot-phase-4-contextual-coaching.md) | Coaching Intelligence | Model failover strategies, system prompt versioning, and clinical safety boundaries |
| [**fitbot-phase-5-adaptive-planners.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/fitbot-phase-5-adaptive-planners.md) | Adaptive Planning | Single-day and multi-day meal/workout generation with macro target alignment |
| [**fitbot-phase-6-release-readiness.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/fitbot-phase-6-release-readiness.md) | Release Review | Final architectural sign-off, rate limit verification, and test coverage gates |
| [**fitbot-phase-h-release-evidence.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/fitbot-phase-h-release-evidence.md) | Model Evaluation | Empirical live evaluation of model accuracy, guardrails, and error recovery |
| [**email-deliverability.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/email-deliverability.md) | Transactional Mail | Brevo HTTPS Port 443 integration and F1–F5 duplicate prevention architecture |
| [**monitoring-alerts.md**](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/monitoring-alerts.md) | Observability | Prometheus metrics reference, threshold alerts, and Grafana dashboards |

