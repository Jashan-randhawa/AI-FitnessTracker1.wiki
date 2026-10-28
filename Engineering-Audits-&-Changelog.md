# 📑 Engineering Audits, RFCs & Changelog

This page documents the foundational engineering assessments, root-cause analyses (RCAs), security audits, and version release changelogs conducted on the **FitTrack AI** platform.

---

## 🧭 Navigation
- [1. Release Changelog (v1.0.0 → v2.6.0)](#1-release-changelog)
- [2. Report 1: CI Failure Root Cause Analysis & Verified Fix](#2-report-1-ci-failure-root-cause-analysis--verified-fix)
- [3. Report 2: Maintenance Plan Verification & Security Audit](#3-report-2-maintenance-plan-verification--security-audit)
- [4. Report 3: FitBot AI Assistant Review, Logging & Maintenance Plan](#4-report-3-fitbot-ai-assistant-review-logging--maintenance-plan)
- [5. Report 4: Package Release Assessment & Modular Monorepo Plan](#5-report-4-package-release-assessment--modular-monorepo-plan)
- [6. Report 5: Phase H Model Evaluation & Release Readiness Evidence](#6-report-5-phase-h-model-evaluation--release-readiness-evidence)

---

## 1. Release Changelog

### Version 2.6.0 (2026-10-27) — Blog Admin Authz, React Compiler Compliance, CodeQL Remediation & Test Expansion
- **🔐 Admin-Only Blog Operations & Field Whitelisting**:
  - Blog post creation, updates, and deletion are strictly protected by `requireAdmin` middleware. Non-admin users attempting to write receive `403 Forbidden`.
  - Enforced strict field whitelisting on create and update operations (`title`, `content`, `category`, `image`, `tags`).
- **🛡️ GitHub CodeQL Security Remediation**:
  - Sanitized DOM text rendering in `FoodLog.tsx` against cross-site scripting (XSS) code scanning alerts.
  - Replaced insecure pseudo-random generation with cryptographically secure random token generators.
  - Corrected incomplete string escaping and regex delimiters across service utilities.
  - Hardened GitHub Actions workflow permissions with explicit `permissions: contents: read`.
- **🧩 React Compiler Compliance**:
  - Refactored `AIAssistant.tsx` and related state hooks to fully comply with React Compiler rules, ensuring deterministic memoization and eliminating re-render lag.
- **📱 Workouts Studio Mobile Optimizations**:
  - Optimized sticky filter header with horizontal swipe scrolling and content grid alignment.
- **📦 Dependency Modernization**:
  - Bumped frontend libraries to `framer-motion@14.6.0`, `lucide-react@1.61.0`, `recharts@3.10.1`, `vite@8.3.5`, and `tailwindcss@4.3.3`.
  - Bumped backend libraries to `mongoose@9.11.3` and `@google/generative-ai@0.24.1`.
- **🧪 642 Automated Tests Passing**:
  - Server unit tests expanded to **635 passing tests across 176 test suites** running on Node's native test runner (`node --test`).
  - Client unit tests expanded to **7 passing tests** running on Vitest (`vitest run`).
  - Added live automated server boot smoke test (`scripts/smoke-test.js`).

### Version 2.5.0 (2026-10-18) — Workout Studio Audit, Persistent Plans API & Live Tracker
- **🏋️ Three-Tab Workout Studio**: Segmented tab control for **Videos**, **Today's Plan**, and **Music**.
- **💾 Persistent Workout Plans API (`/api/workout-plans`)**: Auto-loads active plan on mount, supports switching active plans, and auto-saves AI-generated routines.
- **⏱️ Live Workout Tracker Modal**: BottomSheet modal with drag-to-dismiss, weight/rep steppers (44px min tap targets), wall-clock accurate rest timer with haptic vibration, draft auto-save to `localStorage`, and "Finish & Log Session" button.
- **🚀 YouTube Proxy 24-Hour Caching**: Redis-backed 24-hour TTL caching with in-memory Map fallback.

### Version 2.4.1 (2026-10-02) — OAuth Callback Resilience, Mobile Chat Navigation & Profile Verification UI
- **🛡️ Google OAuth Callback Single-Execution Guard**: Frontend `GoogleCallback` utilizes a single-execution `useRef` lifecycle guard to eliminate duplicate OAuth code exchange triggers, timing-safe fragment scrubbing before React state changes, explicit URL parameter error code mapping (`access_denied`, `google_state_invalid`, `oauth_failed`), and an interactive fallback retry screen.
- **📱 Persistent Mobile Bottom Navigation & 100dvh Viewport**: Bottom navigation bar remains anchored during FitBot AI Coach usage with smooth flex layout, dynamic `100dvh` container height, safe-area inset protection, and blank prompt input placeholder.
- **✉️ Mobile Email Verification Layout & Symmetrical Sign-In Methods**: Responsive mobile cards for authentication methods and email verification status chips (`Verified` / `Pending Verification`), 60s cooldown debouncing with live countdown timer, and unverified account alert banner.

### Version 2.4.0 (2026-10-01) — Email Delivery Resilience (F1–F5) & Profile Customization
- **🛡️ 5-Layer Password Reset Resilience (F1–F5)**:
  - **F1 (Double-Click Interceptor)**: Synchronous `useRef` guard blocks rapid double-clicks on submit/resend before React state re-renders.
  - **F2 (60s Token Debounce)**: Suppresses duplicate reset token generation and Brevo email dispatches if an active token was issued within 60 seconds.
  - **F3 (Retry Hardening)**: Halts retry loops immediately on request timeouts to eliminate duplicate email dispatches after remote acceptance.
  - **F4 (Distributed Rate Limiting)**: Atomic Redis rate limiting with automatic in-memory fallback.
  - **F5 (Request Tracing)**: End-to-end `requestId` propagation across controllers, background dispatch, and security audit logs.
- **👤 Profile Username Customization**: Live username editing in Profile with length validation (3–30 characters), case-insensitive collision checks returning `409 Conflict`, and zero-reload state synchronization.

### Version 2.3.0 (2026-10-01) — Unified Dual Sign-In Architecture (Google OAuth + Password)
- **One Account, Two Sign-In Methods**: Enables linking Google OAuth and standard password credentials to a single shared MongoDB record.
- **6-Case Account Linking Matrix**: Automated safe linking, mismatch rejection, and unverified account reclaiming.
- **Session Safety & Instant Revocation**: Real-time token revocation on password change/reset via `passwordChangedAt` verification, plus 15-minute step-up authentication.
- **Unified Password Policy & History Prevention**: Rolling 5-password history protection blocking password reuse.
- **Signup Email Verification Flow**: Built-in 24-hour verification tokens with dedicated confirmation screens.

### Version 2.1.0 (2026-09-28) — Modular Packages & Resilient AI Architecture
- **📦 Modular Packages Ecosystem**: Published 7 decoupled, production-grade npm packages to **GitHub Packages** under `@jashan-randhawa/*`.
- **🧠 FitBot Voice & UX Upgrades**: Integrated Speech-to-Text (STT) voice input and Web Speech API Text-to-Speech (TTS) read-aloud playback, instant `AbortController` generation stopping, native Markdown tables, collapsible plan cards, and audio completion chimes.
- **🛡️ Backend Reliability**: `OPENROUTER_FALLBACK_MODEL` failover to Gemini 2.0 Flash, dual-tier rate limiting (30 req/min IP + 20 req/min user-keyed), production error masking (`MongoServerError`), `X-Request-Id` UUID correlation tracing, and automated secret scrubbing.

### Version 2.0.1 (2026-09-27) — Critical Security & Dependency Audit
- **Critical CVE Patch**: Bumped `jspdf` to `^4.2.1` in client, pulling patched `dompurify@3.4.16` and resolving confirmed critical XSS advisory in the dependency tree.
- **Multer Upgrade**: Bumped `multer` from `1.4.x` to `2.4.0` resolving denial-of-service (DoS) advisories.
- **Rate Limiting Hardening**: Installed `express-rate-limit@8.7.0` across auth routes (`5 req/15m`), password reset (`3 req/15m`), AI endpoints (`30 req/m`), and YouTube search proxy (`30 req/m`).

---

## 2. Report 1: CI Failure Root Cause Analysis & Verified Fix

### Problem
GitHub Actions CI failed at the `Run unit tests` step on `node --test test/**/*.test.js`.

### Confirmed Root Cause
1. **Runner Shell**: GitHub Actions executes `/usr/bin/bash` without the non-default `globstar` option enabled. Because test files reside directly in `server/test/`, bash treated `**` as a single `*` matching only subfolders.
2. **Node 20 Runtime**: Native CLI glob parsing in `node --test` arguments was only introduced in Node.js 21.0.0 (`#47653`). Since CI pinned Node.js 20 LTS, Node treated the unmatched glob string as a literal missing file path.

### Resolution
Updated the test script in `server/package.json` to a single-level wildcard expanded universally by POSIX shells:
```json
"test": "node --test test/*.test.js"
```
Result: All tests passing cleanly across all Node LTS releases.

---

## 3. Report 2: Maintenance Plan Verification & Security Audit

All 18 maintenance and security items were verified via independent byte-for-byte local reproductions:
- **Zero-Vulnerability Baseline**: `npm audit` across client and server confirms 0 known vulnerabilities.
- **OAuth Token Leak Protection**: Fragment-based OAuth `#access_token=` prevents tokens leaking into browser history and HTTP Referer headers.
- **Rate Limiting Protection**: `express-rate-limit` prevents brute force on auth and credit exhaustion on OpenRouter endpoints.
- **Production Error Masking**: `MongoServerError` and Mongoose internals masked with generic client messages when `NODE_ENV === 'production'`.

---

## 4. Report 3: FitBot AI Assistant Review, Logging & Maintenance Plan

- **Transient Error Retries**: 1–2 retries with randomized exponential backoff on 429/5xx and network timeouts.
- **Automatic Model Failover**: Automatic fallback to Gemini 2.0 Flash (`OPENROUTER_FALLBACK_MODEL`) on primary model hiccups.
- **Structured JSON Logging**: Standardized JSON logs with automated secret scrubbing (passwords, tokens, API keys).
- **Request Tracing**: Persistent `X-Request-Id` headers assigned to every incoming request.
- **Sliding-Window History Truncation**: Enforced 50-message cap, 8,000-char single-message limit, and graceful truncation above 40,000 chars.

---

## 5. Report 4: Package Release Assessment & Modular Monorepo Plan

7 decoupled packages were evaluated across Cohesion, Coupling, Reusability, Testability, and Uniqueness, and extracted to **GitHub Packages**:
- Generic contribution heatmap with 4-level color scales and timezone-safe streak calculations.
- Headless workout session hook managing volume math, sets, and rest timers.
- Resilient OpenRouter client with automated model failover and JSON parsing.
- Accessible Framer Motion presets with OS-level reduced motion support.
- Multi-entrypoint fitness math, speech/audio hooks, and multi-page PDF reporting.

---

## 6. Report 5: Phase H Model Evaluation & Release Readiness Evidence

Conducted empirical validation closing audit gaps identified during Phase 6 reviews:
- **10 Scripted Evaluation Scenarios (`scripts/live-model-eval.js`)**: Evaluated static prompt invariants, dietary constraint injection (nut/dairy-free), allergen non-guarantee disclosures, action proposal formatting (`<proposed_actions>`), XML tag breakout defense (`sanitizeUntrustedText`), and acute pain emergency stops.
- **Safe WeightLog Indexing & Backfills**: Guarded `{ user: 1, localDay: 1 }` with `partialFilterExpression: { localDay: { $type: 'string' } }`, preventing startup collisions on legacy null fields, backed by `scripts/backfill-weightlog-localday.js`.
- **Live Event Synchronization**: Verified Server-Sent Events with `kind: 'weight'` triggering immediate profile and dashboard re-fetches.
- **Tip Freshness**: Added 60-second ticker scheduling to refresh wellness tips immediately after the 30-minute throttle window.
