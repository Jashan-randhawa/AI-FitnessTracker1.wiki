# 🧠 AI Core, Intelligence & Vision Features

FitTrack AI features a comprehensive, multi-tiered artificial intelligence engine designed to convert biometric telemetry, natural language, voice recordings, and food imagery into actionable fitness and nutritional intelligence.

---

## 🧭 Intelligence Architecture Overview

The platform coordinates two primary generative AI providers:
1. **OpenRouter AI**: Powers conversational coaching (FitBot), structured meal planning, and workout routine generation with automated model fallback (`openai/gpt-4o-mini` $\to$ `google/gemini-2.0-flash-001`).
2. **Google Gemini API (`@google/generative-ai`)**: Powers multimodal Food Snap v2 computer vision meal recognition and speech-to-set hands-free gym voice logging.

---

## 💬 1. FitBot Personal Coach (`/api/ai-assistant/chat` & `/api/ai/chat`)

FitBot is a context-aware fitness and nutrition coach capable of maintaining multi-turn conversations while adapting recommendations to the user's live biometric profile.

### Server-Built Fitness Context (`fitnessContext.service.js`)
Unlike naive AI integrations that trust client-supplied state, FitTrack AI constructs the conversation context strictly on the server:
- **Biometric Synchronization**: Directly queries the database for user weight, age, height, daily calorie target, water target, and current day's logged nutrition/exercise.
- **Timezone Awareness**: Normalizes the current local calendar day from the client's validated `X-Timezone` header (e.g., `America/New_York` or `Asia/Kolkata`).
- **Data Privacy & Tamper Resistance**: Context sent from the client is never forwarded to the model. Missing biometric fields are explicitly passed as "unavailable" rather than defaulting to zero.
- **Cache Isolation**: Bounded 5-minute query caching (`AI_CACHE_TTL_MS`) partitions cache keys by `{ promptText, promptVersion, userId }`, preventing cross-user cache contamination.

### Weather & Environmental Context (Optional)
When queries relate to outdoor workouts, the client can provide a compact environmental observation:
- Includes temperature, weather conditions, precipitation probability, and Air Quality Index (AQI).
- Server validates all metrics against fixed numeric bounds; observations older than 3 hours are discarded as stale.
- AQI follows the US EPA standard (`AQI_STANDARD=us_epa`). Raw GPS coordinates and geographic place names are scrubbed to preserve user privacy.

### Zod Contracts & Structured Plan Generation
When generating multi-day workout splits or nutrition plans:
- Server system prompts enforce JSON output schemas validated via **Zod 4.6.5**.
- Automatically rejects invalid workouts, negative calories, or unrealistic durations ($> 720$ minutes).
- Automatic repair retry loops re-prompt the model if the returned JSON fails structural validation.

### Clinical Safety Boundaries & Safe Harbor
FitBot incorporates clinical safe harbor rules to protect user health:
- **Hypocaloric Safety**: Refuses to generate or endorse caloric deficits falling below 1,000 kcal/day or dangerous starvation protocols.
- **Non-Diagnosis Guarantees**: Explicitly declines medical diagnoses, prescription advice, or rehabilitation for acute physical injuries.
- **High-Intensity Guardrails**: Requires affirmative confirmation before prescribing intense training splits for users with beginner fitness levels or cardiovascular flags.

### Resilience, Retries & Fallback Failover
- **Exponential Backoff**: Automatic retry loops with jitter for transient 429 and 5xx upstream provider errors.
- **Automated Model Failover**: If the primary model (`OPENROUTER_MODEL`) experiences outages or timeouts ($> 15$s), the system seamlessly fails over to `OPENROUTER_FALLBACK_MODEL` (`google/gemini-2.0-flash-001`).
- **Sliding-Window Conversation Truncation**: Bounded history limits (maximum 50 messages, 8,000 characters per message) prevent context overflow and token inflation.

---

## 🎙️ 2. Gemini Multimodal Voice Gym Logger (`/api/workouts/parse-voice-set`)

The Workout Studio includes a hands-free gym set logger designed for use during active training sessions:
- **Audio & Text Support**: Accepts recorded audio blobs (audio/webm, audio/mp4, audio/wav) via Multer multipart streaming or typed text phrases.
- **Multimodal Gemini Parsing**: Transcribes natural gym speech (e.g., *"Did 4 sets of barbell incline bench press with 185 pounds for 8 reps at RPE 8.5"*).
- **Metric & Imperial Normalization**: Automatically converts imperial weights (lbs) to metric (kg) while extracting:
  - Exercise name
  - Weight in kilograms
  - Repetitions
  - Rate of Perceived Exertion (RPE 1–10)
  - Target muscle group
- **Deterministic Regex Fallback**: If Gemini is unreachable or offline, the server executes a deterministic regex parser locally, guaranteeing zero-cost fallback for standard set descriptions.

---

## 📸 3. Food Snap v2 Multimodal Vision Pipeline (`/api/image-analysis`)

