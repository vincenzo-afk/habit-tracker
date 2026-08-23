# Security Policy

## Supported versions

HabitFlow is currently maintained from the `main` branch and does not publish versioned releases. Security fixes, when accepted, are applied to the current `main` branch.

## Reporting a vulnerability

Please do not disclose a suspected vulnerability in a public issue. Report it privately to the repository owner through the [vincenzo-afk GitHub profile](https://github.com/vincenzo-afk) or through GitHub’s private security reporting feature if it is enabled for this repository.

Include a clear description of the issue, reproduction steps, affected files or browser behavior, and any suggested mitigation. Do not include passwords, access tokens, personal habit data, or other sensitive information in the report.

## Security considerations

HabitFlow stores habit data in the browser’s `localStorage` and can request the browser’s Web Notifications API. The application does not include a server-side database or authentication layer. Treat the browser profile and any device running the application as trusted storage, and avoid using the app on shared devices for sensitive notes.
