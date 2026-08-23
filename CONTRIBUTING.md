# Contributing to HabitFlow

Thank you for considering a contribution to HabitFlow. The project is a framework-free static web application, so contributions should remain easy to run in a modern browser without a build step or external service.

## Development setup

1. Fork the repository and clone your fork.
2. Open the project directory in your editor.
3. Serve the repository with any local static HTTP server. For example, with Python 3:

   ```bash
   python3 -m http.server 8000
   ```

4. Open `http://localhost:8000` in a browser and test the relevant user flows.

Opening `index.html` directly may work for basic use, but an HTTP server is recommended for consistent browser behavior.

## Making changes

Keep the application dependency-free and preserve the existing separation of concerns: markup belongs in `index.html`, presentation belongs in `style.css`, and application behavior belongs in `app.js`. Avoid adding frameworks, bundlers, or third-party runtime dependencies unless the change clearly requires them and the documentation is updated accordingly.

Use focused branches with descriptive names such as `fix/timer-reset` or `docs/setup-guide`. Keep changes small enough to review and explain the user-facing impact in the pull request description.

## Validation

Before opening a pull request, verify the changed behavior in a current desktop and mobile-sized browser viewport. Exercise the affected flows, including persistence in `localStorage` when relevant. Run the JavaScript syntax check from the repository root:

```bash
node --check app.js
```

If the change affects notifications, timers, analytics, or streak calculations, test both the normal path and at least one boundary case.

## Pull requests

Pull requests should describe the problem, the solution, and the manual verification performed. Include screenshots or a short recording for visual changes. Mention any data-model or `localStorage` compatibility considerations, accessibility impact, browser API requirements, and breaking changes.

Please do not include personal data, browser storage exports, credentials, or generated build artifacts in a pull request.

## Commit messages

Use concise, imperative commit messages. Conventional Commits are recommended, for example:

```text
fix: preserve timed habit progress after pause
docs: clarify local development setup
feat: add weekly completion summary
```

## Code review

Reviewers will focus on correctness, clear browser behavior, accessibility, responsive layout, maintainability, and whether documentation remains consistent with the implementation.
