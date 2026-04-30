## What We're Building

A **single-page Pure HTML/CSS/JS** habit tracker — no frameworks, no backend, no dependencies. Three files: `index.html`, `style.css`, `app.js`. All data lives in `localStorage`. [geeksforgeeks](https://www.geeksforgeeks.org/reactjs/build-a-habit-tracker-app-with-react-and-local-storage/)

## Pages & Views

- **Dashboard** — Today's date, live clock, overall completion %, streak fire badges, and a snapshot of the current hour's active habits
- **24-Hour Timeline** — Full scrollable 00:00–23:00 grid, each hour is a slot; habits assigned to slots show up there; current hour is highlighted with a live animated pulse; past hours are dimmed, future hours are faded
- **Habit Manager** — Add/edit/delete habits; choose type (quantified or timed), set daily target (e.g., 8 glasses), assign to a time slot, pick an emoji icon, add notes per entry
- **Analytics** — Weekly bar chart + monthly heatmap calendar built with pure Canvas API; completion % per habit, best streaks, average score [uxdesign](https://uxdesign.cc/micro-habits-ui-design-patterns-4b2b7c1b4f07)
- **Achievements Wall** — Badge grid unlocked by milestones (7-day streak, 30-day streak, first timed habit completed, etc.)

## Streak System

- 🔥 Daily streak counter, breaks on missed day
- Weekly and monthly streak views (separate counters)
- **Freeze tokens** — you get 2 per month; using one protects your streak for 1 missed day (like Duolingo)
- Streak history stored per habit individually

## Habit Types

- **Quantified** — has a numeric target (e.g., Water: 8 glasses); you tap `+1` to increment or type value directly; progress bar fills as you log
- **Timed** — has a built-in countdown timer; you set duration (e.g., 20 mins), hit Start, and it auto-marks complete when done; you can also manually override

## Notifications

- Uses the browser's **Web Notifications API** — you get a native OS notification at the start of each habit's assigned time slot
- A permission prompt appears on first load
- Each habit has a toggle to enable/disable its reminder

## Style (Notion-like Clean White)

- Pure white background `#ffffff`, soft gray borders `#e9e9e7`, black text `#37352f` — exactly Notion's palette [notion](https://www.notion.com/use-case/habit-tracker)
- Inter font (loaded from Google Fonts, zero JS dependency)
- Subtle box shadows, rounded-8px cards, no harsh colors
- Mobile-first responsive layout using CSS Grid + Flexbox
- One accent color: **soft blue** `#2383e2` for active states and CTAs

## Data Architecture in localStorage

```
habits[]         → id, name, emoji, type, target, unit, timeSlot, reminderOn
logs{}           → date → habitId → { value, note, timerUsed }
streaks{}        → habitId → { current, longest, freezesUsed, history[] }
achievements[]   → id, unlockedAt
settings{}       → freezeTokens, notificationsEnabled
```

## File Structure

```
habit-tracker/
├── index.html    ← all HTML structure + page sections
├── style.css     ← Notion-style design system
└── app.js        ← all logic: routing, localStorage, timer, notifications, charts
```

***
