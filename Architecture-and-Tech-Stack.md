# 🏗️ Architecture & Tech Stack

FitTrack AI is engineered as a decoupled modern web application with a high-performance React 19 single-page client and an Express.js REST API backed by MongoDB.

---

## 💻 Full Stack Overview

### Frontend Architecture (`client/`)
- **Core Library**: React 19.3
- **Language**: TypeScript ~5.9
- **Build Engine**: Vite 8.x
- **Design System**: Tailwind CSS v4 (using modernized `@theme` syntax and glassmorphism styling)
- **Routing**: React Router v7 (`react-router-dom` 7.18+)
- **Motion & Micro-interactions**: Framer Motion 14.x
- **Data Visualization**: Recharts 3.x (Goal rings, calorie balance charts, macro breakdowns, dynamic `ReferenceLine` goals, and rose exceed cells)
- **High-Performance Analytics**: `dailyTotals.ts` $O(N)$ single-pass aggregation engine and `useToday` midnight rollover hook
- **Heatmap Visualization**: Custom SVG/Tailwind `CalendarHeatmap` (90-day activity & nutrition visual grid)
- **Data Modeling & Validation**: Zod 4.x
- **Document & Data Export**: jsPDF 4.2.x (patched DOMPurify), jsPDF-AutoTable 5.x, html2canvas
- **Icons**: Lucide React
- **Toast Notifications**: React Hot Toast

### Backend Architecture (`server/`)
- **Runtime**: Node.js `>=20.0.0`
- **Application Framework**: Express.js 5.x
- **Database & ODM**: MongoDB with Mongoose 9.x
- **Contract & Plan Validation**: Zod 4.x (structured meal & workout plan schemas)
- **Authentication & RBAC**: Stateless JSON Web Tokens (JWT) signed with HS256 + bcryptjs password hashing + `requireAdmin` role guard
- **Rate Limiting**: Multi-tier IP rate limiting plus per-user AI rate limiting (`aiUserLimiter` keyed on `req.user.id`) via `express-rate-limit`
- **AI Resilience & Fallback**: Exponential backoff retry (1–2 attempts), automated fallback model failover (`OPENROUTER_FALLBACK_MODEL`), in-memory bounded LRU query cache (5-minute TTL), per-user concurrency throttling (`MAX_USER_CONCURRENT_AI_REQUESTS`), and structured JSON repair
- **File Ingestion**: Multer 2.4.x (in-memory buffer handling for vision image uploads)
- **Structured Logging & Tracing**: Structured JSON Logger (`LOG_LEVEL`), secret scrubber (passwords, tokens, API keys), request ID correlation middleware (`X-Request-Id`), and HTTP access logging
- **Health & Monitoring**: Production health check endpoint (`GET /api/health`) reporting live MongoDB connection state, uptime, and timestamp
- **Security Middleware**: Helmet (HTTP security headers), CORS whitelist, environment-gated error handlers, production database error masking
- **Testing**: Built-in Node.js test runner (`node --test test/*.test.js`) with **635 passing unit tests** across 176 suites (100% pass rate, 0 failures)

### External Cloud & AI Services
- **OpenRouter AI**: Multi-model gateway for GPT-4o / Claude 3.5 / Gemini vision and LLMs for food recognition, conversational coaching, and structured plans.
- **Open-Meteo**: Free, real-time meteorological API providing temperature, humidity, wind, and Air Quality Index (AQI) without API key requirements.
- **RapidAPI (YouTube138)**: Workout video discovery and embedded in-app video streaming via authenticated backend proxy with 24-hour server-side TTL caching (Redis / in-memory Map).
- **Brevo API**: High-deliverability transactional HTTPS email API for expiring password reset tokens with 5-layer resilience (F1–F5).
- **NewsAPI**: Live health and fitness news feeds.

