# 📊 Health Analytics, Tracking & Performance Engine

FitTrack AI is equipped with a high-performance analytics core designed to calculate caloric balances, macro distributions, daily streaks, and multi-week trends with sub-millisecond efficiency.

---

## ⚡ 1. High-Performance $O(N)$ Daily Totals Engine (`dailyTotals.ts`)

At the core of the client analytics dashboard is a pure TypeScript aggregation engine located at `client/src/utils/dailyTotals.ts`.

### Engineering Challenges Solved
- **Eliminating Quadratic Re-renders**: Traditional dashboard architectures re-filter arrays of meals, water logs, and workout sets across multiple components, causing $O(M \times N)$ performance bottlenecks.
- **Single-Pass Aggregation**: `calculateDailyTotals` processes food logs, activity logs, and water intake records in a single linear pass ($O(N)$ time complexity).
- **Zero-Allocation Computations**: Avoids intermediate array allocations, keeping memory usage constant and animation framerates at 60 fps.

### Calculated Metrics
- **Net Caloric Balance**: $\text{Calories In} - \text{Calories Burned}$
- **Macronutrient Totals**: Total Protein (g), Carbohydrates (g), and Fat (g)
- **Macro Split Percentages**: Ratio of calories derived from protein (4 kcal/g), carbs (4 kcal/g), and fat (9 kcal/g)
- **Consecutive Logging Streaks**: Scans daily active logging milestones to derive current streaks and longest streaks with confetti celebrations on milestones.

---

## 🌙 2. Live Midnight Rollover (`useToday` Hook)

Tracking daily calories and streaks across midnight boundaries can cause stale metrics if a browser tab remains open.

### How the `useToday` Hook Works
1. Computes the exact millisecond delta between current time and next local midnight:
   $$\Delta t = \text{Next Midnight} - \text{Current Time}$$
2. Sets an internal timer using `setTimeout(..., \Delta t + 50)`.
3. At local midnight, automatically updates the active date state, resetting daily calorie rings, water counters, and streak counters without requiring a page reload.
4. Listens to the browser's `visibilitychange` event; when a user unlocks their phone or focuses a tab that has been suspended overnight, it immediately verifies and synchronizes the active calendar day.

---

## ⚖️ 3. Timezone-Safe Weight Tracking (`/api/weightlogs`)

Weight logs are recorded with strict timezone awareness to prevent date drift across international timezones:

- **Local Day Derivation**: Derives `localDay` (`YYYY-MM-DD`) using the validated `X-Timezone` header or explicit client body payload.
- **Compound Unique Index**: Enforces `{ user: 1, localDay: 1 }` with a `partialFilterExpression` on non-null `localDay` values to safeguard legacy databases.
- **Automated Backfill**: Includes an operational migration utility (`server/scripts/backfill-weightlog-localday.js`) that backfills historical weight records with timezone-correct local day representations.
- **Event-Time Last-Writer-Wins**: Same-day weigh-in updates evaluate event timestamps; older incoming entries are stale-ignored with `200 OK` and `X-Conflict: stale-ignored`, preserving database integrity.

---

## 📡 4. Real-Time Server-Sent Events (SSE) Synchronization (`/api/events`)

FitTrack AI provides a persistent Server-Sent Events stream for zero-reload multi-tab synchronization:

```mermaid
sequenceDiagram
    participant BrowserA as Browser Tab A
    participant Server as Express Server
    participant BrowserB as Browser Tab B

    BrowserA->>Server: POST /api/events/ticket (JWT Bearer)
    Server-->>BrowserA: Return Single-Use Ticket (UUID)
    BrowserA->>Server: GET /api/events?ticket=<UUID>
    Server-->>BrowserA: HTTP 200 text/event-stream (Connected)

    Note over BrowserB: User logs weight / meal in Tab B
    BrowserB->>Server: POST /api/weightlogs
    Server->>Server: Persist Record & Evaluate Conflicts
    Server-->>BrowserA: event: change { kind: 'weight', action: 'create', ... }
    Note over BrowserA: Tab A updates weight chart instantly!
```

### Ticket-Based Authentication
Standard browser `EventSource` APIs do not support setting custom `Authorization: Bearer <token>` headers. FitTrack AI solves this securely:
1. Client requests a short-lived, single-use ticket via `POST /api/events/ticket`.
2. Connects to `GET /api/events?ticket=<TICKET>`.
3. Server validates the ticket, binds the connection to the user's ID, and deletes the ticket immediately to prevent replay.

---

## 📈 5. Weekly Insights Strip & Goal Reference Lines

The analytics view features an interactive weekly trends strip:
- **4 Actionable Tiles**:
  1. Average Calories In per active day
  2. Average Calories Burned per active day
  3. Days on Target ($x/7$ days meeting calorie targets)
  4. Average Protein intake per active day
- **Trend Indicators**: Week-over-week comparative indicators (▲/▼ %) guarded against erratic divide-by-zero errors ($\ge 3$ active days required).
- **Recharts Integration**: Custom `ReferenceLine` markers indicating calorie and macronutrient goals, with dynamic `Cell` styling that turns rose (`#f43f5e`) when exceeding daily caloric ceilings.

---

## 🎯 6. Macro & Hydration Target Customization

Users can customize their nutritional goals directly from their Profile or Dashboard:
- **Custom Gram Targets**: Explicit inputs for Daily Protein Goal (g), Daily Carbohydrates Goal (g), and Daily Fat Goal (g).
- **Intelligent Auto-Derivation**: When left blank, targets automatically derive a balanced 30% Protein / 40% Carbohydrate / 30% Fat split anchored to the user's maintenance or deficit calorie target.
- **Custom Hydration Target**: Configurable Daily Water Goal (defaults to 2,500 ml).

---

## 📅 7. Interactive 90-Day Calendar Heatmap (`CalendarHeatmap`)

Inspired by contribution graphs, both the **Food Log** and **Activity Log** feature an interactive 90-day heatmap:
- **4-Level Color Scales**: Dynamic emerald intensity scaling corresponding to daily calories consumed or burned.
- **Streak Detection**: Displays current logging streak and all-time maximum streak.
- **Interactive Inspection**: Clicking any cell filters the page to display that specific date's nutritional or workout breakdown.

---

## 📄 8. Data Export Engines (PDF, CSV & PNG)

- **Comprehensive PDF Report**: Generates a branded, multi-page fitness report incorporating user metrics, streak history, daily nutrition tables, and workout records using `jsPDF` (with patched DOMPurify) and `jspdf-autotable`.
- **Raw CSV Spreadsheets**: Exports complete comma-separated food and exercise histories for analysis in Excel or Google Sheets.
- **Canvas Progress Cards**: One-click generation of shareable milestone cards rendered client-side via `html2canvas`.
