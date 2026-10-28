# 🔌 API Reference

Complete documentation of all REST API endpoints available on the FitTrack AI backend server (`http://localhost:1337`).

---

## 🔐 Authentication Header

All protected endpoints require the HTTP Authorization header:
```http
Authorization: Bearer <JWT_TOKEN>
```

---

## 👤 1. Authentication & Profile Routes

### Register Local Account
- **Endpoint**: `POST /api/auth/local/register`
- **Rate Limit**: 5 requests / 15 minutes
- **Body**:
```json
{
  "username": "jashan",
  "email": "jashan@example.com",
  "password": "Password123!"
}
```
- **Response (`200 OK`)**: `{ "jwt": "...", "user": { "id": "...", "username": "jashan", "email": "..." } }`

### Login Local Account
- **Endpoint**: `POST /api/auth/local`
- **Rate Limit**: 5 requests / 15 minutes
- **Body**: `{ "identifier": "jashan@example.com", "password": "Password123!" }`
- **Response (`200 OK`)**: `{ "jwt": "...", "user": { ... } }`

### Google OAuth Callback & Session Exchange
- **Initiate**: `GET /api/connect/google` (Redirects to Google consent)
- **Callback**: `GET /api/connect/google/callback` (Redirects to frontend with `#access_token=`)
- **Exchange Token**: `POST /api/auth/google/callback`
  - **Body**: `{ "access_token": "ya29..." }`
  - **Response (`200 OK`)**: `{ "jwt": "...", "user": { "id": "...", "username": "...", "googleLinked": true } }`

### Email Verification
- **Confirm Token**: `POST /api/auth/verify-email`
  - **Body**: `{ "token": "64_char_hex_token" }`
  - **Response (`200 OK`)**: `{ "message": "Email verified successfully. You may now sign in." }`
- **Resend Token**: `POST /api/auth/resend-verification`
  - **Rate Limit**: 3 requests / 15 minutes
  - **Body**: `{ "email": "user@example.com" }`

### Password Management (Add / Update)
- **Endpoint**: `POST /api/users/me/password`
- **Access**: Private (Bearer JWT)
- **Rate Limit**: 5 requests / 15 minutes
- **Body (Set first password on OAuth)**: `{ "newPassword": "SecurePassword123!" }`
- **Body (Update existing password)**: `{ "currentPassword": "OldPassword123!", "newPassword": "SecurePassword123!" }`
- **Step-Up Requirement**: Stale sessions (>15 min) receive `401 reauth_required`.

### Password Reset Flow (Brevo HTTPS)
- **Request Link**: `POST /api/password-reset/request`
  - **Rate Limit**: 3 requests / 1 hour
  - **Cooldown**: 60-second active token debouncing (prevents duplicate dispatches)
  - **Body**: `{ "email": "user@example.com" }`
- **Validate Token**: `GET /api/password-reset/validate?code=TOKEN`
  - **Response (`200 OK`)**: `{ "valid": true, "message": "Token is valid." }`
- **Reset Password**: `POST /api/password-reset/reset`
  - **Body**: `{ "code": "TOKEN", "newPassword": "SecurePassword123!" }`
  - **Password History**: Enforces rolling 5-password history protection.

### Email Webhook Receiver
- **Endpoint**: `POST /api/webhooks/email?key=YOUR_BREVO_WEBHOOK_KEY`
- **Access**: Timing-safe HMAC / Key Header
- **Rate Limit**: 120 requests / 1 minute
- **Body**: Event array from Brevo (`delivered`, `hard_bounce`, `soft_bounce`, `spam`)

### Fetch Authenticated User
- **Endpoint**: `GET /api/users/me`
- **Access**: Private (Bearer JWT)
- **Response (`200 OK`)**: Current user profile with height, weight, daily goals, macro targets, and onboarding answers.

### Update Profile, Username & Macro Targets
- **Endpoint**: `PUT /api/users/:id` or `PUT /api/users/me`
- **Access**: Private (Bearer JWT)
- **Body**:
```json
{
  "username": "jashan_fitness",
  "age": 28,
  "height": 180,
  "weight": 78,
  "goal": "maintain",
  "dailycaloriesintake": 2200,
  "dailycaloriesburned": 600,
  "dailyproteingoal": 165,
  "dailycarbsgoal": 220,
  "dailyfatgoal": 73,
  "dailywatergoal": 2800
}
```
- **Field Constraints**:
  - `username`: 3–30 characters, case-insensitive collision check (`409 Conflict` if taken).
  - `dailyproteingoal`: Target protein intake in grams (`min: 0`).
  - `dailycarbsgoal`: Target carbs intake in grams (`min: 0`).
  - `dailyfatgoal`: Target fat intake in grams (`min: 0`).
  - `dailywatergoal`: Daily hydration target in milliliters (`min: 0`).
  - *Note*: If macro goals are omitted or blank, defaults are derived automatically via `deriveGoals` (30% protein, 40% carbs, 30% fat from calorie intake, 2500 ml water).

