<div align="center">

```text
 _   _       _     _ _   _____ _
| | | | __ _| |__ (_) |_|  ___| | _____      __
| |_| |/ _` | '_ \| | __| |_  | |/ / _ \    / /
|  _  | (_| | |_) | | |_ ___) |   <  __/   / /
|_| |_|\__,_|_.__/|_|\__|____/|_|\_\___|  /_/
```

# HabitFlow

A focused, browser-based habit tracker for planning routines, logging progress, and understanding streaks without an account or backend.

[![Quality](https://github.com/vincenzo-afk/habit-tracker/actions/workflows/quality.yml/badge.svg)](https://github.com/vincenzo-afk/habit-tracker/actions/workflows/quality.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Live demo](https://img.shields.io/badge/demo-live-2383e2)](https://habit-tracker-pi-tawny.vercel.app)

[Live Demo](https://habit-tracker-pi-tawny.vercel.app) · [Documentation](README.md) · [Report a Bug](https://github.com/vincenzo-afk/habit-tracker/issues/new?template=bug_report.md) · [Request a Feature](https://github.com/vincenzo-afk/habit-tracker/issues/new?template=feature_request.md)

</div>

## Table of Contents

- [About the Project](#about-the-project)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [API Reference](#api-reference)
- [Project Structure](#project-structure)
- [Features and Roadmap](#features-and-roadmap)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [Security](#security)
- [License](#license)
- [Acknowledgments](#acknowledgments)
- [Footer](#footer)

---

## <a name="about-the-project"></a>About the Project

HabitFlow is a single-page habit tracker implemented with plain HTML, CSS, and browser JavaScript. It is designed for people who want a private, low-friction way to configure daily habits, record completion, build streaks, and review trends without creating an account or sending habit data to a server.

All application data is stored locally in the browser through `localStorage`. The app has no package manifest, runtime dependency, backend, database, authentication system, or build step. A static HTTP server is recommended for local development, while the three application files can be deployed to a static host as-is.

### Key features

- Configure **yes/no**, **quantified**, and **timed** habits.
- Assign a habit to an hour of the day and display it on the 24-hour timeline.
- Log yes/no completion, increment quantified progress, or run a timed countdown.
- Add a note to the current day’s habit log.
- Calculate current and longest streaks per habit.
- Use two monthly freeze tokens to protect the previous day for all configured habits.
- Review weekly completion percentages, a three-month heatmap, and per-habit streak breakdowns.
- Unlock achievement badges for milestones such as first habit, streak lengths, notes, timed completions, and a perfect day.
- Enable optional browser notifications for scheduled habit reminders.
- Use the responsive layout on desktop and mobile-sized screens.

### Architecture overview

```mermaid
flowchart LR
    A[index.html] --> B[Browser UI]
    C[style.css] --> B
    D[app.js] --> B
    B --> E[In-memory state]
    E --> F[(localStorage)]
    B --> G[Canvas API\nAnalytics]
    B --> H[Notifications API\nOptional reminders]
