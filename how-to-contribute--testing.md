# Testing

Use Node tests for state/storage contracts and Playwright for real browser events, rendering and focus. These are complementary layers, not a full accessibility audit or physical-device certification.

## Commands

Run from the repository root:

```sh
npm test
npm run check
npm ci
npx playwright install chromium firefox webkit
npm run test:e2e
```

Node tests and syntax checks do not need package installation. On Linux, use `npx playwright install --with-deps chromium firefox webkit` when system libraries are needed (`package.json`, `.github/workflows/e2e.yml`).

Targeted investigation:

```sh
npm run test:e2e -- --project=chromium
npm run test:e2e -- tests/e2e/location.spec.js
npm run test:e2e:ui
npx playwright show-report
```

## Coverage and boundaries

`tests/model.test.js`, `tests/controller.test.js` and `tests/storage.test.js` use Node's built-in runner with injected callbacks and memory storage. They cover immutable operations, no-op saves, routing, atomic drafts, stale blur events, legacy records, invalid payloads and storage failures.

`tests/e2e/todos.spec.js`, `tests/e2e/location.spec.js`, `tests/e2e/storage.spec.js` and `tests/e2e/layout.spec.js` exercise creation, editing, filters, global actions, persistence, literal text, keyboard/focus and 320px/1280px layouts. Each test gets isolated browser storage. The automatic fixture rejects page errors, console errors, failed requests, HTTP responses of 400 or higher, and dialogs (`tests/e2e/fixtures.js`).

`playwright.config.js` runs Chromium, Firefox and WebKit engine projects, not branded browser builds or real mobile devices. The sequential Tab-navigation case intentionally skips macOS WebKit because host Full Keyboard Access changes tab order; Linux CI runs it. Other WebKit keyboard cases remain enabled (`tests/e2e/todos.spec.js`).

The explicit `node --check` list omits `tests/e2e/location.spec.js`; Playwright still discovers and runs it. This command is not linting or type checking (`package.json`).

## Results and investigation

Validation for this documentation pass: **60 Node tests passed**, syntax checks passed, and **89 Playwright project tests passed with one intentional macOS WebKit skip**, out of 90, in **21.0 seconds**.

Failures retain HTML reports, traces, screenshots and videos. Inspect with `npx playwright show-trace <path-to-trace.zip>`. CI uploads failure artifacts for 14 days (`playwright.config.js`, `.github/workflows/e2e.yml`).

The optional `npm run test:browser` requires external `agent-browser` tooling and uses synthetic keyboard events plus iframe layout checks; it was **not run** in this validation (`scripts/browser-test.js`, `tests/browser-checks.js`). See [Tooling](how-to-contribute--tooling), [Editing](features--editing) and [Debugging](how-to-contribute--debugging).