---

## 🥗 2. Food & Nutrition Logging (`/api/foodlogs`)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/foodlogs?date=YYYY-MM-DD` | Retrieve all meals logged for specific date | Private |
| `POST` | `/api/foodlogs` | Create a new food log entry | Private |
| `DELETE` | `/api/foodlogs/:id` | Remove a food log record | Private |

#### Create Food Log Body
```json
{
  "name": "Grilled Chicken Breast with Rice",
  "calories": 450,
  "protein": 42,
  "carbs": 48,
  "fat": 6,
  "mealType": "Lunch",
  "date": "2026-10-28"
}
```

---

## 🏃 3. Activity & Exercise Logging (`/api/activitylogs`)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/activitylogs?date=YYYY-MM-DD` | Retrieve all workouts for date | Private |
| `POST` | `/api/activitylogs` | Log workout with duration, intensity, structured exercises, and sets | Private |
| `DELETE` | `/api/activitylogs/:id` | Remove an activity entry | Private |

#### Create Activity Log Body (Enriched Planner / Tracker Schema)
```json
{
  "name": "Push Day Hypertrophy",
  "duration": 55,
  "caloriesBurned": 380,
  "type": "weight training",
  "intensity": "high",
  "source": "planner",
  "date": "2026-10-28",
  "exercises": [
    {
      "name": "Barbell Bench Press",
      "sets": [
        { "setNumber": 1, "weight": 70, "reps": 10, "completed": true },
        { "setNumber": 2, "weight": 75, "reps": 8, "completed": true }
      ]
    }
  ]
}
```

---

## ⚖️ 4. Timezone-Safe Weight Tracking (`/api/weightlogs`)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/weightlogs` | Fetch user weight records sorted chronologically | Private |
| `POST` | `/api/weightlogs` | Log weight entry (with automatic timezone-safe `localDay` derivation) | Private |
| `DELETE` | `/api/weightlogs/:id` | Delete weight measurement record | Private |

#### Log Weight Body
```json
{
  "weight": 77.5,
  "unit": "kg",
  "bodyFat": 14.8,
  "notes": "Morning measurement, fasted",
  "date": "2026-10-28T07:30:00.000Z"
}
```
*Note*: `localDay` (`"2026-10-28"`) is derived automatically from the client timestamp and timezone header, backed by a compound unique index on `{ user: 1, localDay: 1 }` with `partialFilterExpression` protecting legacy entries.

---

## 📊 5. Daily & Range Summary Aggregations (`/api/summary`)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/summary/day?date=YYYY-MM-DD` | Single-pass aggregated daily totals (calories in/out, macros, water, net balance) | Private |
| `GET` | `/api/summary/range?startDate=YYYY-MM-DD&endDate=YYYY-MM-DD` | Multi-day aggregated analytics and trend summary | Private |

#### Day Summary Response (`200 OK`)
```json
{
  "date": "2026-10-28",
  "caloriesIn": 1850,
  "caloriesOut": 450,
  "netCalories": 1400,
  "water": 2250,
  "macros": {
    "protein": 145,
    "carbs": 180,
    "fat": 58
  },
  "goals": {
    "calorieGoal": 2200,
    "proteinGoal": 165,
    "waterGoal": 2800
  }
}
```

---

## 📡 6. Real-Time Server-Sent Events (SSE) (`/api/events`)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `POST` | `/api/events/ticket` | Generate short-lived authentication ticket for SSE stream | Private |
| `GET` | `/api/events?ticket=TICKET` | Stream live server events (`kind: 'weight'`, hydration, food log) | Ticket Auth |

#### Ticket Request & Connection Flow
1. Client POSTs to `/api/events/ticket` with `Authorization: Bearer <JWT>`.
2. Server returns `{ "ticket": "uuid-v4-ticket", "expiresIn": 60 }`.
3. Client opens `EventSource('/api/events?ticket=uuid-v4-ticket')`.
4. Server broadcasts reactive events (e.g. `{ "kind": "weight", "userId": "..." }`) triggering zero-reload cache invalidation across open tabs.

---

## 💬 7. Chat History & Conversation Sessions (`/api/chathistories`)

| Method | Endpoint | Description | Rate Limit | Access |
|---|---|---|---|---|
| `GET` | `/api/chathistories` | Retrieve all chat sessions for authenticated user | — | Private |
| `POST` | `/api/chathistories` | Save or create a new chat session document | 30 req / 1m | Private |
| `GET` | `/api/chathistories/session/:sessionId` | Retrieve messages for a specific session | — | Private |
| `PUT` | `/api/chathistories/session/:sessionId` | Upsert message history for a specific session | 30 req / 1m | Private |
| `DELETE` | `/api/chathistories/session/:sessionId` | Delete a single chat session | — | Private |
| `DELETE` | `/api/chathistories/all` | Purge all chat sessions and context memory | — | Private |

