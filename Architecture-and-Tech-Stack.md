# 🏗️ Architecture & Tech Stack

FitTrack AI is engineered as a decoupled modern web application with a high-performance React 19 single-page client and an Express.js REST API backed by MongoDB.

---

## 💻 Full Stack Overview

### Frontend Architecture (`client/`)
- **Core Library**: React 19.3.1 (React Compiler compliant)
- **Language**: TypeScript ~5.9.3
- **Build Engine**: Vite 8.3.5
- **Design System**: Tailwind CSS v4.3.3 (using modernized `@theme` syntax and glassmorphism styling)
- **Routing**: React Router v7 (`react-router-dom` 7.18.4)
- **Motion & Micro-interactions**: Framer Motion 14.6.0
- **Data Visualization**: Recharts 3.10.1 (Goal rings, calorie balance charts, macro breakdowns, dynamic `ReferenceLine` goals, and rose exceed cells)
- **High-Performance Analytics**: `dailyTotals.ts` $O(N)$ single-pass aggregation engine and `useToday` midnight rollover hook
- **Heatmap Visualization**: Custom SVG/Tailwind `CalendarHeatmap` (90-day activity & nutrition visual grid)
- **Real-Time Synchronization**: Native `EventSource` consumer for Server-Sent Events (`/api/events`) with ticket authentication
- **Data Modeling & Validation**: Zod 4.6.5
- **Document & Data Export**: jsPDF 4.2.1 (patched DOMPurify), jsPDF-AutoTable 5.0.9, html2canvas
- **Icons**: Lucide React 1.61.0
- **Toast Notifications**: React Hot Toast 2.6.1
- **Testing**: Vitest 5.0.5 with `@testing-library/react` and `jsdom` 30.1.3 (7 passing unit tests)

### Backend Architecture (`server/`)
- **Runtime**: Node.js 22 LTS (`>=20.0.0` supported, tested on Node 20 & 22)
- **Application Framework**: Express.js 5.3.0
- **Database & ODM**: MongoDB with Mongoose 9.11.3
- **Contract & Plan Validation**: Zod 4.6.5 (structured meal & workout plan schemas)
- **Authentication & RBAC**: Stateless JSON Web Tokens (JWT 9.0.2) signed with HS256 + bcryptjs 3.0.3 password hashing + `requireAdmin` role guard
- **Rate Limiting**: Multi-tier IP rate limiting plus per-user AI rate limiting (`aiUserLimiter` keyed on `req.user.id`) and token buckets (`fitbotRateLimiter`, `foodSnapRateLimiter`) via `express-rate-limit` 8.7.1
- **AI Resilience & Fallback**: Exponential backoff retry (1–2 attempts), automated fallback model failover (`OPENROUTER_FALLBACK_MODEL`), in-memory bounded LRU query cache (5-minute TTL), per-user concurrency throttling (`MAX_USER_CONCURRENT_AI_REQUESTS`), and structured JSON repair
- **File & Media Ingestion**: Multer 2.4.0 (in-memory buffer handling for vision image uploads and voice gym set audio)
- **Real-Time Streaming**: Server-Sent Events (SSE) `/api/events` with ticket authentication
- **Structured Logging & Tracing**: Structured JSON Logger (`LOG_LEVEL`), secret scrubber (passwords, tokens, API keys), request ID correlation middleware (`X-Request-Id`), and HTTP access logging
- **Health & Monitoring**: Production health check endpoint (`GET /api/health`) reporting live MongoDB connection state, uptime, and timestamp
- **Security Middleware**: Helmet 8.3.0 (HTTP security headers), CORS whitelist, environment-gated error handlers, production database error masking
- **Testing**: Built-in Node.js test runner (`node --test test/*.test.js`) with **635 passing unit tests** across 176 suites (100% pass rate, 0 failures) + live smoke test runner (`scripts/smoke-test.js`)

### External Cloud & AI Services
- **Google Gemini API**: `@google/generative-ai` 0.24.1 for Food Snap vision analysis and multimodal gym set voice parsing.
- **OpenRouter AI**: Multi-model gateway for GPT-4o / Claude 3.5 / Gemini LLMs for contextual fitness coaching, adaptive planning, and structured plan generation.
- **Open-Meteo**: Free, real-time meteorological API providing temperature, humidity, wind, and Air Quality Index (AQI) without API key requirements.
- **RapidAPI (YouTube138)**: Workout video discovery and embedded in-app video streaming via authenticated backend proxy with 24-hour server-side TTL caching (Redis / in-memory Map).
- **Brevo API**: High-deliverability transactional HTTPS email API for expiring password reset tokens with 5-layer resilience (F1–F5).
- **NewsAPI**: Live health and fitness news feeds.