### CI/CD Pipeline
- **Continuous Integration**: GitHub Actions ([`.github/workflows/ci.yml`](https://github.com/Jashan-randhawa/AI-FitnessTracker1/actions/workflows/ci.yml))
  - **Client Job**: `npm ci` ➔ ESLint (`npm run lint`) ➔ TypeScript Typecheck & Vite Build (`npm run build`)
  - **Server Job**: `npm ci` ➔ Syntax verification (`node -c`) ➔ CI email guard ➔ App module loading check ➔ Unit tests (`npm test`)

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
│   └── workflows/
│       └── ci.yml                       # GitHub Actions CI workflow (lint, build, test)
├── client/                              # React 19 + Vite Client
│   ├── public/                          # Favicons and static assets
│   ├── src/
│   │   ├── Pages/                       # Application Views
│   │   │   ├── Dashboard.tsx            # Analytics, dynamic rings, streak, water, insights
│   │   │   ├── FoodLog.tsx              # Nutrition logging, AI food snap & heatmap
│   │   │   ├── ActivityLog.tsx          # Exercise & calorie burn tracker & heatmap
│   │   │   ├── AIAssistant.tsx          # FitBot AI chat interface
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
│   │   │   └── Onboarding.tsx           # Initial setup questionnaire
│   │   ├── components/                  # Reusable UI Components
│   │   │   ├── BottomNav.tsx            # Mobile fixed bottom navigation dock
│   │   │   ├── Sidebar.tsx              # Responsive sidebar & mobile slide-drawer
│   │   │   ├── CalendarHeatmap.tsx      # 90-day activity & nutrition visual heatmap
│   │   │   ├── Logo.tsx                 # Dynamic SVG animated logo
│   │   │   ├── DateDropdown.tsx         # Date picker dropdown
│   │   │   ├── ui/                      # Buttons, inputs, modals, BottomSheet
│   │   │   └── animations/              # Rest timer, stepper controls, workout tracker
│   │   ├── utils/                       # Frontend helper utilities
│   │   │   ├── dailyTotals.ts           # O(N) daily aggregation & streak calculator
│   │   │   └── deriveGoals.ts           # Automatic macro & hydration derivation
│   │   ├── features/workouts/           # Types and workout playlist data
│   │   ├── Context/                     # React Context State Providers
│   │   │   ├── AppContext.tsx           # Global user profile, food, activity state
│   │   │   └── Themecontext.tsx         # Dark / Light theme toggle state
│   │   └── configs/api.ts               # Axios client instance with Bearer interceptor
│   ├── index.html                       # Viewport-fit HTML entry
│   └── vite.config.ts                   # Vite build configuration
│
├── server/                              # Node.js + Express API Server
│   ├── server.js                        # Server entry point
│   ├── test/                            # Unit tests (node --test - 64 suites / 241 tests)
│   │   ├── aiAssistant.test.js          # AI payload caps & truncation tests
│   │   ├── aiPlans.test.js              # Zod schema validation for structured plans
│   │   ├── auth.test.js                 # Auth & JWT unit tests
│   │   ├── brevoEmailService.test.js    # Brevo email delivery tests
│   │   ├── chatHistory.test.js          # Chat history persistence tests
│   │   ├── errorHandler.test.js         # Error handling & production masking tests
│   │   ├── estimates.test.js            # Calorie & food estimate tests
│   │   ├── fitbotContextPrivacy.test.js # FitBot context, memory & privacy tests
│   │   ├── fitbotReliability.test.js    # FitBot retry & cancellation tests
│   │   ├── health.test.js               # Health check & request-ID tests
│   │   ├── logger.test.js               # Logger & secret scrubber tests
│   │   ├── metrics.test.js              # Prometheus metrics tests
│   │   ├── openrouter.test.js           # OpenRouter resilience & prompt tests
│   │   ├── passwordReset.test.js        # Password reset validation tests
│   │   ├── phase6Release.test.js        # Release gates, clinical safety & security boundaries
│   │   ├── userGoals.test.js            # User macro and water targets validation
│   │   └── workoutPlan.test.js          # Workout plan & activity log schema tests
│   └── src/
│       ├── app.js                       # Express configuration & middleware
│       ├── config/db.js                 # MongoDB connection
│       ├── models/                      # Mongoose schemas (User, Food, Activity, Water, Blog, Chat, WorkoutPlan)
│       ├── controllers/                 # Business logic controllers
│       ├── routes/                      # API endpoint definitions
│       ├── prompts/                     # Versioned AI system prompts
│       ├── middleware/                  # JWT auth, rateLimiter, requestId, httpLogger, errorHandler
│       ├── utils/                       # Structured JSON logger, secret scrubber, Redis client
│       └── services/                    # OpenRouter AI with fallback, Brevo email services
│
├── IMPLEMENTATION_GUIDE.md              # Technical architecture & deployment guide
└── LICENSE                              # MIT License
```
