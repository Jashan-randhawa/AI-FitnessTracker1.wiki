# 📊 Health Analytics & Tracking

FitTrack AI provides a high-performance, real-time health dashboard that converts raw calorie numbers, weight measurements, and activity records into actionable visual feedback.

---

## ⚡ 1. High-Performance $O(N)$ Daily Totals Engine (`dailyTotals.ts`)

To support fast load times as logs scale, FitTrack AI features a pure TypeScript daily aggregation engine:
- **Single-Pass Aggregation (`buildDailyTotals`)**: Traverses `allFoodLogs`, `allActivityLogs`, and `allWaterLogs` once in linear $O(N)$ time, producing a `Map<string, DayTotals>` keyed by date string.
- **Precomputed Daily Metrics**: Each date entry caches total calories, protein, carbs, fat, meal counts, burned calories (normalizing `calories ?? caloriesBurned ?? 0`), active minutes, water intake, and active logging flags (`hasFood`, `hasActivity`).
- **Linear Streak Calculation (`calcStreakFromMap`)**: Walks backwards day-by-day up to 365 days from today (or yesterday if today has no logs yet) in $O(D)$ time without re-scanning arrays or repeating string parses.
- **Lookup-Based Weekly Trends**: 7-day chart windows are populated with instantaneous map lookups (`daily.get(date)`), eliminating nested quadratic array scans.

---

## 🌙 2. Live Midnight Rollover (`useToday` Hook)

A common challenge in single-page health applications is keeping metrics accurate when a browser tab remains open across local midnight:
- **Self-Arming Midnight Timer**: Computes milliseconds until the next local midnight (`24:00:00`) and arms a precise `setTimeout`. Upon triggering, state updates to the new `toDateString()` and immediately rearms for the following night.
- **Visibility Detection (`visibilitychange`)**: Laptops in sleep mode or suspended background browser tabs can cause timers to drift or pause. The hook listens to `visibilitychange` and verifies whether the current date has advanced every time the user brings the tab back to focus.
- **Component Synchronization**: The dynamic `today` value propagates to today's summary cards, meal filters, water intake tracker, streak calculators, and weekly chart windows without requiring a manual page refresh.

---

## ⚖️ 3. Timezone-Safe Weight Tracking (`/api/weightlogs`)

FitTrack AI provides precision weight tracking designed to remain consistent across timezone transitions:
- **Timezone-Safe `localDay` Derivation**: Computes user-local day string (`YYYY-MM-DD`) derived from the client's validated timezone header and timestamp, eliminating off-by-one errors across UTC midnight.
- **Partial Filter Unique Index**: Enforces a compound unique index on `{ user: 1, localDay: 1 }` with `partialFilterExpression: { localDay: { $type: 'string' } }`, allowing legacy records to coexist without breaking server startup or migrations.
- **Historical Backfill Utility (`backfill-weightlog-localday.js`)**: An automated migration script that populates `localDay` for legacy records, creates pre-migration safety backups, deduplicates same-day entries, and supports safe `--dry-run` validation.
- **Granular Body Composition**: Supports weight (kg/lbs), body fat percentage, and contextual notes.

---

## 📡 4. Real-Time Server-Sent Events (SSE) Synchronization (`/api/events`)

To prevent stale state when multiple browser tabs or devices are active:
- **Ticket-Authorized Stream**: Authenticated users obtain a short-lived ticket via `POST /api/events/ticket` and establish a streaming connection to `GET /api/events?ticket=...`.
- **Reactive Cache Invalidation**: Server broadcasts mutations with specific payloads (e.g. `{ "kind": "weight" }`, `{ "kind": "water" }`).
- **Immediate State Synchronization**: Client state providers (`AppContext`, `Profile`, `Dashboard`) receive events and trigger targeted background re-fetches without manual page reloads.

---

## 📊 5. Server-Side Daily & Range Summary Aggregations (`/api/summary`)

- **Daily Summary (`GET /api/summary/day?date=YYYY-MM-DD`)**: Aggregates today's total calories in, calories burned, net calories, water volume, and protein/carb/fat totals against user goals in a single server pass.
- **Range Summary (`GET /api/summary/range?startDate=&endDate=`)**: Computes multi-day analytics, average daily balances, and trends for charts and progress reporting.

---

## 🎯 6. Dynamic Goal Rings & Balance Meters

The top of the dashboard showcases three interactive SVG goal rings that scale smoothly across mobile viewports and wide desktop displays:

1. **Calories In (Emerald Ring)**: Tracks calories consumed against your daily caloric target.
2. **Calories Out (Orange Ring)**: Tracks active calories burned from logged workouts and cardio.
3. **Active Minutes (Blue Ring)**: Tracks physical activity duration against your daily goal (e.g. 45 mins).

