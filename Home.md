# ⚡ Welcome to the FitTrack AI Wiki

Welcome to the official developer documentation and technical wiki for **FitTrack AI** (Repository: [Jashan-randhawa/AI-FitnessTracker1](https://github.com/Jashan-randhawa/AI-FitnessTracker1) • Live Demo: [ai-fitness-tracker1.vercel.app](https://ai-fitness-tracker1.vercel.app)).

FitTrack AI is a full-stack, intelligent health, nutrition, and fitness operating system powered by **React 19.3**, **TypeScript 5.9**, **Tailwind CSS v4**, **Vite 8.x**, **Node.js 22 LTS (>=20.0.0)**, **Express 5.x**, **MongoDB Atlas (Mongoose 9.x)**, **Google Gemini**, and **OpenRouter Generative AI**.

---

## 🧭 Wiki Directory

| Section | Description |
|---|---|
| 🚀 **[[Getting Started]]** | Prerequisites, environment configuration, database setup, unit test execution, and local run guide |
| 🏗️ **[[Architecture & Tech Stack|Architecture-and-Tech-Stack]]** | System architecture, frontend/backend stack, rate limiting, CI/CD pipeline, and project layout |
| 📦 **[[Modular Packages]]** | 7 decoupled npm libraries published under `@jashan-randhawa/*` on GitHub Packages |
| 📑 **[[Engineering Audits & Changelog|Engineering-Audits-and-Changelog]]** | Architecture audits, security reviews, CI failure RCA, and version release changelogs (v1.0.0 → v2.6.0) |
| 🧠 **[[AI Core & Features|AI-Core-and-Features]]** | FitBot coach, clinical safety, Zod plan contracts, Gemini voice gym logger, vision logging, NLP estimator, and glassmorphism planners |
| 📊 **[[Health Analytics & Tracking|Health-Analytics-and-Tracking]]** | $O(N)$ daily totals engine, midnight rollover, timezone-safe weight tracking, Server-Sent Events (SSE), weekly insights, and macro targets |
| 🏋️ **[[Workout Studio & Media|Workout-Studio-and-Media]]** | 3-tab studio, sticky mobile filter chips, persistent workout plans, live workout tracker with rest timer, YouTube caching, and Punjabi pump playlists |
| 🔌 **[[API Reference]]** | Complete REST endpoint documentation, rate limit rules, request/response models, and JWT authentication |
| 🌐 **[[Deployment Guide]]** | Production deployment strategies for Vercel, Render/Railway, MongoDB Atlas, and Brevo |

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

    Client -->|REST API / JWT Bearer| Server
    Server -->|Live Reactive Stream| SSE -->|Instant Sync| Client
    Client -->|Direct Weather Forecast & AQI| OpenMeteo
    Server -->|Mongoose 9 ODM| DB
    Server -.->|24h TTL Video Cache & Distributed Limiter| Redis
    Server -->|Contextual Coaching / Chat| OpenRouter
    Server -->|Vision Analysis & Speech-to-Set Audio Parsing| Gemini
    Server -->|Password Reset Emails| Brevo
    Server -->|Workout Video Query| YouTube
```

---

## 🌟 Key Platform Highlights

- **🧠 Multimodal AI Vision & NLP**: Upload a meal photo to calculate calories and macronutrients instantly via Gemini and OpenRouter vision models with single-RTT auto-save flows, or describe meals in natural language.
- **🎙️ Hands-Free Gemini Voice Gym Logger**: Speak workout sets or upload audio recordings; multimodal AI parses exercise names, metric/imperial weight, reps, and RPE ratings into structured activity logs with deterministic regex fallback.
- **💬 FitBot Context-Aware Coach & Clinical Safety**: A personalized conversational coach referencing your biometrics, daily calories, and past conversation memory, fortified with Zod schema validation for structured plans, clinical safe-harbor boundaries against hazardous dietary advice, exponential retries, automatic model fallback (`OPENROUTER_FALLBACK_MODEL`), bounded LRU caching, and sliding-window history truncation.
- **⚡ High-Performance $O(N)$ Daily Totals Engine (`dailyTotals.ts`)**: Pure TypeScript single-pass aggregation deriving today's metrics, activity streaks, and 7-day weekly aggregates in a single pass without quadratic re-parsing.
- **🌙 Live Midnight Rollover (`useToday` Hook)**: Automated date recalculation triggered at local midnight via `setTimeout` and re-armed on tab `visibilitychange`, keeping streaks, totals, and charts accurate without page reloads.
- **⚖️ Timezone-Safe Weight Tracking (`/api/weightlogs`)**: Historical weight records with ISO `localDay` derivation (`YYYY-MM-DD`), compound unique indexes with `partialFilterExpression` safeguarding legacy databases, and automated backfill scripts.
- **📡 Real-Time Server-Sent Events (SSE) Synchronization (`/api/events`)**: Ticket-authorized streaming updates keeping weight, hydration, and meal records synchronized instantly across multiple browser tabs and devices without page reloads.
- **📊 Daily & Range Summary Aggregations (`/api/summary/day`, `/api/summary/range`)**: High-performance server-side daily and date-range totals, calculating net calories, macro balances, and goal progress in a single pass.
- **🎯 Full-Stack Macro & Hydration Target Customization**: Profile and dashboard integration with customizable protein, carbohydrate, fat, and hydration goals, backed by intelligent automatic derivation (30/40/30 macro split, 2500 ml water).
- **📈 Weekly Insights Strip & Goal Reference Lines**: 4 summary tiles with zero-log safeguards, week-over-week trend comparisons (▲/▼ %), Recharts reference lines on calorie and macro chart tabs, and dynamic rose alerts on exceeded calorie targets.
- **🥗 Modern Glassmorphism Planners**: Redesigned Meal Planner and Activity Planner featuring single-day ("Today / 1-Day") and multi-day scheduling, smart presets, and one-click "Log to Tracker" integration.
- **🏋️ Comprehensive Workout Studio & Live Tracker**: 3-tab segmented studio (Videos, Today's Plan, Music), sticky mobile category filter chips with horizontal swipe gestures, persistent AI workout plans (`/api/workout-plans`), live workout tracker modal with weight/rep steppers, wall-clock rest timer with haptic feedback, and Punjabi pump playlists.
- **🔐 Unified Dual Sign-In Architecture (Google OAuth + Password)**: Sign in with Google, email + password, or both on a single unified account with automatic 6-case linking, security audit alerts, and single-execution `useRef` OAuth callback resilience with URL fragment scrubbing and explicit error handling.
- **🛡️ Brevo HTTPS Transactional Email with 5-Layer Resilience (F1–F5)**: Pure HTTPS Port 443 delivery with double-click interceptor, 60s active token debouncing, timeout disconnect safety, atomic Redis rate limiting, and end-to-end request tracing.
- **✉️ Signup & Profile Email Verification**: 24-hour cryptographic verification tokens, anti-enumeration endpoints, 60-second rate-limited resend debouncing with live countdown timers, unverified account warning alerts, and mobile-responsive status chips (`Verified` / `Pending Verification`).
- **👤 Profile Customization & Sign-In Methods**: Live editing of username and custom macro/hydration targets, plus a symmetric mobile-responsive Sign-in Methods layout (Google Account link status + Password credentials + Email Verification).
- **📅 Interactive Calendar Heatmap**: Contribution-style 90-day activity and nutrition heatmaps with 4-level color intensity scaling, streak tracking, and interactive date selection across Food Log and Activity Log.
- **🛡️ Hardened Security, CodeQL Remediation & Multi-Tier Rate Limiting**: Dual-tier rate limiting (IP-based and per-user `aiUserLimiter` keyed on `req.user.id`), fragment-based Google OAuth token exchange (`#access_token=`), generic anti-enumeration password reset flows, strict DOM text XSS sanitization, cryptographically secure random token generation, and scoped CI workflow permissions (`permissions: contents: read`).
- **🧩 React Compiler Compliance**: Frontend views and custom hooks (including `AIAssistant.tsx`) satisfy React Compiler rules for optimized memoization and lag-free renders.
- **📋 Structured Logging & Observability**: Production JSON logger with secret scrubbing, `X-Request-Id` correlation tracing across all requests, Prometheus `/metrics` endpoint, and dedicated `GET /api/health` uptime and MongoDB connection monitoring.
- **📱 Mobile-First Architecture**: Features a native-like fixed bottom navigation dock persisting cleanly across all views including FitBot AI Coach, dynamic `100dvh` viewport height, safe-area insets (`viewport-fit=cover`), and responsive card layouts.
- **🌤️ Outdoor Training Safety**: Live Open-Meteo weather forecasts and real-time Air Quality Index (AQI) tracking for outdoor workouts.
- **📦 Modular Package Ecosystem**: 7 standalone, decoupled npm libraries published under `@jashan-randhawa/*` on GitHub Packages.
- **📝 Role-Based Blog Administration (`requireAdmin`)**: Protected article publishing, editing, and deletion requiring database-enforced `isAdmin: true` credentials and field whitelisting.
- **🧪 Automated Testing & CI/CD**: **642 automated tests passing** (635 backend unit tests across 176 suites via `node --test` + 7 frontend tests via Vitest), backed by a dual-job GitHub Actions CI pipeline running on Node.js 22 LTS with high-level security audits and live server smoke tests (`npm run test:smoke`).