```

### Privacy and data ownership

HabitFlow keeps its application state in the current browser profile. Clearing site data, changing browsers, or using a different device can remove or hide the stored habits and logs. The app does not provide synchronization or export functionality in the current implementation, so users should treat browser storage as local application data rather than a backup.

---

## <a name="tech-stack"></a>Tech Stack

| Area | Implementation | Evidence in repository |
|---|---|---|
| Frontend | HTML5, CSS3, browser JavaScript | `index.html`, `style.css`, `app.js` |
| UI architecture | Single-page interface with five client-rendered views | `index.html`, navigation and render functions in `app.js` |
| Persistence | Browser `localStorage` | `save()` and `load()` in `app.js` |
| Analytics | Canvas 2D drawing and DOM heatmap | `renderWeeklyChart()`, `renderHeatmap()`, and `renderPerHabitChart()` |
| Reminders | Browser Notifications API and scheduled timeouts | `requestNotifications()` and `scheduleReminders()` |
| Typography | Inter from Google Fonts | External stylesheet link in `index.html` |
| Automation | GitHub Actions on Node.js 20 | `.github/workflows/quality.yml` |
| Backend and database | None | No server, database, or backend configuration is present |

---

## <a name="getting-started"></a>Getting Started

### Prerequisites

You need a modern browser with JavaScript enabled. A local static HTTP server is recommended for development. Python 3 can provide one with the command shown below. Node.js 20 or newer is needed only to run the repository’s JavaScript syntax check locally; it is not required to use the app in a browser.

### Installation

Clone the repository and move into its directory:

```bash
git clone https://github.com/vincenzo-afk/habit-tracker.git
cd habit-tracker
```

Start a local static server with Python 3:

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000) in a browser. There is no `npm install`, package manager, or build command because the application has no runtime dependencies or bundler configuration.

### Configuration

HabitFlow does not require environment variables or configuration files. On first use, it initializes default state in `localStorage` and creates an empty habit list.

The application uses these browser-storage keys:

| Key | Stored value |
|---|---|
| `hf_habits` | Habit definitions, including name, type, target or duration, time slot, color, and reminder preference |
| `hf_logs` | Date-keyed daily logs for completion, quantities, timers, notes, and freezes |
| `hf_streaks` | Per-habit current and longest streak values |
| `hf_achievements` | Achievement identifiers and unlock timestamps |
| `hf_settings` | Notification preference, freeze-token state, and monthly reset metadata |

Notifications are optional. Use **Enable Reminders** in the sidebar and grant permission when the browser asks. A habit must also have a selected time slot and its reminder toggle enabled before a scheduled reminder can be created.

### Production deployment

The repository contains no build or deployment configuration. Deploy the repository root as a static site and serve `index.html` as the entry document. The repository’s configured homepage is the [HabitFlow Vercel deployment](https://habit-tracker-pi-tawny.vercel.app).

---

## <a name="usage"></a>Usage

### Create a habit

1. Open **Habits** from the sidebar.
2. Select **+ New Habit**.
3. Enter a name and optional emoji, then choose an hour or **Anytime**.
4. Select **Yes/No**, **Quantified**, or **Timed**.
5. For quantified habits, provide a target and unit. For timed habits, provide a duration in minutes.
6. Optionally enable the reminder and choose a color tag.
7. Select **Save Habit**.

### Log daily progress

The **Dashboard** lists today’s habits. Use **Mark Done** for a yes/no habit, the plus and minus controls for a quantified habit, or **Start** for a timed habit. Select the note button on a habit row to save a note for the current date.

The **24h Timeline** groups scheduled habits by hour. Yes/no habits can be completed from the timeline; quantified habits link back to the dashboard for precise logging, and timed habits open the timer dialog.

### Review trends and achievements

Open **Analytics** to switch between weekly completion bars, a monthly heatmap covering the current and previous two months, and a per-habit current-versus-best streak view. Open **Achievements** to see the milestone grid and unlock dates.

### Freeze a missed day

Select the freeze-token count in the sidebar to use one token. The current implementation marks the previous day as frozen for every configured habit, decreases the remaining monthly count, and recalculates streaks. Two tokens are restored when the app detects a new local calendar month.

---

## <a name="api-reference"></a>API Reference

HabitFlow does not expose HTTP endpoints or a server-side API. Its integration surface consists of browser APIs used by the client.

| Browser API | Usage | Required |
|---|---|---|
| `localStorage` | Persists habits, logs, streaks, achievements, and settings | Yes |
| Canvas 2D context | Renders weekly and per-habit charts | Yes for analytics charts |
| Notifications API | Displays optional reminder and timer-completion notifications | No |
| `setInterval` and `setTimeout` | Drives the live clock, countdown timer, and reminder scheduling | Yes for related features |

The application does not authenticate users, issue tokens, apply rate limits, or transmit habit data to a backend.

---

## <a name="project-structure"></a>Project Structure

```text
habit-tracker/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   ├── pull_request_template.md
│   └── workflows/
│       └── quality.yml
├── app.js                  # State, rendering, persistence, timers, reminders, and events
├── index.html              # Single-page markup, navigation, forms, charts, and modals
├── style.css               # Theme, layout, responsive rules, forms, cards, and dialogs
├── CODE_OF_CONDUCT.md      # Contributor Covenant v2.1 policy
├── CONTRIBUTING.md         # Local development and pull-request guidance
├── LICENSE                 # MIT License
├── README.md               # Project documentation
└── SECURITY.md             # Vulnerability-reporting guidance
```

---

## <a name="features-and-roadmap"></a>Features and Roadmap

### Implemented

- [x] Single-page dashboard with live clock and daily completion summary.
- [x] Hour-by-hour timeline from `00:00` through `23:00`.
- [x] Habit creation, editing, deletion, colors, emoji icons, and time slots.
- [x] Yes/no, quantified, and timed habit types.
- [x] Local persistence through five `localStorage` keys.
- [x] Streak calculation with monthly freeze tokens.
- [x] Weekly, monthly, and per-habit analytics views.
- [x] Achievement definitions and unlock tracking.
- [x] Optional browser reminders.
- [x] Responsive desktop and mobile layout.

### Roadmap and limitations

The repository does not currently define a formal public roadmap or changelog. The current implementation is intentionally local-only: it has no accounts, cross-device synchronization, server backup, data export, automated browser test suite, or offline service worker. Potential future work should be proposed through a [feature request](https://github.com/vincenzo-afk/habit-tracker/issues/new?template=feature_request.md) and should document its effect on local data and privacy.

For the change history, see the repository’s [commit history](https://github.com/vincenzo-afk/habit-tracker/commits/main).

---

## <a name="testing"></a>Testing

The project has no automated browser or unit-test suite. The GitHub Actions workflow performs the checks that are currently supported by the repository:

```bash
node --check app.js
git diff --check
```

Run the same checks locally from the repository root:

```bash
node --check app.js
git diff --check
```

For behavior changes, manually verify the affected flow in a current browser, including both desktop-sized and mobile-sized layouts when responsive behavior is involved. Changes involving timers, notifications, streaks, analytics, or `localStorage` should be tested with fresh data and with existing stored data when possible.

---

## <a name="deployment"></a>Deployment

HabitFlow is a static site. A deployment only needs to publish the repository root so that `index.html`, `style.css`, and `app.js` remain at the same relative paths. No build, server process, database, environment variable, or secret is required by the application.

The repository currently advertises this hosted instance as its homepage: [habit-tracker-pi-tawny.vercel.app](https://habit-tracker-pi-tawny.vercel.app). If deploying elsewhere, configure the host to serve `index.html` as the root document and preserve the external Google Fonts request or replace it with an equivalent local font strategy.

---

## <a name="contributing"></a>Contributing

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request. Contributions should preserve the dependency-free static architecture, include appropriate manual verification, and document any change to browser requirements or `localStorage` behavior.

Use the repository templates for [bug reports](.github/ISSUE_TEMPLATE/bug_report.md) and [feature requests](.github/ISSUE_TEMPLATE/feature_request.md). The project’s community expectations are defined in the [Code of Conduct](CODE_OF_CONDUCT.md).

---

## <a name="security"></a>Security

Read [SECURITY.md](SECURITY.md) for the private vulnerability-reporting process and the project’s current security considerations. Never include browser-storage exports, credentials, private habit notes, or other sensitive data in public issues or pull requests.

---

## <a name="license"></a>License

HabitFlow is distributed under the [MIT License](LICENSE). The repository’s license notice identifies **BHARANI KUMAR S** as the copyright holder for 2026.

---

## <a name="acknowledgments"></a>Acknowledgments

HabitFlow uses the browser platform rather than a runtime dependency stack. The project specifically relies on the HTML, CSS, JavaScript, Canvas 2D, `localStorage`, and Notifications APIs provided by modern browsers, plus the Inter typeface loaded from [Google Fonts](https://fonts.google.com/specimen/Inter).

The repository owner and current maintainer is [vincenzo-afk](https://github.com/vincenzo-afk). Contributions are welcome through GitHub pull requests.

---

## <a name="footer"></a>Footer

[Back to top](#habitflow)

- [GitHub repository](https://github.com/vincenzo-afk/habit-tracker)
- [Live demo](https://habit-tracker-pi-tawny.vercel.app)
- [Report a bug](https://github.com/vincenzo-afk/habit-tracker/issues/new?template=bug_report.md)
- [Request a feature](https://github.com/vincenzo-afk/habit-tracker/issues/new?template=feature_request.md)

Built with ♥ by [vincenzo-afk](https://github.com/vincenzo-afk).

## References

[1]: https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage "MDN: Window.localStorage"
[2]: https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API "MDN: Canvas API"
[3]: https://developer.mozilla.org/en-US/docs/Web/API/Notifications_API "MDN: Notifications API"
[4]: https://docs.github.com/en/actions "GitHub Actions documentation"

The browser API descriptions in this README correspond to the platform interfaces used by `app.js` and are documented by MDN [1] [2] [3]. The repository quality workflow follows the GitHub Actions model [4].
