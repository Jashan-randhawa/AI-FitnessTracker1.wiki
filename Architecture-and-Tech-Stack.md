# 🏗️ Architecture & Technical Design

FitTrack AI is engineered as a high-performance, context-aware health and wellness platform. This document outlines the system topology, client-server data flow, real-time reactive streaming, AI cost metering pipelines, and directory structure.

---

## ⚡ System Topology

```mermaid
graph TD
    Client["Client (React 19.3 + TypeScript + Tailwind v4 + Vite 8)"]
    Server["Server (Node.js 22 LTS + Express 5.x)"]
    DB[("Database (MongoDB Atlas)")]
    Redis[("Redis (Optional Cache & Rate Limiter)")]
    OpenRouter["OpenRouter AI (LLM / Contextual Coaching)"]
    Gemini["Google Gemini (Food Snap Vision & Voice Logger)"]
    OpenMeteo["Open-Meteo (Live Weather & AQI)"]
    Brevo["Brevo API (Transactional Password Reset)"]
    YouTube["RapidAPI (YouTube Video Streaming)"]
    SSE["Server-Sent Events (/api/events)"]
    OfflineQ["Offline Storage (IndexedDB fittrack_offline_v2)"]

    Client -->|Direct Weather Forecast & AQI| OpenMeteo
    Client <-->|Offline Mutex / Queue Engine| OfflineQ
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

## 🛠️ Full-Stack Technology Matrix

### Frontend Architecture
- **Framework & Runtime**: React 19.3.1 with TypeScript ~5.9.3
- **Build Engine & HMR**: Vite 8.3.5
- **Styling & Design System**: Tailwind CSS v4.3.3
- **Client Routing**: React Router v7 (`react-router-dom` 7.18.4)
- **Animation & Gestures**: Framer Motion 14.6.0 (fluid tab indicators, collapsible cards, bottom sheets)
- **Data Visualization**: Recharts 3.10.1 (multi-tab charts, dynamic `Cell` highlights, `ReferenceLine` goals)
- **Export Engines**: jsPDF 4.2.1 (patched DOMPurify), jsPDF-AutoTable 5.0.9, html2canvas
- **Data Contract & Validation**: Zod 4.6.5
- **Icons & Typography**: Lucide React 1.61.0, Geist / Inter font stacks
- **Offline Storage**: IndexedDB (`fittrack_offline_v2`) with in-memory fallback
- **Unit Testing**: Vitest 5.0.5 with `@testing-library/react` and `jsdom` 30.1.3

### Backend Architecture
- **Runtime**: Node.js 22 LTS (`>=20.0.0` supported, tested on Node 20 & 22)
- **Web Framework**: Express.js 5.3.0
- **Database & ODM**: MongoDB Atlas with Mongoose 9.11.3
- **Security & Headers**: Helmet 8.3.0, CORS origin whitelist, `express-rate-limit` 8.7.1 (dual-tier IP + user limiters), bcryptjs 3.0.3, JSON Web Tokens (JWT) 9.0.2
- **Contract & Schema Validation**: Zod 4.6.5
- **Media Ingestion**: Multer 2.4.0 (multipart in-memory streaming for photo recognition and voice gym recordings)
- **Real-Time Reactive Streaming**: Server-Sent Events (SSE) with ticket-based authentication
- **Caching & Distributed State**: ioredis 6.0.0 with automatic in-memory fallback
- **Logging & Tracing**: Structured JSON Logger (`LOG_LEVEL`), automated secret scrubber (passwords, tokens, API keys), request ID correlation middleware (`X-Request-Id`), and HTTP access logging
- **Health & Monitoring**: Production uptime monitoring endpoint (`GET /api/health`) with live MongoDB connection state inspection, and Prometheus metrics registry (`GET /api/metrics`)
- **Daily AI Cost Metering**: Request-scoped `AsyncLocalStorage` collector tracking token usage across retries, fallbacks, and repair attempts, flushing into an atomic Mongoose daily ledger (`AiUsageDaily`) on response completion.

---

## 📊 Daily AI Budget & Usage Metering Architecture

```mermaid
flowchart TD
    Req["Incoming AI Request\n(/api/ai/*, /api/ai-assistant/*)"] --> Auth["Auth & Rate Limiting\n(protect + rateLimiter)"]
    Auth --> BudgetMW["enforceAiBudget Middleware\n(Read-Only checkBudget Gate)"]
    
    BudgetMW -->|Exhausted| Reject["HTTP 429 Too Many Requests\n(AI_DAILY_BUDGET_EXCEEDED)\nNo Provider Call"]
    
    BudgetMW -->|Quota Available| ALS["AsyncLocalStorage Context\n(Open Request Collector)"]
    ALS --> Dispatch["Call Upstream Provider\n(OpenRouter / Gemini)"]
    
    Dispatch -->|Turn 1 / Retries / Fallbacks| Record["recordProviderCall\n(Collect In-Memory Attempts)"]
    Record -.->|Missing Usage| Est["estimateCost\n(Conservative Fallback Floor)"]
    
    Dispatch --> ResSent["Response Sent to Client\n(Headers: X-AI-Budget-*)"]
    ResSent --> Flush["res.once('finish' / 'close')\nFlush Collector to Ledger"]
    
    Flush --> Ledger[("AiUsageDaily Ledger\n(Atomic $inc + E11000 Retry)")]
    Ledger --> Metrics["Prometheus Metrics & Alerts\n(ai_tokens_total, etc.)"]
