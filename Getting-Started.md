# 🚀 Getting Started

This guide walks you through setting up and running **FitTrack AI** locally on your development machine.

---

## 📋 Prerequisites

Ensure you have the following installed:
- **Node.js**: `>= 20.0.0` (Recommended: `v20.x` or `v22.x`)
- **npm**: `>= 8.0.0`
- **MongoDB**: Local MongoDB instance running at `mongodb://localhost:27017` or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster
- **OpenRouter API Key**: Free or paid key from [openrouter.ai](https://openrouter.ai) for AI coaching & vision nutrition analysis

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
Create a `.env` file in `server/`:

```env
HOST=0.0.0.0
PORT=1337
NODE_ENV=development
CLIENT_URL=http://localhost:5173

# Database Connection
MONGODB_URI=mongodb://127.0.0.1:27017/fittrack
# Or MongoDB Atlas:
# MONGODB_URI=mongodb+srv://<user>:<password>@cluster0.mongodb.net/fittrack?retryWrites=true&w=majority

# Security & JWT Auth
JWT_SECRET=super_secret_jwt_random_key_fittrack_2026
JWT_EXPIRES_IN=30d

# Artificial Intelligence (OpenRouter & Gemini)
OPENROUTER_API_KEY=sk-or-v1-your_openrouter_api_key_here
OPENROUTER_MODEL=openai/gpt-4o-mini
OPENROUTER_FALLBACK_MODEL=google/gemini-2.0-flash-001
GEMINI_API_KEY=your_gemini_api_key
LOG_LEVEL=info

# Optional Distributed Rate Limiting & Video Caching
REDIS_URL=redis://default:password@localhost:6379

# External Media & News APIs (Optional)
NEWS_API_KEY=your_newsapi_key
RAPIDAPI_KEY=your_rapidapi_key

# OAuth & Password Reset (Optional for basic local dev)
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_CALLBACK_URL=http://localhost:1337/api/connect/google/callback
BREVO_API_KEY=your_brevo_api_key
EMAIL_FROM="FitTrack AI <no-reply@fittrack.app>"
```

### Step 3: Run Unit Tests (Optional but Recommended)
```bash
npm test
```
> Executes the **635 unit tests across 176 suites** covering role-based blog admin authorization, user macro and water targets, Zod schema validation for AI meal/workout plans, FitBot retry and cancellation handling, context memory and privacy controls, release gates with clinical safety stops, authentication & JWT, dual sign-in matrix & password policies, signup email verification, Brevo transactional email resilience (F1–F5), calorie/food estimation, structured logging with secret scrubbing, health checks, and production error masking using Node's native test runner (`node --test`).

### Step 4: Launch the Backend
```bash
npm run dev
```
The server boots at `http://localhost:1337` and automatically seeds initial fitness blog articles if the database collection is empty.

### Step 5: Administrator Setup (Optional)
Blog writes (publishing, editing, and deleting articles via `/api/blogs`) are protected by the `requireAdmin` middleware. To grant an account administrative permissions:
1. Open MongoDB Atlas web UI or launch `mongosh`.
2. Locate the user document in the `users` collection by lowercase email:
   ```javascript
   use fittrack
   db.users.updateOne(
     { email: "your-email@example.com" },
     { $set: { isAdmin: true } }
   )
   ```
3. Confirm `{ "matchedCount": 1, "modifiedCount": 1 }`. Admin permissions are evaluated per-request against the database.

---

## 💻 3. Frontend Client Setup (`client/`)

### Step 1: Install Dependencies
Open a second terminal window:
```bash
cd client
npm install
```

### Step 2: Configure Client Environment
Create a `.env` file in `client/`:

```env
VITE_API_URL=http://localhost:1337
```
*(Note: Legacy `VITE_STRAPI_API_URL` is also supported for backward compatibility).*

### Step 3: Launch the Frontend
```bash
npm run dev
```
The development server will launch at `http://localhost:5173`. Open your browser to explore the dashboard, FitBot AI coach, planners, and workout studio.

---

## 🧪 4. Running Lint & Builds

Verify frontend type checks and production builds:
```bash
cd client
npm run lint
npm run build
```
Verify backend syntax and security scan:
```bash
cd server
node -c server.js
npm test
```
