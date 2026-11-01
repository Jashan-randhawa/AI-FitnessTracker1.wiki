# ⚡ Welcome to the FitTrack AI Technical Wiki

Welcome to the official technical wiki for **FitTrack AI** (Repository: [Jashan-randhawa/AI-FitnessTracker1](https://github.com/Jashan-randhawa/AI-FitnessTracker1) • Live Demo: [ai-fitness-tracker1.vercel.app](https://ai-fitness-tracker1.vercel.app)).

FitTrack AI is a production-grade, context-aware health, nutrition, and fitness operating system built on **React 19.3**, **TypeScript ~5.9**, **Tailwind CSS v4**, **Vite 8.x**, **Node.js 22 LTS (>=20.0.0)**, **Express 5.x**, **MongoDB Atlas (Mongoose 9.x)**, **Google Gemini**, and **OpenRouter Generative AI**.

---

## 🧭 Wiki Directory

| Section | Description | Canonical Repository Guide |
|---|---|---|
| 🚀 [**Getting Started**](Getting-Started) | Prerequisites, environment setup, database configuration, smoke testing, and local run guide | [docs/getting-started.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/getting-started.md) |
| 🏗️ [**Architecture & Tech Stack**](Architecture-and-Tech-Stack) | System topology, client/server boundaries, Mermaid blueprints, and directory structure | [docs/architecture.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/architecture.md) |
| 🧠 [**AI Core & Features**](AI-Core-and-Features) | FitBot personal coach, server-built biometrics context, Zod plan contracts, Gemini voice gym logger, Food Snap v2 vision, and daily AI budgets | [docs/features.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/features.md) |
| 📶 [**Offline Sync & Idempotency**](Offline-Sync-and-Idempotency) | Local IndexedDB queue, FIFO replay engine, atomic server write idempotency, and weigh-in conflict resolution | [docs/offline-sync.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/offline-sync.md) |
| 📊 [**Health Analytics & Tracking**](Health-Analytics-and-Tracking) | $O(N)$ daily totals engine, midnight rollover, timezone-safe weight tracking, Server-Sent Events (SSE), and data exports | [docs/features.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/features.md) |
| 🏋️ [**Workout Studio & Media**](Workout-Studio-and-Media) | 3-tab studio, sticky filter chips, persistent workout plans, live workout tracker with rest timer, and YouTube caching | [docs/features.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/features.md) |
| 🔌 [**API Reference**](API-Reference) | Complete REST endpoint documentation, rate limit rules, request/response models, and headers | [docs/api-reference.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/api-reference.md) |
| 🔐 [**Security & Authentication**](Security-and-Authentication) | Refresh token rotation (RTR), in-memory JWTs, dual OAuth + password account linking, and Brevo email resilience | [docs/security.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/security.md) |
| 📦 [**Modular Packages**](Modular-Packages) | 7 decoupled npm libraries published under `@jashan-randhawa/*` on GitHub Packages | [docs/packages.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/packages.md) |
| 🌐 [**Deployment Guide**](Deployment-Guide) | Production deployment runbooks for Vercel, Render/Railway, MongoDB Atlas, and Brevo | [docs/deployment.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/deployment.md) |
| 🧪 [**Testing & Observability**](Testing-and-Observability) | 872 automated tests (778 backend + 94 frontend), Prometheus metrics, health checks, and CI | [docs/testing.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/testing.md) |
| 📑 [**Engineering Audits & Changelog**](Engineering-Audits-and-Changelog) | Architecture audits, security reviews, RFC index, and milestone changelogs (v1.0.0 → v2.6.0+) | [docs/changelog.md](https://github.com/Jashan-randhawa/AI-FitnessTracker1/blob/main/docs/changelog.md) |

---

## ⚡ System Architecture at a Glance

```mermaid
graph TD
    Client["Client (React 19.3 + TypeScript + Tailwind v4 + Vite 8)"]
    Server["Server (Node.js 22 LTS + Express 5.x + Rate Limiter)"]
    DB[("Database (MongoDB Atlas)")]
    Redis[("Redis (24h Cache & Atomic Rate Limiter)")]
    OpenRouter["OpenRouter AI (LLM / Contextual Coaching)"]
    Gemini["Google Gemini (Food Snap Vision & Voice Logger)"]
    OpenMeteo["Open-Meteo (Live Weather & AQI)"]
    Brevo["Brevo API (Transactional Password Reset)"]
    YouTube["RapidAPI (YouTube Video Streaming)"]
    SSE["Server-Sent Events (/api/events)"]
    OfflineQ["Offline Storage (IndexedDB fittrack_offline_v2)"]

    Client -->|Direct Weather Forecast & AQI| OpenMeteo
    Client <-->|Offline Mutex / Queue| OfflineQ
    Client -->|REST API / Memory JWT Bearer| Server
    Server -->|Live Reactive Stream| SSE -->|Instant Sync| Client
    Server -->|Mongoose 9 ODM| DB
    Server -.->|24h TTL Video Cache & Distributed Limiter| Redis
    Server -->|Contextual Coaching / Chat / Planners| OpenRouter
    Server -->|Vision Analysis & Speech-to-Set Audio Parsing| Gemini
    Server -->|Password Reset Emails| Brevo
    Server -->|Workout Video Query| YouTube
```

---

## 🌟 Key Platform Highlights

- **🧠 Multimodal AI Vision & NLP**: Upload meal photos to calculate calories and macronutrients instantly via Gemini and OpenRouter vision models with single-roundtrip auto-save flows (`POST /api/image-analysis?autoSave=true`), or parse natural language meal descriptions.
- **🤖 Per-User Daily AI Quotas & Cost Metering**: Server-enforced daily token and call ceilings across FitBot, planners, Food Snap, and voice logging. Features UTC-day ledger tracking (`AiUsageDaily`), request-scoped `AsyncLocalStorage` usage collection across retries/fallbacks, and in-app usage warning banners.
- **📶 Offline Logging & Write Idempotency**: Resilient offline logging engine backed by IndexedDB (`fittrack_offline_v2`) with foreground FIFO replay, atomic server-side idempotency (`middleware/idempotency.js`), 7-day TTL retention, event-time weight conflict resolution, and real-time sync status UI.
- **🎙️ Hands-Free Gemini Voice Gym Logger**: Speak workout sets or upload audio recordings; multimodal AI parses exercise names, metric/imperial weight, reps, and RPE ratings into structured activity logs with deterministic regex fallback.
- **💬 FitBot Context-Aware Coach & Clinical Safety**: A personalized conversational coach referencing biometrics, daily calories, and past conversation memory, fortified with Zod schema validation for structured plans, clinical safe-harbor boundaries against hazardous dietary advice, exponential retries, automatic model fallback (`OPENROUTER_FALLBACK_MODEL`), bounded LRU caching, and sliding-window history truncation.
- **⚡ High-Performance $O(N)$ Daily Totals Engine (`dailyTotals.ts`)**: Pure TypeScript single-pass aggregation deriving today's metrics, activity streaks, and 7-day weekly aggregates in a single pass without quadratic re-parsing.
- **🌙 Live Midnight Rollover (`useToday` Hook)**: Automated date recalculation triggered at local midnight via `setTimeout` and re-armed on tab `visibilitychange`, keeping streaks, totals, and charts accurate without page reloads.
- **⚖️ Timezone-Safe Weight Tracking (`/api/weightlogs`)**: Historical weight records with ISO `localDay` derivation (`YYYY-MM-DD`), compound unique indexes with `partialFilterExpression` safeguarding legacy databases, and automated backfill scripts.
- **📡 Real-Time Server-Sent Events (SSE) Synchronization (`/api/events`)**: Ticket-authorized streaming updates keeping weight, hydration, and meal records synchronized instantly across multiple browser tabs and devices without page reloads.
- **📊 Daily & Range Summary Aggregations (`/api/summary/day`, `/api/summary/range`)**: High-performance server-side daily and date-range totals, calculating net calories, macro balances, and goal progress in a single pass.
- **🎯 Full-Stack Macro & Hydration Target Customization**: Profile and dashboard integration with customizable protein, carbohydrate, fat, and hydration goals, backed by intelligent automatic derivation (30/40/30 macro split, 2500 ml water).
- **📈 Weekly Insights Strip & Goal Reference Lines**: 4 summary tiles with zero-log safeguards, week-over-week trend comparisons (▲/▼ %), Recharts reference lines on calorie and macro chart tabs, and dynamic rose alerts on exceeded calorie targets.
- **🥗 Modern Glassmorphism Planners**: Redesigned Meal Planner and Activity Planner featuring single-day ("Today / 1-Day") and multi-day scheduling, smart presets, and one-click "Log to Tracker" integration.
- **🏋️ Comprehensive Workout Studio & Live Tracker**: 3-tab segmented studio (Videos, Today's Plan, Music), sticky mobile category filter chips with horizontal swipe gestures, persistent AI workout plans (`/api/workout-plans`), live workout tracker modal with weight/rep steppers, wall-clock rest timer with haptic feedback, and Punjabi pump playlists.
- **🔐 Hardened Auth & Token Rotation (RTR)**: In-memory client access tokens, single-flight Axios refresh interceptor, refresh token rotation with family reuse detection, HttpOnly cookies scoped to `/api/auth`, CSRF protection, and dual Google OAuth + password account linking.
- **🛡️ Brevo HTTPS Transactional Email with 5-Layer Resilience (F1–F5)**: Pure HTTPS Port 443 delivery with double-click interceptor, 60s active token debouncing, timeout disconnect safety, atomic Redis rate limiting, and end-to-end request tracing.
- **✉️ Signup & Profile Email Verification**: 24-hour cryptographic verification tokens, anti-enumeration endpoints, 60-second rate-limited resend debouncing with live countdown timers, unverified account warning alerts, and mobile-responsive status chips (`Verified` / `Pending Verification`).
- **📅 Interactive Calendar Heatmap**: Contribution-style 90-day activity and nutrition heatmaps with 4-level color intensity scaling, streak tracking, and interactive date selection across Food Log and Activity Log.
- **🛡️ Hardened Security & CodeQL Remediation**: Dual-tier rate limiting (IP-based and per-user `aiUserLimiter`), generic anti-enumeration password reset flows, strict DOM text XSS sanitization, cryptographically secure random token generation, and scoped CI workflow permissions (`permissions: contents: read`).
- **📱 Mobile-First Architecture**: Features a native-like fixed bottom navigation dock persisting cleanly across all views including FitBot AI Coach, dynamic `100dvh` viewport height, safe-area insets (`viewport-fit=cover`), and responsive card layouts.
- **🌤️ Outdoor Training Safety**: Live Open-Meteo weather forecasts and real-time Air Quality Index (AQI) tracking for outdoor workouts.
- **📦 Modular Package Ecosystem**: 7 standalone, decoupled npm libraries published under `@jashan-randhawa/*` on GitHub Packages.
- **📝 Role-Based Blog Administration (`requireAdmin`)**: Protected article publishing, editing, and deletion requiring database-enforced `isAdmin: true` credentials and field whitelisting.
- **🧪 Comprehensive Automated Testing**: **872 automated tests passing** (778 backend unit tests across 220 suites via native `node --test` + 94 frontend tests across 12 suites via Vitest), backed by a dual-job GitHub Actions CI pipeline running on Node.js 22 LTS with high-level security audits and live server smoke tests (`npm run test:smoke`).
