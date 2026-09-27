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

### Google OAuth Callback
- **Endpoint**: `GET /api/connect/google/callback`
- **Mechanism**: Extracts access token and redirects to the frontend using URL fragment (`#access_token=`) to avoid exposing tokens in browser history and HTTP Referer headers.

### Password Reset Request
- **Endpoint**: `POST /api/password-reset/request`
- **Rate Limit**: 3 requests / 1 hour
- **Body**: `{ "email": "jashan@example.com" }`
- **Response (`200 OK`)**: `{ "message": "If that email exists in our system, a password reset link has been sent." }`
  *(Returns a generic response regardless of whether the email exists to prevent user/email enumeration).*

### Password Reset Execution
- **Endpoint**: `POST /api/password-reset/reset`
- **Rate Limit**: 3 requests / 1 hour
- **Body**: `{ "token": "a1b2c3d4...", "newPassword": "NewSecurePassword123!" }`
- **Response (`200 OK`)**: `{ "message": "Password has been successfully reset. You may now log in with your new password." }`

### Fetch Authenticated User
- **Endpoint**: `GET /api/users/me`
- **Access**: Private (Bearer JWT)
- **Response (`200 OK`)**: Current user profile with height, weight, daily goals, and onboarding answers.

### Update Profile & Metrics
- **Endpoint**: `PUT /api/users/:id`
- **Access**: Private (Bearer JWT)
- **Body**: `{ "height": 180, "weight": 78, "calorieTarget": 2200, "waterTarget": 3000 }`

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
  "date": "2026-09-14"
}
```

---

## 🏃 3. Activity & Exercise Logging (`/api/activitylogs`)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/activitylogs?date=YYYY-MM-DD` | Retrieve all workouts for date | Private |
| `POST` | `/api/activitylogs` | Log workout with duration and calories burned | Private |
| `DELETE` | `/api/activitylogs/:id` | Remove an activity entry | Private |

---

## 💧 4. Water Intake Logging (`/api/waterlogs`)

| Method | Endpoint | Description | Access |
|---|---|---|---|
| `GET` | `/api/waterlogs?date=YYYY-MM-DD` | Fetch total water volume consumed for date | Private |
| `POST` | `/api/waterlogs` | Log water intake (`{ "amount": 250, "date": "2026-09-14" }`) | Private |
| `DELETE` | `/api/waterlogs/:id` | Delete water entry | Private |

---

## 🤖 5. Generative AI Endpoints

### Chat with FitBot Coach
- **Endpoint**: `POST /api/ai-assistant/chat`
- **Access**: Private (Bearer JWT)
- **Rate Limit**:
  - `aiLimiter`: 30 requests / 1 minute (per IP)
  - `aiUserLimiter`: 20 requests / 1 minute (per user account post-JWT)
- **Payload Constraints & Truncation**:
  - `messages`: Array of max 50 items (older items gracefully truncated if exceeded).
  - `message.content`: Max 8,000 characters per message.
  - `totalChars`: Max 40,000 characters per conversation payload.
  - `userContext`: Max 4,000 characters.
- **Resilience Features**:
  - 1–2 exponential retries on network hiccups, timeouts, and 429/5xx status codes.
  - Automatic fallback model failover (`OPENROUTER_FALLBACK_MODEL`).
  - Structured JSON validation and repair retry for Activity Planner.
  - 5-minute in-memory query cache for identical prompt hashes.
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

### AI Food Snap (Vision Analysis)
- **Endpoint**: `POST /api/image-analysis`
- **Access**: Private (Bearer JWT)
- **Rate Limit**: 20 requests / 1 minute
- **Content-Type**: `multipart/form-data`
- **Form Field**: `image` (Binary file upload)
- **Response (`200 OK`)**:
```json
{
  "foodName": "Avocado Toast with Poached Egg",
  "calories": 320,
  "macros": {
    "protein": 14,
    "carbs": 24,
    "fat": 18
  }
}
```

### Natural Language Nutrition Estimator
- **Endpoint**: `POST /api/food-estimate`
- **Access**: Private (Bearer JWT)
- **Rate Limit**: 20 requests / 1 minute
- **Body**: `{ "description": "1 bowl oatmeal with almond milk and banana" }`
- **Response (`200 OK`)**: `{ "calories": 290, "protein": 7, "carbs": 52, "fat": 5 }`

### Calorie Burn Estimator
- **Endpoint**: `POST /api/calorie-estimate`
- **Access**: Private (Bearer JWT)
- **Rate Limit**: 20 requests / 1 minute
- **Body**: `{ "activity": "Swimming freestyle", "duration": 45 }`
- **Response (`200 OK`)**: `{ "caloriesBurned": 380 }`

---

## 🎥 6. Media & Workout Video Search

### Workout Video Query (RapidAPI Proxy)
- **Endpoint**: `GET /api/youtube/search?q=full+body+hiit`
- **Access**: Private (Bearer JWT)
- **Rate Limit**: 30 requests / 1 minute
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

## 🩺 7. System Health & Observability

### Uptime & Database Health Check
- **Endpoint**: `GET /api/health`
- **Access**: Public
- **Response (`200 OK` or `503 Service Unavailable`)**:
```json
{
  "status": "ok",
  "uptime": 1420,
  "timestamp": "2026-09-27T12:00:00.000Z",
  "database": "connected"
}
```
- **X-Request-Id Correlation Header**: Returned on all responses (`X-Request-Id: 8b09a266-b698-4ec6-b48a-46ba1bef9bda`) for trace correlation across structured logs.