```

---

## 📶 Offline Logging & Idempotent Replay Architecture

```mermaid
flowchart TD
    User["User Log Action\n(Water, Weight, Food, Workout)"] --> Check{"Online?\n(navigator.onLine)"}
    Check -->|Yes| Direct["Direct API Request\n(Header: Idempotency-Key)"]
    Check -->|No / Net Fail| Queue["Enqueue Mutation\n(IndexedDB: fittrack_offline_v2)"]
    Queue --> Optimistic["Optimistic UI Render\n(Temporary tmp-* ID + 'Pending' Badge)"]
    
    OnlineEvent["Online Event / Tab Focus / Polling"] --> Engine["Replay Engine\n(FIFO Drain Queue)"]
    Engine --> Dispatch["POST with Idempotency-Key"]
    Dispatch -->|2xx Success| Reconcile["Broadcast onReconcile\n(Swap tmp-* for Server ID)"]
    Dispatch -->|401/403 Expired| Auth["Mark needs_auth\n(Prompt 'Sign in to sync')"]
    Dispatch -->|400/422 Invalid| Fail["Mark failed\n(User Discard from Sheet)"]
    Dispatch -->|429/5xx Network| Backoff["Exponential Backoff + Jitter\n(Retry-After Compliance)"]
```

---

## 📁 Repository Directory Structure

```text
AI-FitnessTracker1/
├── .github/
│   ├── workflows/
│   │   └── ci.yml                       # Dual-job GitHub Actions CI workflow (Node 22)
│   └── dependabot.yml                   # Automated Dependabot update rules
├── apps/                                # Monorepo application containers
│   ├── client/                          # Client workspace package
│   └── server/                          # Server workspace package
├── client/                              # React 19 + TypeScript Client
│   ├── public/
│   │   └── favicon.svg                  # Brand favicon
│   ├── src/
│   │   ├── Pages/                       # Route views
│   │   │   ├── Dashboard.tsx            # Analytics, rings, streak, water, insights
│   │   │   ├── FoodLog.tsx              # Nutrition logging, AI food snap & heatmap
│   │   │   ├── ActivityLog.tsx          # Exercise tracker & activity heatmap
│   │   │   ├── AIAssistant.tsx          # FitBot AI chat interface (React Compiler compliant)
│   │   │   ├── Workouts.tsx             # 3-tab studio (Videos / Today's Plan / Music)
│   │   │   ├── MealPlanner.tsx          # Glassmorphism meal generator (1-day & multi-day)
│   │   │   ├── ActivityPlanner.tsx      # Glassmorphism workout generator (1-day & multi-day)
│   │   │   ├── Weather.tsx              # Live forecast & AQI
│   │   │   ├── Blog.tsx / BlogPost.tsx  # Fitness articles & news feed
│   │   │   ├── Profile.tsx              # User metrics, macro targets, PDF & CSV export
│   │   │   ├── Login.tsx                # Auth form (Sign in / Sign up)
│   │   │   ├── GoogleCallback.tsx       # Secure fragment-based OAuth handler
│   │   │   ├── ForgotPassword.tsx       # Password reset request view
│   │   │   ├── ResetPassword.tsx        # Password update view
│   │   │   ├── VerifyEmail.tsx          # Email verification confirmation view
│   │   │   └── Onboarding.tsx           # Initial setup questionnaire
│   │   ├── components/
│   │   │   ├── BottomNav.tsx            # Mobile fixed bottom navigation dock
│   │   │   ├── Sidebar.tsx              # Responsive sidebar & mobile drawer
│   │   │   ├── CalendarHeatmap.tsx      # 90-day activity & nutrition heatmap
│   │   │   ├── Logo.tsx                 # Dynamic SVG animated logo
│   │   │   ├── DateDropdown.tsx         # Date selector component
│   │   │   ├── FitBotAvatar.tsx         # FitBot visual avatar
│   │   │   ├── MarkdownMessage.tsx      # Markdown parser for AI responses
│   │   │   ├── auth/                    # Auth-specific UI (PasswordStrengthMeter, etc.)
│   │   │   ├── sync/                    # Offline sync indicators, sheet & logout warning
│   │   │   ├── ui/                      # Shared reusable UI primitives (BottomSheet, etc.)
│   │   │   └── animations/              # Interactive workout modals, steppers & timers
│   │   ├── offline/                     # Offline sync queue engine, IndexedDB & context
│   │   ├── features/                    # Domain-specific types & playlist definitions
│   │   ├── utils/                       # O(N) dailyTotals engine, deriveGoals
│   │   ├── test/                        # Client Vitest unit tests (94 tests)
│   │   ├── hooks/                       # Custom React hooks (useVideoSearch, useToday)
│   │   ├── Context/                     # AppContext & ThemeContext providers
│   │   ├── App.tsx                      # Root routes & layout wrapper
│   │   └── index.css                    # Tailwind CSS v4 theme tokens
│   ├── index.html                       # HTML entry point (viewport-fit=cover)
│   ├── vite.config.ts                   # Vite configuration
│   └── package.json                     # Client dependencies & scripts
│
├── docs/                                # Technical documentation, audits & RFCs
│   ├── README.md                        # Documentation index
│   ├── architecture.md                  # System architecture specification
│   ├── getting-started.md               # Quickstart & environment setup
│   ├── api-reference.md                 # Complete REST API contracts
│   ├── offline-sync.md                  # Offline queue & idempotency design
│   ├── monitoring-alerts.md             # Prometheus metrics & monitoring setup
│   ├── security.md                      # Security, auth, and crypto model
│   ├── testing.md                       # Test suites & coverage
│   ├── deployment.md                    # Production hosting runbooks
│   ├── features.md                      # Feature capabilities deep-dive
│   ├── packages.md                      # Decoupled packages documentation
│   ├── email-deliverability.md          # Brevo transactional email architecture
│   ├── ai-budget-audit.md               # Per-user daily AI budget audit
│   └── ENGINEERING_REPORTS.md           # Engineering audit & RFC index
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
│   │   ├── migrate-idempotency-index.js # Idempotency collection TTL & index migration
│   │   ├── ci-guard-email.js            # Automated forbidden mail dependency scanner
│   │   ├── backfill-weightlog-localday.js # WeightLog localDay migration utility
│   │   └── backfill-auth-methods.js     # Auth method migration utility
│   ├── test/                            # Unit tests (node --test, 778 tests)
│   └── src/
│       ├── app.js                       # Express application setup & middleware
│       ├── config/                      # Database & environment configuration
│       ├── controllers/                 # Endpoint business logic
│       ├── middleware/                  # JWT auth, rate limiters, AI budget, idempotency
│       ├── models/                      # Mongoose schemas (User, Food, Activity, Water, Weight, Blog, Chat, WorkoutPlan, AiUsageDaily, IdempotencyKey)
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