#### Upsert Chat Session Body
```json
{
  "sessionId": "sess-workout-advice-01",
  "title": "Leg Day Progression & Rest Advice",
  "messages": [
    { "role": "user", "content": "What is the best rep range for hypertrophy?" },
    { "role": "assistant", "content": "For hypertrophy, 6–12 reps with 1–2 reps in reserve (RIR) is optimal." }
  ]
}
```

---

## 🏋️ 8. Workout Plans & Voice Set Logging

### Workout Plans (`/api/workout-plans`)
| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/workout-plans` | List all saved workout plans for authenticated user | Private |
| `GET` | `/api/workout-plans/active` | Fetch user's currently active workout plan | Private |
| `POST` | `/api/workout-plans` | Save a new plan (auto-deactivates previous active plan) | Private |
| `PUT` | `/api/workout-plans/:id/activate` | Set specific saved plan as active | Private |
| `DELETE` | `/api/workout-plans/:id` | Delete a saved workout plan | Private |

### Workout Recommendations & Voice Logging (`/api/workouts`)
| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/workouts/recommendations` | Get personalized workout recommendations based on profile | Private |
| `POST` | `/api/workouts/parse-voice-set` | Multimodal gym set parser (audio upload or speechText) | Private |

#### Voice Set Parser Request (Multipart or JSON)
- **Endpoint**: `POST /api/workouts/parse-voice-set`
- **Form Field**: `audio` (Audio file up to 10MB) or `speechText` (`"Bench press 80 kilos for 8 reps, felt like RPE 8.5"`)
- **Response (`200 OK`)**:
```json
{
  "exercise": "Bench Press",
  "weight": 80,
  "weightUnit": "kg",
  "reps": 8,
  "rpe": 8.5,
  "confidence": 0.95
}
```

---

## 💧 9. Water Intake Logging (`/api/waterlogs`)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/waterlogs?date=YYYY-MM-DD` | Fetch total water volume consumed for date | Private |
| `POST` | `/api/waterlogs` | Log water intake (`{ "amount": 250, "date": "2026-10-28" }`) | Private |
| `DELETE` | `/api/waterlogs/:id` | Delete water entry | Private |

---

## 🤖 10. Generative AI Endpoints

### Chat with FitBot Coach
- **Endpoints**: `POST /api/ai-assistant/chat` and `POST /api/ai/chat` (alias)
- **Access**: Private (Bearer JWT)
- **Rate Limit**:
  - `aiLimiter`: 30 requests / 1 minute (per IP)
  - `aiUserLimiter`: 20 requests / 1 minute (per user account post-JWT)
  - `fitbotRateLimiter`: 30 requests / 1 hour token bucket
- **Concurrency & Cache Controls**:
  - `MAX_USER_CONCURRENT_AI_REQUESTS`: Throttles parallel requests per user account.
  - `skipCache` / `regenerate`: Bypasses 5-minute bounded LRU cache when fresh output is requested.
- **Payload Constraints & Truncation**:
  - `messages`: Array of max 50 items (older items gracefully truncated if exceeded).
  - `message.content`: Max 8,000 characters per message.
  - `totalChars`: Max 40,000 characters per conversation payload.
  - `userContext`: Max 4,000 characters.
- **Resilience Features**:
  - 1–2 exponential retries on network hiccups, timeouts, and 429/5xx status codes.
  - Automatic fallback model failover (`OPENROUTER_FALLBACK_MODEL`).
  - Structured Zod JSON validation and repair retry for plan generation.
  - 5-minute in-memory bounded LRU query cache for identical prompt hashes.
  - Graceful `503 Service Unavailable` on upstream provider outages.
- **Body**:
```json
{
  "messages": [
    { "role": "user", "content": "Suggest a high-protein post-workout snack under 200 calories" }
  ],
  "userContext": "Target: 2200 kcal, Weight: 78kg"
}
```
- **Response (`200 OK`)**:
```json
{
  "success": true,
  "reply": "Greek yogurt (150g) with a handful of fresh berries gives you 17g of protein and only 130 kcal!",
  "usage": {
    "prompt_tokens": 820,
    "completion_tokens": 42,
    "total_tokens": 862
  },
  "model": "openai/gpt-4o-mini",
  "cached": false
}
```

### AI Memory & Privacy Management
- **Endpoint**: `GET /api/ai-assistant/memory`
  - **Access**: Private (Bearer JWT)
  - **Description**: Returns remembered context and preferences for the authenticated user.
- **Endpoint**: `DELETE /api/ai-assistant/memory`
  - **Access**: Private (Bearer JWT)
  - **Description**: Purges active memory and contextual session history.

