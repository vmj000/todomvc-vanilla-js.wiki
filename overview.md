# Vanilla TodoMVC

Vanilla TodoMVC is a browser-only task list with an accessible table and optional task locations. It uses plain HTML, CSS and JavaScript, with no build step, backend or runtime package dependencies (`index.html`, `package.json`, `README.md`).

## Capabilities

Create tasks, complete or delete them, edit task and location together, and filter by completion. Locations are free-text notes, not geolocation or map coordinates. Bulk actions operate on all tasks, including tasks hidden by a filter (`js/model.js`, `js/controller.js`).

Tasks persist in this browser's `localStorage`. The app can keep working in memory when saving fails, but it has no account, cross-device sync or cross-tab conflict resolution (`js/storage.js`, `js/app.js`, `README.md`).

## Start here

- [Getting started](overview--getting-started): run the app and its checks.
- [Architecture](overview--architecture): how the five JavaScript modules connect.
- [Features](features): task management, editing, persistence and accessibility.
- [Contributing](how-to-contribute): change and validate the code.
- [Reference](reference): settings, data shapes and dependencies.
- [Deployment](deployment): the static GitHub Pages pipeline.
- [By the numbers](by-the-numbers) and [Lore](lore): size and history.

## Repository map

| Path | Purpose |
| --- | --- |
| `index.html`, `styles.css` | Page, row template, accessible controls and responsive table |
| `js/` | Browser wiring, controller, immutable model, storage and DOM view |
| `scripts/` | Local HTTP server and optional browser regression runner |
| `tests/`, `tests/e2e/` | Node logic tests, browser checks and Playwright tests |
| `.github/workflows/` | Separate E2E and GitHub Pages workflows |
| `docs/deployment.md` | Existing Pages setup guide |

## Snapshot scope

This wiki describes the checked-out `feat/my-todos-heading` branch at `8978c72`, including the visible **MY-TODOS** heading in `index.html`. The document title remains `todos · Vanilla JavaScript`. The live site follows `main`, so a feature-branch change is not necessarily deployed (`README.md`, `.github/workflows/deploy.yml`).
