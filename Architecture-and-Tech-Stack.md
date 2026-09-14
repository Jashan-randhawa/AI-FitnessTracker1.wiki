# 🏗️ Architecture & Tech Stack

FitTrack AI is engineered as a decoupled modern web application with a high-performance React 19 single-page client and an Express.js REST API backed by MongoDB.

---

## 💻 Full Stack Overview

### Frontend Architecture (`client/`)
- **Core Library**: React 19.2
- **Language**: TypeScript ~5.9
- **Build Engine**: Vite 7.x
- **Design System**: Tailwind CSS v4 (using modernized `@theme` syntax)
- **Routing**: React Router v7
- **Motion & Micro-interactions**: Framer Motion 12.x
- **Data Visualization**: Recharts 3.x (Goal rings, calorie balance charts, macro breakdowns)
- **Icons**: Lucide React
- **Toast Notifications**: React Hot Toast

### Backend Architecture (`server/`)
- **Runtime**: Node.js (v18+)
- **Application Framework**: Express.js 4.19
- **Database & ODM**: MongoDB with Mongoose 8.x
- **Authentication**: Stateless JSON Web Tokens (JWT) signed with HS256 + bcryptjs password hashing
- **File Ingestion**: Multer (in-memory buffer handling for vision image uploads)
- **Security Middleware**: Helmet (HTTP security headers), CORS whitelist

### External Cloud & AI Services
- **OpenRouter AI**: Multi-model gateway for GPT-4o / Claude 3.5 / open-source vision and LLMs for food recognition and conversational coaching.
- **Open-Meteo**: Free, real-time meteorological API providing temperature, humidity, wind, and Air Quality Index (AQI) without API key requirements.
- **RapidAPI (YouTube138)**: Workout video discovery and embedded in-app video streaming.
- **Brevo API**: High-deliverability transactional HTTPS email API for expiring password reset tokens.
- **NewsAPI**: Live health and fitness news feeds.

---

## 📂 Repository Layout

```
AI-FitnessTracker1/
├── client/                              # React 19 + Vite Client
│   ├── public/                          # Favicons and static assets
│   ├── src/
│   │   ├── Pages/                       # Application Views
│   │   │   ├── Dashboard.tsx            # Analytics, dynamic rings, streak, water
│   │   │   ├── FoodLog.tsx              # Nutrition logging & AI food photo snap
│   │   │   ├── ActivityLog.tsx          # Exercise & calorie burn tracker
│   │   │   ├── AIAssistant.tsx          # FitBot AI chat interface
│   │   │   ├── Workouts.tsx             # Video library & Punjabi playlists
│   │   │   ├── MealPlanner.tsx          # Multi-day AI meal plan generator
│   │   │   ├── ActivityPlanner.tsx      # Multi-day AI workout routine generator
│   │   │   ├── Weather.tsx              # Live forecast & AQI monitoring
│   │   │   ├── Blog.tsx / BlogPost.tsx  # Fitness articles & news feed
│   │   │   ├── Profile.tsx              # User metrics & PDF export
│   │   │   ├── Login.tsx                # Auth form (Sign in / Sign up)
│   │   │   └── Onboarding.tsx           # Initial setup questionnaire
│   │   ├── components/                  # Reusable UI Components
│   │   │   ├── BottomNav.tsx            # Mobile fixed bottom navigation dock
│   │   │   ├── Sidebar.tsx              # Responsive sidebar & mobile slide-drawer
│   │   │   ├── Logo.tsx                 # Dynamic SVG animated logo
│   │   │   ├── DateDropdown.tsx         # Date picker dropdown
│   │   │   └── ui/                      # Buttons, inputs, modals, cards
│   │   ├── Context/                     # React Context State Providers
│   │   │   ├── AppContext.tsx           # Global user profile, food, activity state
│   │   │   └── Themecontext.tsx         # Dark / Light theme toggle state
│   │   └── configs/api.ts               # Axios client instance with Bearer interceptor
│
└── server/                              # Node.js + Express API Server
    ├── server.js                        # Server entry point
    └── src/
        ├── app.js                       # Express app configuration & middleware
        ├── config/db.js                 # MongoDB connection logic
        ├── models/                      # Mongoose schemas (User, Food, Activity, Water, Blog, Chat)
        ├── controllers/                 # Request handlers (auth, food, activity, ai, user)
        ├── routes/                      # Express route definitions
        ├── middleware/                  # JWT auth, Multer upload, error handling
        └── services/                    # OpenRouter AI & Brevo email dispatchers
```
