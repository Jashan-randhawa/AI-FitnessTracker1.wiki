# ⚡ Welcome to the FitTrack AI Wiki

Welcome to the official developer documentation and technical wiki for **FitTrack AI** (Repository: [Jashan-randhawa/AI-FitnessTracker1](https://github.com/Jashan-randhawa/AI-FitnessTracker1) • Live Demo: [ai-fitness-tracker1.vercel.app](https://ai-fitness-tracker1.vercel.app)).

FitTrack AI is a full-stack, intelligent health, nutrition, and fitness operating system powered by **React 19.3**, **TypeScript 5.9**, **Tailwind CSS v4**, **Vite 8.x**, **Node.js (>=20.0.0)**, **Express 5.x**, **MongoDB Atlas (Mongoose 9.x)**, **Google Gemini**, and **OpenRouter Generative AI**.

---

## 🧭 Wiki Directory

| Section | Description |
|---|---|
| 🚀 **[[Getting Started]]** | Prerequisites, environment configuration, database setup, unit test execution, and local run guide |
| 🏗️ **[[Architecture & Tech Stack\|Architecture-and-Tech-Stack]]** | System architecture, frontend/backend stack, rate limiting, CI/CD pipeline, and project layout |
| 📦 **[[Modular Packages]]** | 7 decoupled npm libraries published under `@jashan-randhawa/*` on GitHub Packages |
| 📑 **[[Engineering Audits & Changelog\|Engineering-Audits-and-Changelog]]** | Architecture audits, security reviews, CI failure RCA, and version release changelogs |
| 🧠 **[[AI Core & Features\|AI-Core-and-Features]]** | FitBot coach, clinical safety, Zod plan contracts, vision logging, NLP estimator, and glassmorphism planners |
| 📊 **[[Health Analytics & Tracking\|Health-Analytics-and-Tracking]]** | $O(N)$ daily totals engine, midnight rollover, weekly insights, goal reference lines, macro targets, streaks, and hydration |
| 🏋️ **[[Workout Studio & Media\|Workout-Studio-and-Media]]** | 3-tab studio, persistent workout plans, live workout tracker with rest timer, YouTube caching, and Punjabi pump playlists |
| 🔌 **[[API Reference]]** | Complete REST endpoint documentation, rate limit rules, request/response models, and JWT authentication |
| 🌐 **[[Deployment Guide]]** | Production deployment strategies for Vercel, Render/Railway, MongoDB Atlas, and Brevo |

---

## ⚡ System Architecture at a Glance

```mermaid
graph TD
    Client["Client (React 19.3 + TypeScript + Tailwind v4 + Vite 8)"]
    Server["Server (Node.js >=20 + Express 5.x + Rate Limiter)"]
    DB[("Database (MongoDB Atlas)")]
    Redis[("Redis (24h Cache & Atomic Rate Limiter)")]
    OpenRouter["OpenRouter AI (LLM / Multimodal Vision)"]
    OpenMeteo["Open-Meteo (Live Weather & AQI)"]
    Brevo["Brevo API (Transactional Password Reset)"]
    YouTube["RapidAPI (YouTube Video Streaming)"]

    Client -->|REST API / JWT Bearer| Server
    Client -->|Direct Weather Forecast & AQI| OpenMeteo
    Server -->|Mongoose 8 ODM| DB
    Server -.->|24h TTL Video Cache & Distributed Limiter| Redis
    Server -->|Vision Analysis & FitBot Chat| OpenRouter
    Server -->|Password Reset Emails| Brevo
    Server -->|Workout Video Query| YouTube
```

---

## 🌟 Key Platform Highlights

- **🧠 Multimodal AI Vision & NLP**: Upload a meal photo to calculate calories and macronutrients instantly via OpenRouter vision models, or describe meals in natural language.
- **💬 FitBot Context-Aware Coach & Clinical Safety**: A personalized conversational coach referencing your biometrics, daily calories, and past conversation memory, fortified with Zod schema validation for structured plans, clinical safe-harbor boundaries against hazardous dietary advice, exponential retries, automatic model fallback (`OPENROUTER_FALLBACK_MODEL`), bounded LRU caching, and sliding-window history truncation.
- **⚡ High-Performance $O(N)$ Daily Totals Engine (`dailyTotals.ts`)**: Pure TypeScript single-pass aggregation deriving today's metrics, activity streaks, and 7-day weekly aggregates in a single pass without quadratic re-parsing.
- **🌙 Live Midnight Rollover (`useToday` Hook)**: Automated date recalculation triggered at local midnight via `setTimeout` and re-armed on tab `visibilitychange`, keeping streaks, totals, and charts accurate without page reloads.
- **🎯 Full-Stack Macro & Hydration Target Customization**: Profile and dashboard integration with customizable protein, carbohydrate, fat, and hydration goals, backed by intelligent automatic derivation (30/40/30 macro split, 2500 ml water).
- **📈 Weekly Insights Strip & Goal Reference Lines**: 4 summary tiles with zero-log safeguards, week-over-week trend comparisons (▲/▼ %), Recharts reference lines on calorie and macro chart tabs, and dynamic rose alerts on exceeded calorie targets.
- **🥗 Modern Glassmorphism Planners**: Redesigned Meal Planner and Activity Planner featuring single-day ("Today / 1-Day") and multi-day scheduling, smart presets, and one-click "Log to Tracker" integration.
- **🏋️ Comprehensive Workout Studio & Live Tracker**: 3-tab segmented studio (Videos, Today's Plan, Music), persistent AI workout plans (`/api/workout-plans`), live workout tracker modal with weight/rep steppers, wall-clock rest timer with haptic feedback, and Punjabi pump playlists.
- **🔐 Unified Dual Sign-In Architecture (Google OAuth + Password)**: Sign in with Google, email + password, or both on a single unified account with automatic 6-case linking, security audit alerts, and single-execution `useRef` OAuth callback resilience with URL fragment scrubbing and explicit error handling.
- **🛡️ Brevo HTTPS Transactional Email with 5-Layer Resilience (F1–F5)**: Pure HTTPS Port 443 delivery with double-click interceptor, 60s active token debouncing, timeout disconnect safety, atomic Redis rate limiting, and end-to-end request tracing.
- **✉️ Signup & Profile Email Verification**: 24-hour cryptographic verification tokens, anti-enumeration endpoints, 60-second rate-limited resend debouncing with live countdown timers, unverified account warning alerts, and mobile-responsive status chips (`Verified` / `Pending Verification`).
- **👤 Profile Customization & Sign-In Methods**: Live editing of username and custom macro/hydration targets, plus a symmetric mobile-responsive Sign-in Methods layout (Google Account link status + Password credentials + Email Verification).
- **📅 Interactive Calendar Heatmap**: Contribution-style 90-day activity and nutrition heatmaps with 4-level color intensity scaling, streak tracking, and interactive date selection across Food Log and Activity Log.
- **🛡️ Hardened Security & Multi-Tier Rate Limiting**: Dual-tier rate limiting (IP-based and per-user `aiUserLimiter` keyed on `req.user.id`), fragment-based Google OAuth token exchange (`#access_token=`), and generic anti-enumeration password reset flows.
- **📋 Structured Logging & Observability**: Production JSON logger with secret scrubbing, `X-Request-Id` correlation tracing across all requests, Prometheus `/metrics` endpoint, and dedicated `GET /api/health` uptime and MongoDB connection monitoring.
- **📱 Mobile-First Architecture**: Features a native-like fixed bottom navigation dock persisting cleanly across all views including FitBot AI Coach, dynamic `100dvh` viewport height, safe-area insets (`viewport-fit=cover`), and responsive card layouts.
- **🌤️ Outdoor Training Safety**: Live Open-Meteo weather forecasts and real-time Air Quality Index (AQI) tracking for outdoor workouts.
- **📦 Modular Package Ecosystem**: 7 standalone, decoupled npm libraries published under `@jashan-randhawa/*` on GitHub Packages.
- **📝 Role-Based Blog Administration (`requireAdmin`)**: Protected article publishing, editing, and deletion requiring database-enforced `isAdmin: true` credentials and field whitelisting.
- **🧪 Automated Testing & CI/CD**: **635 unit tests** across **176 suites** (100% passing) running on Node's native test runner (`node --test`), backed by a dual-job GitHub Actions CI pipeline testing client builds and server syntax.