Food Snap allows users to photograph meals using their phone camera or desktop upload for instant calorie and macronutrient breakdown.

```mermaid
flowchart LR
    Photo["User Photo / Camera"] --> Resize["Client imageResize.ts\n(<=1024px, EXIF, PNG White BG, JPEG q82)"]
    Resize --> Upload["Multipart Stream\n(Multer In-Memory Buffer)"]
    Upload --> Val["Server imageValidation.js\n(Magic Bytes, <=4MB, <=50MP)"]
    Val --> Gemini["Gemini 2.5 Flash Vision\n(Multimodal Nutrition Analysis)"]
    Gemini --> AutoSave{"autoSave=true?"}
    AutoSave -->|Yes & Confidence >= 0.75| Save["Persist directly to FoodLog\n(1 Roundtrip Auto-Save)"]
    AutoSave -->|No| Review["Return JSON to Client\n(User Review Modal)"]
```

### Client-Side Pre-Processing (`client/src/utils/imageResize.ts`)
1. **Resolution Downscaling**: Clamps images to a maximum of 1,024px along the longest dimension while maintaining aspect ratio, shrinking 12–48MP mobile photos by ~90% in payload size.
2. **EXIF Auto-Rotation**: Inspects EXIF orientation tags via `createImageBitmap` so portrait phone captures are oriented correctly.
3. **Transparency Flattening**: Renders transparent PNG and WebP files onto a solid white background canvas before conversion, preventing black fill artifacts.
4. **Stepped Quality Optimization**: Encodes to JPEG at quality 0.82; if the payload still exceeds a 1.5MB soft target, steps down to 0.72 and 0.62.

### Server-Side Binary Magic-Byte Validation (`server/src/middleware/imageValidation.js`)
- **Magic-Byte Verification**: Directly examines raw buffer header signatures (JPEG `FF D8 FF`, PNG `89 50 4E 47`, WebP `52 49 46 46`), strictly ignoring untrusted client MIME headers.
- **Payload & Pixel Limits**: Rejects buffers $> 4$MB with `413 Payload Too Large` and dimensions exceeding 50 megapixels with `400 Bad Request (IMAGE_DIMENSIONS_TOO_LARGE)`.
- **Format Restrictions**: Disallows SVG, GIF, BMP, TIFF, and PDF formats with `415 Unsupported Media Type`.
- **Single-RTT Auto-Save**: When called with `POST /api/image-analysis?autoSave=true`, entries with confidence scores $\ge 0.75$ are saved directly to `FoodLog` in a single network roundtrip.

---

## 🤖 4. Per-User Daily AI Budgets & Cost Metering

To prevent credit exhaustion and fair-share abuse, FitTrack AI enforces per-user daily token and call ceilings.

### Daily Usage Ledger (`server/src/models/AiUsageDaily.js`)
- **Compound Unique Index**: `{ user: 1, day: 1 }` anchored to UTC calendar days (`YYYY-MM-DD`).
- **Granular Counters**:
  - `calls`: Total requests dispatched.
  - `tokens`: Total tokens consumed (`promptTokens` + `completionTokens`).
  - `featureUsage`: Independent counters for `fitbot_chat`, `planner_meal`, `planner_activity`, `food_snap`, `food_estimate`, `calorie_estimate`, and `voice_set`.
- **Automatic Retention**: 35-day TTL index on `expiresAt` automatically cleans historical records.

### Pre-Execution Enforcement Gate (`server/src/middleware/aiBudget.js`)
1. Evaluates user's remaining quota **before** invoking external AI providers.
2. If the user's daily budget is exhausted, immediately returns `HTTP 429 Too Many Requests` with `Retry-After` seconds until UTC midnight, zeroing out provider cost.
3. Integrates `AsyncLocalStorage` to record token usage across all turns, retries, fallback models, and JSON repairs during a request.
4. Updates the database atomically using MongoDB `$inc` with single-retry handling for concurrent insert races (`E11000`).

### Quota Response Headers
Every AI endpoint returns the following headers:
- `X-AI-Budget-Remaining-Tokens`: Remaining tokens for the current UTC day.
- `X-AI-Budget-Remaining-Calls`: Remaining calls for the current UTC day.
- `X-AI-Budget-Reset`: ISO timestamp of next UTC midnight rollover.

### HTTP 429 Error Contract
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

### In-App Visibility & Admin Monitoring
- **Client Banner (`client/src/Pages/AIAssistant.tsx`)**: Displays amber warning banners when reaching $\ge 80\%$ daily usage, and red lock banners when $100\%$ exhausted.
- **User Status Endpoint**: `GET /api/ai/usage` allows users to view their token balances.
- **Admin Leaderboard**: `GET /api/ai/admin/top-consumers` provides administrators with keyset-paginated lists of top token consumers for any UTC calendar day.
- **Prometheus Metrics**: Registers `ai_tokens_total`, `ai_requests_total`, `ai_provider_calls_total`, and `ai_budget_exhausted_total` for production monitoring.
