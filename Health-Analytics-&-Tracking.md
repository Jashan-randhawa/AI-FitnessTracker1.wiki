# 📊 Health Analytics & Tracking

FitTrack AI provides a real-time health dashboard that converts raw calorie numbers into actionable visual feedback.

---

## 🎯 Dynamic Goal Rings

The top of the dashboard showcases three interactive SVG goal rings that scale smoothly on both mobile viewports and wide desktop displays:

1. **Calories In (Emerald Ring)**: Tracks calories consumed against your daily caloric target.
2. **Calories Out (Orange Ring)**: Tracks active calories burned from logged workouts and cardio.
3. **Active Minutes (Blue Ring)**: Tracks physical activity duration against your daily goal (e.g. 45 mins).

$$	ext{Net Calories} = 	ext{Calories Consumed} - 	ext{Calories Burned}$$

---

## 🔥 Activity Streak Engine

Consistency is the foundation of fitness. FitTrack AI features an automated streak calculator:
- Inspects consecutive daily activity logs.
- When you log an activity today after yesterday's log, your streak count increments.
- Milestone achievements (e.g. 7-day, 14-day, 30-day streaks) trigger full-screen **Framer Motion confetti animations**.

---

## 💧 Interactive Hydration Tracker

Proper hydration is essential for metabolic health and athletic recovery:
- **Visual Bottle Fill**: Dynamic SVG hydration graphic that fills with water as you log intake.
- **Quick-Add Presets**:
  - `+150ml` (Small cup)
  - `+250ml` (Standard glass)
  - `+350ml` (Mug / Small bottle)
  - `+500ml` (Full shaker bottle)
- **Custom Volume Input**: Log precise water volumes in milliliters.

---

## ⚖️ Automated BMI & Body Metrics

- **Instant Calculation**: Computes your Body Mass Index:
  $$	ext{BMI} = rac{	ext{Weight (kg)}}{[	ext{Height (m)}]^2}$$
- **Visual Categorization**: Underweight ($<18.5$), Normal ($18.5 - 24.9$), Overweight ($25.0 - 29.9$), or Obese ($ge 30.0$).
- **PDF Health Summary Export**: Download a formatted PDF report of your historical metrics, weight logs, and nutrition breakdown directly from the Profile page.