### AI Food Snap (Vision Analysis)
- **Endpoint**: `POST /api/image-analysis`
- **Access**: Private (Bearer JWT)
- **Rate Limit**: 10 requests / 1 hour (`foodSnapRateLimiter`) + 30 requests / 1 minute
- **Content-Type**: `multipart/form-data`
- **Form Field**: `image` (Binary file upload, max 4MB)
- **Response (`200 OK`)**:
```json
{
  "foodName": "Avocado Toast with Poached Egg",
  "calories": 320,
  "macros": {
    "protein": 14,
    "carbs": 24,
    "fat": 18
  },
  "confidence": 0.92,
  "autoSaved": true
}
```

### Natural Language Nutrition Estimator
- **Endpoint**: `POST /api/food-estimate`
- **Access**: Private (Bearer JWT)
- **Rate Limit**: 30 requests / 1 minute
- **Body**: `{ "description": "1 bowl oatmeal with almond milk and banana" }`
- **Response (`200 OK`)**: `{ "calories": 290, "protein": 7, "carbs": 52, "fat": 5 }`

### Calorie Burn Estimator
- **Endpoint**: `POST /api/calorie-estimate`
- **Access**: Private (Bearer JWT)
- **Rate Limit**: 30 requests / 1 minute
- **Body**: `{ "activity": "Swimming freestyle", "duration": 45 }`
- **Response (`200 OK`)**: `{ "caloriesBurned": 380 }`

---

## 🎥 11. Media & Workout Video Search

### Workout Video Query (RapidAPI Proxy)
- **Endpoint**: `GET /api/youtube/search?q=full+body+hiit`
- **Access**: Private (Bearer JWT)
- **Rate Limit**: 30 requests / 1 minute
- **Caching**: 24-hour server-side TTL caching (Redis / in-memory Map) returning `X-Cache: HIT/MISS` headers.
- **Response (`200 OK`)**:
```json
{
  "contents": [
    {
      "video": {
        "videoId": "abc123xyz",
        "title": "20 Min Full Body HIIT Workout",
        "thumbnails": [{ "url": "https://..." }]
      }
    }
  ]
}
```

---

## 📝 12. Blog & Articles Management (`/api/blogs`)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/blogs` | Retrieve paginated public articles | Public |
| `GET` | `/api/blogs/:id` | Fetch full content of specific article | Public |
| `POST` | `/api/blogs` | Create a new blog post | Admin Only (`isAdmin: true`) |
| `PUT` | `/api/blogs/:id` | Update an existing blog post | Admin Only (`isAdmin: true`) |
| `DELETE` | `/api/blogs/:id` | Remove a blog post | Admin Only (`isAdmin: true`) |

#### Admin Authorization (`requireAdmin`) & Field Whitelisting
All write operations (`POST`, `PUT`, `DELETE`) require an authenticated user with `{ "isAdmin": true }` in the database. Non-admin users attempting to write receive `403 Forbidden` with `"Administrator access required."`. In addition, controllers enforce strict field whitelisting (`title`, `content`, `category`, `image`, `tags`).

#### Setting Admin Access (MongoDB)
Admin access cannot be granted via public API. It must be set directly on the user's document:

**Via MongoDB Atlas:**
1. Browse Collections → `fittrack` → `users`.
2. Find document: `{ "email": "your-email@example.com" }`.
3. Add field: `isAdmin: true` (Type: **Boolean**).

**Via mongosh:**
```javascript
use fittrack
db.users.updateOne(
  { email: "your-email@example.com" },
  { $set: { isAdmin: true } }
)
```

---

## 🩺 13. System Health & Observability

### Uptime & Database Health Check
- **Endpoint**: `GET /api/health`
- **Access**: Public
- **Response (`200 OK` or `503 Service Unavailable`)**:
```json
{
  "status": "ok",
  "uptime": 1420,
  "timestamp": "2026-10-28T12:00:00.000Z",
  "database": "connected"
}
```
- **X-Request-Id Correlation Header**: Returned on all responses (`X-Request-Id: 8b09a266-b698-4ec6-b48a-46ba1bef9bda`) for trace correlation across structured logs.

### Prometheus Application Metrics
- **Endpoints**: `GET /metrics` and `GET /api/metrics`
- **Access**: Protected by `METRICS_TOKEN` (via `Authorization: Bearer <TOKEN>` or `?token=<TOKEN>`). Public in development if token is unset.
- **Content-Type**: `text/plain; version=0.0.4; charset=utf-8`
- **Sample Output**:
```text
# HELP password_reset_requests_total Counter of password reset requests by outcome
# TYPE password_reset_requests_total counter
password_reset_requests_total{outcome="sent"} 12
password_reset_requests_total{outcome="locked"} 2
```
