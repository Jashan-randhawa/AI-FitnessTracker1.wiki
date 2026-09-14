# ⚡ Welcome to the FitTrack AI Wiki

Welcome to the official developer documentation and technical wiki for **FitTrack AI** (Repository: [Jashan-randhawa/AI-FitnessTracker1](https://github.com/Jashan-randhawa/AI-FitnessTracker1) • Live Demo: [ai-fitness-tracker1.vercel.app](https://ai-fitness-tracker1.vercel.app)).

FitTrack AI is a full-stack, intelligent health, nutrition, and fitness operating system powered by **React 19.2**, **TypeScript 5.9**, **Tailwind CSS v4**, **Node.js**, **Express 4.19**, **MongoDB Atlas**, and **OpenRouter Generative AI**.

---

## 🧭 Wiki Directory

| Section | Description |
|---|---|
| 🚀 **[[Getting Started]]** | Prerequisites, environment configuration, database setup, and local run guide |
| 🏗️ **[[Architecture & Tech Stack]]** | System architecture, frontend/backend stack, external APIs, and project layout |
| 🧠 **[[AI Core & Features]]** | FitBot personal coach, AI Food Snap (vision), NLP nutrition estimator, and workout/meal planners |
| 📊 **[[Health Analytics & Tracking]]** | Dynamic goal rings, activity streaks, net calorie calculation, hydration tracker, and BMI |
| 🏋️ **[[Workout Studio & Media]]** | In-app YouTube workout video streaming, Punjabi gym pump playlists, and weather/AQI |
| 🔌 **[[API Reference]]** | Complete REST endpoint documentation, request/response models, and JWT authentication |
| 🌐 **[[Deployment Guide]]** | Production deployment strategies for Vercel, Render/Railway, MongoDB Atlas, and Brevo |

---

## ⚡ System Architecture at a Glance

```mermaid
graph TD
    Client["Client (React 19.2 + TypeScript + Tailwind v4 + Vite 7)"]
    Server["Server (Node.js + Express 4.19)"]
    DB[("Database (MongoDB Atlas)")]
    OpenRouter["OpenRouter AI (LLM / Multimodal Vision)"]
    OpenMeteo["Open-Meteo (Live Weather & AQI)"]
    Brevo["Brevo API (Transactional Password Reset)"]
    YouTube["RapidAPI (YouTube Video Streaming)"]

    Client -->|REST API / JWT Bearer| Server
    Client -->|Direct Weather Forecast & AQI| OpenMeteo
    Server -->|Mongoose 8 ODM| DB
    Server -->|Vision Analysis & FitBot Chat| OpenRouter
    Server -->|Password Reset Emails| Brevo
    Server -->|Workout Video Query| YouTube
```

---

## 🌟 Key Platform Highlights

- **🧠 Multimodal AI Vision & NLP**: Upload a meal photo to calculate calories and macronutrients instantly via OpenRouter vision models, or describe meals in natural language.
- **💬 FitBot Context-Aware Coach**: A personalized conversational coach that remembers your daily calorie targets, consumed/burned metrics, and past session history.
- **📊 Responsive Health Analytics**: Dynamic goal rings (Calories In, Calories Out, Active Minutes), activity streak tracker with confetti rewards, and interactive water intake log with quick-add volume presets.
- **📱 Mobile-First Architecture**: Features a native-like fixed bottom navigation dock, `viewport-fit=cover` safe-area padding for modern smartphone notches, and full-height `100dvh` mobile chat viewports.
- **🏋️ Workout Studio & Punjabi Playlists**: In-app embedded YouTube workout video player coupled with curated high-energy Punjabi gym pump mixes (Diljit Dosanjh, AP Dhillon, Sidhu Moosewala, Karan Aujla, Shubh).
- **🌤️ Outdoor Training Safety**: Live Open-Meteo weather forecasts and real-time Air Quality Index (AQI) tracking for outdoor workouts.
