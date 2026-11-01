# 📦 Modular Packages & Ecosystem

FitTrack AI maintains **7 decoupled, production-grade npm packages** published under the [`@jashan-randhawa/`](https://github.com/Jashan-randhawa/AI-FitnessTracker1/pkgs/npm) scope on **GitHub Packages** (`https://npm.pkg.github.com`).

These libraries extract the platform's core algorithmic, security, and UI components into standalone modules that can be consumed across JavaScript and TypeScript projects.

---

## 🧭 Packages Catalog

| Package | Version | Ecosystem | Description |
|---|---|---|---|
| [`@jashan-randhawa/openrouter-resilient-client`](https://github.com/Jashan-randhawa/AI-FitnessTracker1/pkgs/npm/openrouter-resilient-client) | `0.1.0` | Node.js / Universal | Resilient OpenRouter LLM client with automated fallback failover, jittered retry, and JSON extraction. |
| [`@jashan-randhawa/express-ai-guard`](https://github.com/Jashan-randhawa/AI-FitnessTracker1/pkgs/npm/express-ai-guard) | `0.1.0` | Express 4 & 5 | Dual-tier rate limiting (IP + User ID), request correlation ID (`X-Request-Id`), and error sanitization. |
| [`@jashan-randhawa/react-calendar-heatmap-streaks`](https://github.com/Jashan-randhawa/AI-FitnessTracker1/pkgs/npm/react-calendar-heatmap-streaks) | `0.1.0` | React 18 & 19 | Contribution-style heatmap with 4-level color scales, streak calculation, and timezone-safe date anchoring. |
| [`@jashan-randhawa/react-workout-tracker`](https://github.com/Jashan-randhawa/AI-FitnessTracker1/pkgs/npm/react-workout-tracker) | `0.1.0` | React 18 & 19 | Headless `useWorkoutSession` hook and live workout logging modal with wall-clock rest countdown and haptics. |
| [`@jashan-randhawa/react-motion-presets`](https://github.com/Jashan-randhawa/AI-FitnessTracker1/pkgs/npm/react-motion-presets) | `0.1.0` | React 18 & 19 | Framer Motion animation presets, `AnimatedNumber`, `StreamingWordReveal`, and accessible `CollapsibleCard`. |
| [`@jashan-randhawa/fitness-utils`](https://github.com/Jashan-randhawa/AI-FitnessTracker1/pkgs/npm/fitness-utils) | `0.1.0` | Multi-entrypoint | Universal fitness math (`.`), React audio/speech hooks (`./react`), and branded PDF reports (`./pdf`). |
| [`@jashan-randhawa/ai-nutrition-estimator`](https://github.com/Jashan-randhawa/AI-FitnessTracker1/pkgs/npm/ai-nutrition-estimator) | `0.1.0` | Node.js / Universal | Multimodal nutrition engine supporting NLP text meals, vision image analysis, MET exercise burn, and LRU cache. |

---

## 🛠️ Installation & Setup via GitHub Packages

Because these packages are published on GitHub Packages, configure your project's `.npmrc` file to route the `@jashan-randhawa` scope to GitHub's package registry.

### 1. Configure `.npmrc`
Create or edit `.npmrc` in your project root:
```ini
@jashan-randhawa:registry=https://npm.pkg.github.com
//npm.pkg.github.com/:_authToken=${GITHUB_TOKEN}
```
> [!NOTE]
> `GITHUB_TOKEN` requires the `read:packages` personal access token scope.

### 2. Install Packages
```bash
npm install @jashan-randhawa/openrouter-resilient-client
npm install @jashan-randhawa/express-ai-guard
npm install @jashan-randhawa/fitness-utils
```

---

## 📚 Deep Dive & Code Examples

### 1. `@jashan-randhawa/openrouter-resilient-client`
A production-ready client for OpenRouter and OpenAI-compatible endpoints with built-in fault tolerance:
- **Automatic Fallback Failover**: Switches seamlessly from primary models (`openai/gpt-4o-mini`) to backup models (`google/gemini-2.0-flash-001`) on provider outages or rate limits.
- **Jittered Exponential Retries**: Bounded backoff retry loops on HTTP 429 and 5xx errors.
- **Markdown JSON Extraction**: Extracts JSON blocks enclosed in markdown code fences without throwing syntax errors.

```typescript
import { ResilientOpenRouterClient } from '@jashan-randhawa/openrouter-resilient-client';

const client = new ResilientOpenRouterClient({
  apiKey: process.env.OPENROUTER_API_KEY!,
  primaryModel: 'openai/gpt-4o-mini',
  fallbackModel: 'google/gemini-2.0-flash-001',
  timeoutMs: 15000,
  maxRetries: 2,
});

const response = await client.completeChat({
  messages: [{ role: 'user', content: 'Suggest a 3-day workout split in JSON' }],
  responseFormat: 'json',
});

console.log(response.data);
```

---

### 2. `@jashan-randhawa/express-ai-guard`
A security middleware package tailored for Express APIs that proxy generative AI models:
- **Dual-Tier Rate Limiting**: Clamps IP-based traffic to prevent denial-of-service, alongside authenticated user ID clamping (`req.user.id`) to prevent NAT proxy starvation.
- **Request Tracing**: Injects and forwards an `X-Request-Id` UUID header across all request lifecycles.
- **Error Masking**: Suppresses upstream provider API keys and stack traces in production.

```javascript
import express from 'express';
import { createAiGuard } from '@jashan-randhawa/express-ai-guard';

const app = express();

const aiGuard = createAiGuard({
  ipLimit: 30, // 30 req/min per IP
  userLimit: 20, // 20 req/min per authenticated user
  windowMs: 60 * 1000,
  enableTracing: true,
});

app.use('/api/ai/*', aiGuard);
```

---

### 3. `@jashan-randhawa/react-calendar-heatmap-streaks`
An interactive 90-day contribution-style calendar heatmap component:
- **4-Level Emerald Scaling**: Colors scale dynamically based on calories consumed, burned, or workout duration.
- **Streak Calculation**: Computes active daily logging streaks and historical max streaks.
- **Interactive Day Selection**: Triggers `onSelectDate(dateString)` callbacks on cell clicks.

```tsx
import { CalendarHeatmap } from '@jashan-randhawa/react-calendar-heatmap-streaks';

export function NutritionHeatmap({ foodLogs }) {
  return (
    <CalendarHeatmap
      data={foodLogs}
      valueKey="calories"
      days={90}
      colorScale={['#1e293b', '#064e3b', '#047857', '#10b981', '#34d399']}
      onSelectDate={(date) => console.log('Selected date:', date)}
    />
  );
}
```

---

### 4. `@jashan-randhawa/react-workout-tracker`
A headless hook and modal component for live in-gym workout tracking:
- **`useWorkoutSession` Hook**: Manages active sets, reps, weight values, and rest timers.
- **Wall-Clock Accurate Rest Timer**: Calculates elapsed rest against `Date.now()`, avoiding background tab timing drift.
- **Haptic Vibration**: Emits vibration cues when rest intervals conclude.

```tsx
import { LiveWorkoutTrackerModal, useWorkoutSession } from '@jashan-randhawa/react-workout-tracker';

export function WorkoutView() {
  const session = useWorkoutSession({
    storageKey: 'active_workout_draft',
    onFinish: async (workoutData) => {
      await fetch('/api/activitylogs', { method: 'POST', body: JSON.stringify(workoutData) });
    },
  });

  return (
    <LiveWorkoutTrackerModal
      isOpen={session.isActive}
      session={session}
      onClose={() => session.discard()}
    />
  );
}
```

---

### 5. `@jashan-randhawa/react-motion-presets`
A library of accessible animation presets built on Framer Motion:
- **`AnimatedNumber`**: Smoothly interpolates numeric values (calories, hydration, steps) with spring physics.
- **`StreamingWordReveal`**: Renders streaming AI text responses word-by-word with fluid entrance animations.
- **`CollapsibleCard`**: Accessible expand/collapse card container with animated height transitions.

---

### 6. `@jashan-randhawa/fitness-utils`
A multi-entrypoint utility toolkit for fitness math, audio cues, and reports:
- **Main Entrypoint (`.`)**:
  - `calculateBMR(weightKg, heightCm, age, gender)`: Mifflin-St Jeor equation.
  - `calculateTDEE(bmr, activityLevel)`: Total Daily Energy Expenditure.
  - `deriveMacroSplit(targetCalories, proteinPct, carbsPct, fatPct)`: Exact macro grams.
  - `exportLogsToCSV(logs, filename)`: Comma-separated spreadsheet generator.
- **React Entrypoint (`./react`)**:
  - `useAudioChime()`: Web Audio API completion sound synthesis.
  - `useSpeechRecognition()` & `useSpeechSynthesis()`: Hands-free voice hooks.
- **PDF Entrypoint (`./pdf`)**:
  - `generateFitnessReportPDF(userData, logs, options)`: Multi-page branded PDF report generator using jsPDF and AutoTable.

---

### 7. `@jashan-randhawa/ai-nutrition-estimator`
A multimodal nutrition estimation toolkit:
- **NLP Text Parser**: Translates unstructured meal descriptions (e.g., *"2 eggs, toast with butter, black coffee"*) into structured macros.
- **Vision Image Bridge**: Formats and validates image payloads for multimodal vision models.
- **MET Calorie Burn Calculator**: Estimates caloric expenditure using the Compendium of Physical Activities MET database.
- **Bounded LRU Cache**: 5-minute memory cache preventing redundant duplicate requests.
