# 🚀 Getting Started & Local Development Guide

This guide walks you through setting up, configuring, testing, and running **FitTrack AI** locally on your development machine.

---

## 📋 Prerequisites

Ensure your system meets the following requirements:
- **Node.js**: `>= 20.0.0` (Recommended: **Node 22 LTS**)
- **npm**: `>= 8.0.0`
- **MongoDB**: Local MongoDB instance running at `mongodb://127.0.0.1:27017/fittrack` or a cloud-hosted [MongoDB Atlas](https://www.mongodb.com/atlas) cluster URI
- **AI API Keys (Optional for core tracking, required for AI coaching & vision)**:
  - [OpenRouter API Key](https://openrouter.ai) for FitBot contextual conversational coaching and adaptive planners
  - [Google Gemini API Key](https://aistudio.google.com) for multimodal Food Snap v2 vision analysis and speech-to-set gym voice logging
- **Transactional Mail (Optional for local testing, required for password reset & verification)**:
  - [Brevo API Key](https://www.brevo.com) for sending HTTPS-based transactional emails

---

## 📥 1. Clone the Repository

```bash
git clone https://github.com/Jashan-randhawa/AI-FitnessTracker1.git
cd AI-FitnessTracker1
```

---

## ⚙️ 2. Backend Server Setup (`server/`)

### Step 1: Install Dependencies
```bash
cd server
npm install
```

### Step 2: Configure Environment Variables
Copy the template file:
```bash
cp .env.example .env
```

Generate a secure cryptographic secret for JSON Web Tokens:
```bash
openssl rand -base64 48
```

Open `server/.env` in your editor and configure the following parameters:

```env
# Server Network Configuration
HOST=0.0.0.0
PORT=1337
NODE_ENV=development
LOG_LEVEL=info

# Database Connection (MongoDB Atlas or Local Instance)
MONGODB_URI=mongodb://127.0.0.1:27017/fittrack

# Security & Token Architecture
JWT_SECRET=your_generated_openssl_base64_secret
JWT_EXPIRES_IN=30d
JWT_ACCESS_EXPIRES_IN=15m
REFRESH_TOKEN_SAMESITE=lax
REFRESH_TOKEN_EXPIRES_DAYS=30
REFRESH_TOKEN_SECURE=false
REFRESH_TOKEN_COOKIE_PATH=/api/auth

# Generative AI Providers & Models
OPENROUTER_API_KEY=your_openrouter_api_key
OPENROUTER_MODEL=openai/gpt-4o-mini
OPENROUTER_FALLBACK_MODEL=google/gemini-2.0-flash-001
OPENROUTER_TIMEOUT_MS=15000

GEMINI_API_KEY=your_gemini_api_key
GEMINI_CHAT_MODEL=gemini-2.5-flash
GEMINI_VISION_MODEL=gemini-2.5-flash
GEMINI_TIMEOUT_MS=20000

# Per-User Daily AI Budgets & Cost Metering
AI_DAILY_TOKEN_BUDGET=100000
AI_DAILY_CALL_BUDGET=200
AI_DAILY_BUDGET_ADMIN_MULTIPLIER=5
AI_FEATURE_BUDGETS={"fitbot_chat":50000,"food_snap":30000}
AI_FALLBACK_COST_TOKENS={"fitbot_chat":800,"food_snap":1500,"default":500}
AI_BUDGET_FAIL_MODE=closed

# Offline Logging & Write Idempotency Retention
IDEMPOTENCY_TTL_HOURS=168
OFFLINE_MAX_AGE_DAYS=30

# External APIs
NEWS_API_KEY=your_newsapi_key
RAPIDAPI_KEY=your_rapidapi_key

# OAuth & Brevo Transactional Email
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=http://localhost:1337/api/connect/google/callback
BREVO_API_KEY=your_brevo_api_key
BREVO_WEBHOOK_KEY=your_brevo_webhook_secret_key
EMAIL_FROM="FitTrack AI <no-reply@fittrack.app>"
BREVO_SANDBOX=false

# Optional Redis Cache & Rate Limiting (In-memory fallback if omitted)
REDIS_URL=redis://default:password@your-redis-host:6379

# Observability & Metrics
METRICS_TOKEN=your_secret_metrics_token
CLIENT_URL=http://localhost:5000

# AI Tuning & Safe Limits
AI_CACHE_TTL_MS=300000
AI_CACHE_MAX_ENTRIES=200
AI_MAX_OUTPUT_TOKENS=2500
MAX_CONCURRENT_AI_REQUESTS=25
MAX_USER_CONCURRENT_AI_REQUESTS=2
AQI_STANDARD=us_epa
STRICT_AI_KEYS=false
CI_DRY_RUN=false
```

### Step 3: Run One-Time Idempotency Index Migration
If upgrading an existing database or initial local database, sync the idempotency retention indexes:
```bash
node scripts/migrate-idempotency-index.js
```
This safely updates the `IdempotencyKey` collection schema with a 7-day TTL index (`expiresAt`), drops deprecated short-lived TTLs, and creates compound `{ user: 1, key: 1 }` unique indexes.

### Step 4: Launch Backend Server
```bash
npm run dev
```
> The server boots on `http://localhost:1337`. If the database has no blog posts, the seed service automatically seeds initial fitness articles.

### Step 5: Verify Backend with Smoke Test
In a new terminal window, verify all public and core endpoints:
```bash
npm run test:smoke
```

---

## 💻 3. Frontend Client Setup (`client/`)

### Step 1: Install Dependencies
```bash
cd ../client
npm install
```

### Step 2: Configure Environment
Copy the environment template:
```bash
cp .env.example .env
```
Edit `client/.env`:
```env
VITE_API_URL=http://localhost:1337
```
> **Development Proxy Note:** If `VITE_API_URL` is omitted, the Vite development server automatically proxies `/api` and `/uploads` requests to `http://localhost:1337`.

### Step 3: Launch Vite Dev Server
```bash
npm run dev
```
> The client launches on `http://localhost:5000` (or Vite's dynamically assigned port). Open your browser and navigate to the address shown in the terminal.

---

## 🧪 4. Running Automated Tests

FitTrack AI features **872 automated tests** across backend and frontend suites.

### Backend Test Suite (Node.js Native Test Runner)
```bash
cd ../server
npm test
```
- Executes 778 tests across 220 test suites using Node.js native `node --test`.
- Runs full controller, middleware, AI budget, idempotency, offline sync, and security suites without external test harnesses.

### Frontend Test Suite (Vitest + React Testing Library)
```bash
cd ../client
npm test
```
- Executes 94 tests across 12 test suites using Vitest, `@testing-library/react`, and `jsdom`.
- Verifies offline queue engines, sync UI, daily totals calculations, and budget banners.

---

## 🛠️ Helpful Development Commands

| Directory | Command | Description |
|---|---|---|
| `server/` | `npm run dev` | Start Express backend with nodemon hot reloading |
| `server/` | `npm test` | Run all 778 native backend tests |
| `server/` | `npm run test:smoke` | Run HTTP server boot and endpoint smoke tests |
| `server/` | `node scripts/backfill-weightlog-localday.js` | Backfill timezone-safe `localDay` on weight entries |
| `server/` | `node scripts/migrate-idempotency-index.js` | Ensure 7-day TTL and unique index on idempotency keys |
| `client/` | `npm run dev` | Start Vite dev server on port 5000 with HMR |
| `client/` | `npm test` | Run Vitest unit and component tests |
| `client/` | `npm run build` | Compile TypeScript and produce production client bundle in `dist/` |
| `root` | `npm run test:all` | Run complete backend and client test suites from root |