$$\text{Net Calories} = \text{Calories Consumed} - \text{Calories Burned}$$

---

## 📈 7. Weekly Insights Strip & Goal Reference Lines

Above the weekly trends chart, the dashboard provides a 4-tile summary strip computed across the last 7 days of the `daily` totals map:
- **Average Calories In / Logged Day**: Averages intake only across days with logged meals so empty days do not drag down the average.
- **Average Calories Burned / Logged Day**: Active energy expenditure per workout day.
- **Days on Target (`x/7`)**: Tracks compliance (days where calories in $\le$ limit with at least 1 meal logged).
- **Average Protein / Logged Day**: Daily protein intake average for muscle maintenance.
- **Week-over-Week Trends (▲/▼ %)**: Compares the current 7-day window against the prior 7 days. Guarded with a $\ge 3$ logged days condition to prevent volatile or divide-by-zero percentages.
- **Recharts Reference Lines**:
  - **Calorie Tab**: Renders dashed reference lines at `calorieLimit` and `calorieBurnGoal`.
  - **Macro Tabs**: Renders target reference lines at `dailyproteingoal`, `dailycarbsgoal`, and `dailyfatgoal`.
  - **Dynamic Rose Exceed Alert**: Bars exceeding the daily calorie limit are highlighted in rose (`#f43f5e`) via dynamic Recharts `Cell` rendering.

---

## 🥩 8. Full-Stack Macro & Hydration Target Customization

Users can define exact targets in their profile or rely on automatic derivation:
- **Custom Goals**:
  - `dailyproteingoal` (g)
  - `dailycarbsgoal` (g)
  - `dailyfatgoal` (g)
  - `dailywatergoal` (ml)
- **Intelligent Fallback (`deriveGoals`)**: When left unset, targets are derived automatically from `dailycaloriesintake`:
  - **Protein**: 30% of total calories (4 kcal/g)
  - **Carbohydrates**: 40% of total calories (4 kcal/g)
  - **Fats**: 30% of total calories (9 kcal/g)
  - **Water**: 2500 ml daily default
- **Visual Progress Bars**: Dashboard macro cards display real-time progress bars with `"x / goal g"` format and percentage fills.

---

## 🏆 9. Gamified Achievements & Next-Badge Progress

- **Activity Streak Engine**: Tracks consecutive logging milestones and triggers celebratory full-screen **Framer Motion confetti animations**.
- **Next-Badge Progress Card**: Highlights the closest unearned milestone badge (e.g. "Week Warrior: 5/7 days") with an active progress bar and target indicator.
- **Dynamic Greeting**: Time-aware greeting adapted to local hours ("Good morning", "Good afternoon", "Good evening, {username}").
- **Tip Freshness (N5)**: 60-second ticker refreshes dashboard wellness tips immediately when the 30-minute throttle expires rather than waiting on an arbitrary page mount timer.

---

## 📅 10. Interactive Calendar Heatmap (`CalendarHeatmap`)

Embedded in both **Food Log** and **Activity Log**:
- **90-Day Visual Window**: Displays the past 12–13 weeks organized by day of the week (Mon–Sun).
- **4-Level Intensity Scale**:
  - `Level 0` (Empty): No activity or food logged for the day.
  - `Level 1` (Light): 1–499 kcal (Food) / 1–199 kcal (Activity).
  - `Level 2` (Medium): 500–1,199 kcal (Food) / 200–399 kcal (Activity).
  - `Level 3` (High): 1,200–1,999 kcal (Food) / 400–699 kcal (Activity).
  - `Level 4` (Maximum): $\ge 2,000$ kcal (Food) / $\ge 700$ kcal (Activity).
- **Streak Tracking**: Displays current and maximum continuous streaks.
- **Interactive Day Selection**: Clicking any square filters the active log table directly to that selected date.

---

## 💧 11. Interactive Hydration Tracker

- **Visual Bottle Fill**: Dynamic SVG hydration graphic that fills with water as you log intake.
- **Quick-Add Presets**: `+150ml`, `+250ml`, `+350ml`, `+500ml`.
- **Custom Volume & Target**: Log custom amounts in milliliters against your personalized `dailywatergoal`.

---

## ⚖️ 12. Automated BMI & Data Exports

- **Instant Calculation**:
  $$\text{BMI} = \frac{\text{Weight (kg)}}{[\text{Height (m)}]^2}$$
- **Data Exports (PDF, CSV & PNG)**:
  - **Formatted PDF Report**: Multi-page report with stats summary, profile metrics, food logs, and activity records via jsPDF and AutoTable.
  - **Raw CSV Spreadsheets**: Comma-separated history with timestamps and nutritional breakdown.
  - **Progress Card**: Canvas-rendered progress card for social sharing via html2canvas.
