# 🌐 Production Deployment Guide

This guide details the steps required to deploy **FitTrack AI** to production across cloud hosting platforms including Vercel, Render, Railway, and MongoDB Atlas.

---

## ⚡ Production Topology Overview

```text
┌─────────────────────────────────┐       ┌─────────────────────────────────┐
│     Client: Vercel (Edge CDN)   │       │    Server: Render / Railway     │
│   React 19 + Vite 8 SPA Bundle  │──────>│     Express 5 on Node.js 22     │
│  vercel.json /api/* Rewrites    │       │     Idempotency & AI Budgets    │
└─────────────────────────────────┘       └─────────────────────────────────┘
                                                           │
                                ┌──────────────────────────┼──────────────────────────┐
                                ▼                          ▼                          ▼
                     ┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐
                     │  MongoDB Atlas   │       │   Upstash Redis  │       │  External APIs   │
                     │  Primary + Replica│       │ 24h Cache / Limit│       │ Gemini/OpenRouter│
                     └──────────────────┘       └──────────────────┘       │ Brevo / RapidAPI │
                                                                           └──────────────────┘
```

---

## 🖥️ 1. Frontend Deployment (Vercel)

The frontend client is optimized for deployment on Vercel's global CDN:

### Project Settings
- **Framework Preset**: Vite
- **Root Directory**: `client`
- **Build Command**: `npm run build`
- **Output Directory**: `dist`
- **Install Command**: `npm install`

### Environment Variables
Configure the following in the Vercel Project Dashboard:
```env
VITE_API_URL=https://api.yourdomain.com
```
*(If utilizing Vercel API rewrites as described below, `VITE_API_URL` can be left empty or set to `/api`).*

### `vercel.json` API Rewrites (Same-Origin Proxy)
Modern mobile web browsers (notably iOS Safari) impose strict restrictions on cross-site `HttpOnly` third-party cookies. To ensure seamless refresh token rotation without cookie blocking, configure `client/vercel.json`:

```json
{
  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "https://api.yourdomain.com/api/:path*"
    },
    {
      "source": "/uploads/:path*",
      "destination": "https://api.yourdomain.com/uploads/:path*"
    },
    {
      "source": "/(.*)",
      "destination": "/index.html"
    }
  ]
}
```

---

## ⚙️ 2. Backend API Deployment (Render / Railway)

The backend server runs on Express 5 and Node.js 22 LTS.

### Render Configuration
1. Create a **New Web Service** connected to your repository.
2. Configure settings:
   - **Root Directory**: `server`
   - **Environment**: `Node`
   - **Node Version**: `22.x` (or add an environment variable `NODE_VERSION=22`)
   - **Build Command**: `npm install`
   - **Pre-Deploy Command**: `node scripts/migrate-idempotency-index.js`
   - **Start Command**: `node server.js`
   - **Health Check Path**: `/api/health`

### Required Production Environment Variables
Configure these variables in your hosting provider's dashboard:

```env
HOST=0.0.0.0
PORT=1337
NODE_ENV=production
LOG_LEVEL=info

# Database Connection (MongoDB Atlas)
MONGODB_URI=mongodb+srv://<username>:<password>@cluster0.yourdomain.mongodb.net/fittrack?retryWrites=true&w=majority

# Cryptographic Tokens & Cookie Security
JWT_SECRET=generate_using_openssl_rand_base64_48
JWT_EXPIRES_IN=30d
JWT_ACCESS_EXPIRES_IN=15m
REFRESH_TOKEN_SAMESITE=lax
REFRESH_TOKEN_EXPIRES_DAYS=30
REFRESH_TOKEN_SECURE=true
REFRESH_TOKEN_COOKIE_PATH=/api/auth

# Client Whitelist & Cors
CLIENT_URL=https://your-fittrack-app.vercel.app

# AI Providers & Model Selection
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

# Offline Logging & Idempotency Retention
IDEMPOTENCY_TTL_HOURS=168
OFFLINE_MAX_AGE_DAYS=30

# External APIs
NEWS_API_KEY=your_newsapi_key
RAPIDAPI_KEY=your_rapidapi_key

# OAuth & Brevo Transactional Email
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=https://api.yourdomain.com/api/connect/google/callback
BREVO_API_KEY=your_brevo_api_key
BREVO_WEBHOOK_KEY=your_brevo_webhook_secret_key
EMAIL_FROM="FitTrack AI <no-reply@yourdomain.com>"
BREVO_SANDBOX=false

# Optional Redis Cache (Upstash or Redis Cloud)
REDIS_URL=redis://default:password@your-redis-host:6379

# Metrics Protection
METRICS_TOKEN=your_secure_metrics_token
```

---

## 🗄️ 3. Database Deployment (MongoDB Atlas)

1. **Deploy Cluster**: Create an M0 (Free Tier) or M10+ shared/dedicated cluster on [MongoDB Atlas](https://www.mongodb.com/atlas).
2. **Network Access**: Add the outbound IP addresses of your backend server or set `0.0.0.0/0` (with strong database passwords).
3. **Database User**: Create a dedicated database user with `readWriteAnyDatabase` privileges on the `fittrack` database.
4. **Index Verification**: Mongoose schemas automatically build required indexes on boot (including compound unique index on `{ user: 1, localDay: 1 }` and TTL indexes on `AiUsageDaily` and `IdempotencyKey`).

---

## ✉️ 4. Transactional Email Setup (Brevo)

1. **Sender Authentication**: In the Brevo dashboard, add and verify your sending domain (configure DNS SPF, DKIM, and DMARC TXT records).
2. **Generate API Key**: Generate a REST API key under **SMTP & API** settings.
3. **Webhook Setup (Optional)**: Configure webhook receiver `https://api.yourdomain.com/api/webhooks/email` with event tracking for hard bounces and invalid addresses.

---

## 🚀 5. Post-Deployment Verification Checklist

Once deployed, execute the following verification steps:

- [ ] **Health Check**: Send a GET request to `https://api.yourdomain.com/api/health` and verify HTTP 200 with status `"healthy"` and MongoDB connection state `1`.
- [ ] **Prometheus Metrics**: Verify `https://api.yourdomain.com/api/metrics` responds with authorization token `Bearer <METRICS_TOKEN>`.
- [ ] **Run Production Smoke Test**:
  ```bash
  SMOKE_TARGET_URL=https://api.yourdomain.com node server/scripts/smoke-test.js
  ```
- [ ] **Cookie Inspection**: Inspect the `/api/auth/local` response in browser DevTools to ensure the `refreshToken` cookie is marked `HttpOnly; Secure; SameSite=Lax; Path=/api/auth`.
- [ ] **Server-Sent Events Stream**: Verify that `/api/events` successfully opens a streaming connection with ticket validation.
