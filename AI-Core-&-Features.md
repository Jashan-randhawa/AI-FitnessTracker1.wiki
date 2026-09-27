# 🧠 AI Core & Features

FitTrack AI embeds generative artificial intelligence into every facet of daily health management via **OpenRouter** multi-model endpoints.

---

## 🤖 1. FitBot Personal Coach (`/ai-assistant`)

FitBot is a context-aware conversational AI coach trained to act as an encouraging, knowledgeable certified fitness trainer and sports nutritionist.

### Context Injection Architecture
FitBot does not treat each message in isolation. When you open a chat session, the server gathers:
1. **User Profile Context**: Current weight, height, age, target goal (e.g. Hypertrophy, Fat Loss, Endurance), and daily calorie budget.
2. **Daily Metrics Context**: Total calories consumed today, total calories burned, and net caloric deficit/surplus.
3. **Conversation Memory**: Preserved chat history stored in MongoDB under the `Chat` model.

This allows FitBot to answer questions like *"What should I have for dinner?"* with precision:
> *"Looking at your log, you've consumed 1,450 kcal and 90g of protein out of your 2,000 kcal target. I recommend a dinner with ~40g of protein, like grilled chicken breast with roasted sweet potatoes and asparagus (approx. 450 kcal)."*

### 🛡️ Token Flooding & Prompt Injection Guardrails
To prevent quota exhaustion, denial-of-service, or runaway LLM token bills, the `/api/ai-assistant/chat` endpoint enforces strict payload boundaries:
- **Maximum Messages**: Capped at `50` messages in a single history payload.
- **Maximum Message Length**: Capped at `4,000` characters per individual message.
- **Maximum User Context**: Capped at `5,000` characters for user context data.
- **IP Rate Limiting**: Capped at `20` requests per minute via `express-rate-limit`.
- Violating payloads immediately trigger a clean `400 Bad Request` with structured error feedback before reaching OpenRouter APIs.

---

## 📸 2. AI Food Snap (Vision Analysis)

Upload or capture a photo of any meal directly from your smartphone or desktop:
- **Endpoint**: `POST /api/image-analysis` (Rate-limited: 20 req/min)
- **Pipeline**:
  1. The image is processed through Multer memory storage (`2.4.x`).
  2. The buffer is converted to a base64 Data URI.
  3. Dispatched to OpenRouter's vision models (such as `openai/gpt-4o-mini` or `google/gemini-flash`).
  4. The model identifies dish components, estimates portion sizes, and returns structured JSON containing:
     - Identified Dish Name
     - Estimated Calories (`kcal`)
     - Macronutrients: Protein (`g`), Carbohydrates (`g`), and Fats (`g`)
  5. The UI automatically populates the Food Log form, allowing one-tap verification and saving.

---

## 📝 3. Natural Language Nutrition Estimator

Type free-form meal descriptions into the Food Log:
- **Example Input**: `"2 scrambled eggs with 2 slices of whole wheat toast and half an avocado"`
- **Endpoint**: `POST /api/food-estimate` (Rate-limited: 20 req/min)
- **Response**: The LLM parses individual food items, aggregates weights, and returns structured nutritional totals.

---

## 🗓️ 4. Adaptive Workout & Meal Planners

### AI Workout Planner (`/activity-planner`)
Generates tailored 3, 5, or 7-day workout splits based on:
- **Training Focus**: Fat Loss, Strength & Hypertrophy, Endurance, Balanced, or Mobility.
- **Equipment Access**: Full Gym, Home Dumbbells, or Bodyweight-Only.
- **Fitness Level**: Beginner, Intermediate, or Advanced.

### AI Meal Planner (`/meal-planner`)
Constructs structured multi-day dietary plans matching caloric targets and dietary restrictions (Vegetarian, Vegan, Keto, High-Protein) with **1-Click Add to Log** functionality.
