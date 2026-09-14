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
- **Body**: `{ "identifier": "jashan@example.com", "password": "Password123!" }`
- **Response (`200 OK`)**: `{ "jwt": "...", "user": { ... } }`

### Fetch Authenticated User
- **Endpoint**: `GET /api/users/me`
- **Response (`200 OK`)**: Current user profile with height, weight, daily goals, and onboarding answers.

### Update Profile & Metrics
- **Endpoint**: `PUT /api/users/:id`
- **Body**: `{ "height": 180, "weight": 78, "calorieTarget": 2200, "waterTarget": 3000 }`

---

## 🥗 2. Food & Nutrition Logging (`/api/foodlogs`)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/foodlogs?date=YYYY-MM-DD` | Retrieve all meals logged for specific date |
| `POST` | `/api/foodlogs` | Create a new food log entry |
| `DELETE` | `/api/foodlogs/:id` | Remove a food log record |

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

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/activitylogs?date=YYYY-MM-DD` | Retrieve all workouts for date |
| `POST` | `/api/activitylogs` | Log workout with duration and calories burned |
| `DELETE` | `/api/activitylogs/:id` | Remove an activity entry |

---

## 💧 4. Water Intake Logging (`/api/waterlogs`)

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/waterlogs?date=YYYY-MM-DD` | Fetch total water volume consumed for date |
| `POST` | `/api/waterlogs` | Log water intake (`{ "amount": 250, "date": "2026-09-14" }`) |
| `DELETE` | `/api/waterlogs/:id` | Delete water entry |

---

## 🤖 5. Generative AI Endpoints

### Chat with FitBot Coach
- **Endpoint**: `POST /api/ai-assistant/chat`
- **Body**: `{ "message": "Suggest a high-protein post-workout snack under 200 calories" }`
- **Response (`200 OK`)**:
```json
{
  "reply": "Greek yogurt (150g) with a handful of fresh berries gives you 17g of protein and only 130 kcal!",
  "sessionId": "66f4..."
}
```

### AI Food Snap (Vision Analysis)
- **Endpoint**: `POST /api/image-analysis`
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
- **Body**: `{ "description": "1 bowl oatmeal with almond milk and banana" }`
- **Response (`200 OK`)**: `{ "calories": 290, "protein": 7, "carbs": 52, "fat": 5 }`
