# 📡 REST API Reference

This document provides the canonical technical specification for all REST API endpoints provided by the FitTrack AI backend.

---

## 🔐 Global Authorization & Headers

All private endpoints require standard HTTP Bearer token authentication:
```http
Authorization: Bearer <JWT_ACCESS_TOKEN>
```

When interacting with offline-capable or timezone-sensitive endpoints, clients provide:
- `Idempotency-Key`: UUID v4 string (8–128 characters) guaranteeing safe execution.
- `X-Timezone`: IANA timezone string (e.g., `America/New_York` or `Asia/Kolkata`) for accurate calendar anchoring.

---

## 🧭 Endpoint Catalog

### 1. Authentication & Session Management

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `POST` | `/api/auth/local/register` | Register user account and dispatch email verification token | 5 req / 15m | Public |
| `POST` | `/api/auth/local` | Authenticate with email & password; issues short-lived JWT & httpOnly refresh cookie | 5 req / 15m | Public |
| `POST` | `/api/auth/refresh` | Single-flight Refresh Token Rotation (RTR) via httpOnly cookie | 30 req / 15m | Public |
| `POST` | `/api/auth/logout` | Invalidate active session family and purge refresh token cookie | — | Private |
| `GET` | `/api/connect/google` | Initiate Google OAuth sign-in flow | — | Public |
| `POST` | `/api/auth/google/callback` | Exchange Google OAuth access token for JWT session (dual account linking) | — | Public |
| `POST` | `/api/email-verification/request` | Request fresh email verification link (60s debouncing) | 3 req / 15m | Public |
| `POST` | `/api/email-verification/confirm` | Confirm email verification token | 10 req / 15m | Public |
| `POST` | `/api/password-reset/request` | Request password reset email via Brevo HTTPS REST API (60s debounce) | 3 req / 1h | Public |
| `GET` | `/api/password-reset/validate` | Check token validity without consuming it | 10 req / 15m | Public |
| `POST` | `/api/password-reset/reset` | Set new password with valid token (5-password history protection) | 3 req / 1h | Public |
| `POST` | `/api/webhooks/email` | Brevo email delivery & bounce webhook receiver | 120 req / 1m | Webhook Secret |

---

### 2. User & Profile Management

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/users/me` | Fetch authenticated user profile and biometrics | — | Private |
| `PUT` | `/api/users/:id` | Update biometrics (weight, height, age, targets, username) | — | Private |
| `POST` | `/api/users/me/password` | Set initial password (for OAuth users) or change password with step-up verification | 5 req / 15m | Private |

---

### 3. Nutrition & Food Logging

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/foodlogs` | List all meal entries for authenticated user | — | Private |
| `POST` | `/api/foodlogs` | Log meal entry (Supports `Idempotency-Key` and offline replay) | — | Private |
| `GET` | `/api/foodlogs/:id` | Retrieve single food log by ID | — | Private |
| `PUT` | `/api/foodlogs/:id` | Update existing food log entry | — | Private |
| `DELETE` | `/api/foodlogs/:id` | Remove meal record | — | Private |

**POST `/api/foodlogs` Payload Bounds:**
- `name`: string (1–100 characters)
- `calories`: number (0 to 20,000 kcal)
- `protein`, `carbs`, `fat`: numbers (0 to 2,000 g)
- `mealtype` / `mealType`: `'breakfast' | 'lunch' | 'dinner' | 'snack'`

---

### 4. Activity & Exercise Logging

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/activitylogs` | List all logged workout activities | — | Private |
| `POST` | `/api/activitylogs` | Log workout session with optional structured exercises and sets (Supports `Idempotency-Key`) | — | Private |
| `GET` | `/api/activitylogs/:id` | Retrieve single activity entry | — | Private |
| `PUT` | `/api/activitylogs/:id` | Update activity record | — | Private |
| `DELETE` | `/api/activitylogs/:id` | Delete activity record | — | Private |

**POST `/api/activitylogs` Payload Bounds:**
- `activity`: string (1–100 characters)
- `duration`: number (1 to 1,440 minutes)
- `caloriesBurned`: number (0 to 10,000 kcal)

---

### 5. Timezone-Safe Weight Tracking

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/weightlogs` | Fetch chronological weigh-in history | — | Private |
| `POST` | `/api/weightlogs` | Log daily weight (Enforces 1 record per user per `localDay` with event-time conflict resolution) | — | Private |
| `DELETE` | `/api/weightlogs/:id` | Delete weigh-in record | — | Private |

**POST `/api/weightlogs` Conflict Contract:**
- `weightKg`: number (20 to 400 kg)
- When a same-day weigh-in arrives:
  - If event timestamp is **older** than the existing entry: ignored with `200 OK` and header `X-Conflict: stale-ignored`.
  - If event timestamp is **newer**: updates record and synchronizes `User.weight`.

---

### 6. Hydration & Water Logging

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/waterlogs` | Fetch all water intake logs | — | Private |
| `POST` | `/api/waterlogs` | Log water consumption (Supports `Idempotency-Key`) | — | Private |
| `PUT` | `/api/waterlogs/:id` | Update water intake record | — | Private |
| `DELETE` | `/api/waterlogs/:id` | Delete water entry | — | Private |

**POST `/api/waterlogs` Payload Bounds:**
- `amount`: number (1 to 10,000 ml)

---

### 7. Daily & Range Summaries

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/summary/day` | Get single-pass daily total summary (`?date=YYYY-MM-DD`) | — | Private |
| `GET` | `/api/summary/range` | Get multi-day aggregated trend summary (`?startDate=&endDate=`) | — | Private |

---