### CI/CD Pipeline
- **Continuous Integration**: GitHub Actions ([`.github/workflows/ci.yml`](https://github.com/Jashan-randhawa/AI-FitnessTracker1/actions/workflows/ci.yml)) running on Node.js 22 LTS with scoped permissions (`permissions: contents: read`):
  - **Client Job**: `npm ci` ➔ `npm audit --omit=dev --audit-level=high` ➔ ESLint (`npm run lint`) ➔ Vitest unit testing (`npm test`) ➔ TypeScript Typecheck & Vite Build (`npm run build`)
  - **Server Job**: `npm ci` ➔ `npm audit --omit=dev --audit-level=high` ➔ Syntax verification (`node -c`) ➔ CI email guard (`npm run ci:guard`) ➔ App module loading check ➔ Unit tests (`npm test`) ➔ Live server smoke tests (`npm run test:smoke`)

### 📦 Modular Packages Layer ([GitHub Packages](https://github.com/Jashan-randhawa/AI-FitnessTracker1/pkgs/npm))
Core domain logic, rate limiting, and interaction hooks are decoupled into standalone packages published under `@jashan-randhawa/*`:
- **`@jashan-randhawa/openrouter-resilient-client`**: Resilient OpenRouter LLM client with automatic fallback failover, jittered retry, and clean JSON extraction.
- **`@jashan-randhawa/express-ai-guard`**: Dual-tier rate limiting (IP + authenticated user ID), request ID correlation, secret scrubbing, and production error masking.
- **`@jashan-randhawa/react-calendar-heatmap-streaks`**: Generic `<Heatmap<T>>` with 4-level color themes, local timezone calculation, and streak tracking.
- **`@jashan-randhawa/react-workout-tracker`**: Headless `useWorkoutSession` hook, rest countdown timers, and live workout modal UI.
- **`@jashan-randhawa/react-motion-presets`**: Accessible Framer Motion presets, `AnimatedNumber`, `StreamingWordReveal`, and `CollapsibleCard`.
- **`@jashan-randhawa/fitness-utils`**: Multi-entrypoint fitness math (`.`), React audio/speech hooks (`./react`), and PDF report export (`./pdf`).
- **`@jashan-randhawa/ai-nutrition-estimator`**: Multimodal nutrition intelligence engine with 5-minute TTL caching and medical disclaimers.

---

## 📂 Repository Layout

```text
AI-FitnessTracker1/
├── .github/
│   ├── workflows/
│   │   └── ci.yml                       # GitHub Actions CI workflow (Node 22)
│   └── dependabot.yml                   # Automated dependency update configuration
├── apps/                                # Monorepo application containers
│   ├── client/                          # Client workspace package
│   └── server/                          # Server workspace package
├── client/                              # React 19 + TypeScript Client
│   ├── public/                          # Favicons and static assets
│   ├── src/
│   │   ├── Pages/                       # Application Views
│   │   │   ├── Dashboard.tsx            # Analytics, dynamic rings, streak, water, insights
│   │   │   ├── FoodLog.tsx              # Nutrition logging, AI food snap & heatmap
│   │   │   ├── ActivityLog.tsx          # Exercise & calorie burn tracker & heatmap
│   │   │   ├── AIAssistant.tsx          # FitBot AI chat interface (React Compiler compliant)
│   │   │   ├── Workouts.tsx             # 3-tab studio (Videos, Today's Plan, Music)
│   │   │   ├── MealPlanner.tsx          # Glassmorphism meal generator (1-day & multi-day)
│   │   │   ├── ActivityPlanner.tsx      # Glassmorphism workout generator (1-day & multi-day)
│   │   │   ├── Weather.tsx              # Live forecast & AQI monitoring
│   │   │   ├── Blog.tsx / BlogPost.tsx  # Fitness articles & news feed
│   │   │   ├── Profile.tsx              # User metrics, macro targets, PDF & CSV export
│   │   │   ├── Login.tsx                # Auth form (Sign in / Sign up)
│   │   │   ├── GoogleCallback.tsx       # Secure fragment-based OAuth handler
│   │   │   ├── ForgotPassword.tsx       # Password reset request view
│   │   │   ├── ResetPassword.tsx        # Password update view
│   │   │   ├── VerifyEmail.tsx          # Email verification confirmation view
│   │   │   └── Onboarding.tsx           # Initial setup questionnaire
│   │   ├── components/                  # Reusable UI Components
│   │   │   ├── BottomNav.tsx            # Mobile fixed bottom navigation dock
│   │   │   ├── Sidebar.tsx              # Responsive sidebar & mobile slide-drawer
│   │   │   ├── CalendarHeatmap.tsx      # 90-day activity & nutrition visual heatmap
│   │   │   ├── Logo.tsx                 # Dynamic SVG animated logo
│   │   │   ├── DateDropdown.tsx         # Date picker dropdown
│   │   │   ├── FitBotAvatar.tsx         # FitBot animated avatar
│   │   │   ├── MarkdownMessage.tsx      # Markdown parser for AI messages
│   │   │   ├── auth/                    # Auth UI (PasswordStrengthMeter, etc.)
│   │   │   ├── ui/                      # Buttons, inputs, modals, BottomSheet
│   │   │   └── animations/              # Rest timer, stepper controls, workout tracker
│   │   ├── utils/                       # Frontend helper utilities
│   │   │   ├── dailyTotals.ts           # O(N) daily aggregation & streak calculator
│   │   │   └── deriveGoals.ts           # Automatic macro & hydration derivation
│   │   ├── test/                        # Client Vitest unit tests
│   │   ├── features/workouts/           # Types and workout playlist data
│   │   ├── Context/                     # React Context State Providers
│   │   ├── App.tsx                      # Root routes & layout wrapper
│   │   └── index.css                    # Tailwind CSS v4 design tokens
│   ├── index.html                       # HTML entry point (viewport-fit=cover)
│   ├── vite.config.ts                   # Vite configuration
│   └── package.json                     # Client dependencies & scripts
│
├── docs/                                # Technical documentation, audits & RFCs
│   ├── ENGINEERING_REPORTS.md           # Engineering audit & architecture RFC index
│   ├── email-deliverability.md          # Brevo transactional email architecture
│   ├── monitoring-alerts.md             # Prometheus metrics & monitoring setup
│   ├── fitbot-phase-1-audit.md          # Phase 1: Fitness data model & context audit
│   ├── fitbot-phase-2-chat-reliability.md # Phase 2: Chat reliability & idempotency
│   ├── fitbot-phase-3-contracts.md      # Phase 3: Zod schemas & contract validation
│   ├── fitbot-phase-4-ai-reliability.md # Phase 4: Model fallback & transient retries
│   ├── fitbot-phase-4-contextual-coaching.md # Phase 4: Contextual fitness coaching
│   ├── fitbot-phase-5-adaptive-planners.md # Phase 5: Adaptive meal & activity planners
│   ├── fitbot-phase-6-release-readiness.md # Phase 6: Release readiness review
│   └── fitbot-phase-h-release-evidence.md # Phase H: Model evaluation & verification
│
├── packages/                            # Decoupled published libraries (@jashan-randhawa/*)
│   ├── openrouter-resilient-client/     # Resilient OpenRouter LLM client
│   ├── express-ai-guard/                # Express security & dual rate limiting
│   ├── react-calendar-heatmap-streaks/  # Contribution-style heatmap
│   ├── react-workout-tracker/           # Workout session hook & live modal
│   ├── react-motion-presets/            # Framer Motion animation presets
│   ├── fitness-utils/                   # BMR, TDEE, macros, PDF/CSV export
│   └── ai-nutrition-estimator/          # Multimodal nutrition engine
│
├── server/                              # Express 5 + MongoDB API
│   ├── server.js                        # Server entry point
│   ├── scripts/                         # Operational & maintenance utilities
│   │   ├── smoke-test.js                # Server boot & endpoint smoke test
│   │   ├── ci-guard-email.js            # Automated forbidden mail dependency scanner
│   │   ├── backfill-weightlog-localday.js # WeightLog localDay migration utility
│   │   ├── backfill-auth-methods.js     # Auth method migration utility
│   │   ├── live-model-eval.js           # Model evaluation & guardrail verification
│   │   └── test-email.js                # Brevo email verification tool
│   ├── test/                            # Unit tests (node --test - 176 suites / 635 tests)
│   └── src/
│       ├── app.js                       # Express application setup & middleware
│       ├── config/                      # Database & environment configuration
│       ├── controllers/                 # Endpoint business logic
│       ├── middleware/                  # JWT auth, rate limiters, upload, errorHandler
│       ├── models/                      # Mongoose schemas (User, Food, Activity, Water, Weight, Blog, Chat, WorkoutPlan)
│       ├── prompts/                     # Versioned AI system prompts
│       ├── routes/                      # API route definitions
│       ├── schemas/                     # Zod request & response schemas
│       ├── services/                    # AI, fitness context, planner, email & seed services
│       └── utils/                       # Structured logger, secret scrubber, Redis client
│
├── CHANGELOG.md                         # Release history (v1.0.0 through v2.6.0)
├── IMPLEMENTATION_GUIDE.md              # Technical architecture & deployment guide
└── LICENSE                              # MIT License
```