### 8. Real-Time Server-Sent Events (SSE)

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `POST` | `/api/events/ticket` | Generate short-lived ticket for EventSource connection | — | Private |
| `GET` | `/api/events` | Stream live server events (`?ticket=<UUID>`) | — | Ticket Auth |

---

### 9. Chat Sessions & History

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/chathistories` | Retrieve all chat sessions for authenticated user | — | Private |
| `POST` | `/api/chathistories` | Create a new conversation session | 30 req / 1m | Private |
| `GET` | `/api/chathistories/session/:sessionId` | Retrieve messages for a specific session | — | Private |
| `PUT` | `/api/chathistories/session/:sessionId` | Upsert message history for a session | 30 req / 1m | Private |
| `DELETE` | `/api/chathistories/session/:sessionId` | Delete single chat session | — | Private |
| `DELETE` | `/api/chathistories/all` | Purge all conversation history | — | Private |

---

### 10. Workout Plans & Voice Set Logging

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/workout-plans` | List all saved workout plans | — | Private |
| `GET` | `/api/workout-plans/active` | Fetch currently active workout routine | — | Private |
| `POST` | `/api/workout-plans` | Save new workout plan (auto-deactivates previous plan) | — | Private |
| `PUT` | `/api/workout-plans/:id/active` | Set plan as active | — | Private |
| `DELETE` | `/api/workout-plans/:id` | Delete workout plan | — | Private |
| `GET` | `/api/workouts/recommendations` | Get personalized workout recommendations | — | Private |
| `POST` | `/api/workouts/parse-voice-set` | Multimodal gym voice set parser (audio upload or text phrase) | — | Private |

---

### 11. Blog & Article Management (Role-Based Admin Access)

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/blogs` | Retrieve paginated public fitness articles | — | Public |
| `GET` | `/api/blogs/:id` | Fetch full content of specific article | — | Public |
| `POST` | `/api/blogs` | Create new blog post (Whitelisted fields only) | — | Admin Only (`isAdmin: true`) |
| `PUT` | `/api/blogs/:id` | Update existing blog post | — | Admin Only (`isAdmin: true`) |
| `DELETE` | `/api/blogs/:id` | Delete blog post | — | Admin Only (`isAdmin: true`) |

> 🔒 **Admin Privilege**: Set `{ "isAdmin": true }` on the user's document in the `users` MongoDB collection to grant administrative rights.

---

### 12. Generative AI, Daily Budgets & Media

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/ai/usage` | Fetch current user's daily token and call usage, limits, and reset timestamp | — | Private |
| `GET` | `/api/ai/admin/top-consumers` | Keyset-paginated list of top token consumers (`?day=YYYY-MM-DD&limit=&cursor=`) | — | Admin Only (`isAdmin: true`) |
| `POST` | `/api/ai-assistant/chat` | FitBot conversational coach with server-built biometrics context | 30 req/m (IP) + 20 req/m (User) | Private |
| `POST` | `/api/ai/chat` | Alias for `/api/ai-assistant/chat` | 30 req/m (IP) + 20 req/m (User) | Private |
| `POST` | `/api/image-analysis` | Multimodal Food Snap meal photo recognition (Multipart `image` or JSON base64; supports `?autoSave=true`) | 10 req / 1h (User) + 30 req / 1m (IP) | Private |
| `POST` | `/api/food-estimate` | Natural language text meal nutrition estimator | 30 req / 1m | Private |
| `POST` | `/api/calorie-estimate` | Natural language workout calorie burn estimator | 30 req / 1m | Private |
| `GET` | `/api/youtube/search` | Search exercise videos via RapidAPI proxy (24-hour server cache) | 30 req / 1m | Private |
| `GET` | `/api/news/headlines` | Fetch live health & fitness news headlines (1-hour cache) | 60 req / 15m | Public |

---

### 13. System Health & Observability

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/health` | Service uptime and MongoDB connection health verification | — | Public |
| `GET` | `/api/metrics` | Prometheus-compatible application metrics exposition | — | Token Auth (`METRICS_TOKEN`) |

---

## 🛡️ Response Headers & Error Specifications

### AI Quota Headers
Returned on all successful AI endpoints:
- `X-AI-Budget-Remaining-Tokens`: Integer remaining tokens for the current UTC day.
- `X-AI-Budget-Remaining-Calls`: Integer remaining calls for the current UTC day.
- `X-AI-Budget-Reset`: ISO timestamp of next UTC midnight rollover.

### AI Quota Rejection (`HTTP 429 Too Many Requests`)
```json
{
  "message": "Daily AI budget exceeded (TOKEN_BUDGET_EXCEEDED). Your budget will reset at midnight UTC.",
  "retryAfterSeconds": 41250,
  "remainingTokens": 0,
  "remainingCalls": 85,
  "resetAt": "2026-11-01T00:00:00.000Z",
  "error": {
    "message": "Daily AI budget exceeded (TOKEN_BUDGET_EXCEEDED). Your budget will reset at midnight UTC.",
    "code": "AI_DAILY_BUDGET_EXCEEDED",
    "retryAfterSeconds": 41250,
    "remainingTokens": 0,
    "remainingCalls": 85,
    "reason": "TOKEN_BUDGET_EXCEEDED",
    "resetAt": "2026-11-01T00:00:00.000Z"
  }
}
```

### Idempotency Replay Headers
- `Idempotency-Replayed: true`: Present on all responses fulfilled from previously cached execution results.
- `409 Conflict`: Returned with code `IDEMPOTENCY_IN_PROGRESS` and `Retry-After: 1` if a duplicate concurrent call arrives while the original request is in-flight.
- `422 Unprocessable Entity`: Returned with code `IDEMPOTENCY_KEY_REUSED` if an idempotency key is reused with a different route or payload.
