# Dependencies

The application has **zero runtime package dependencies**. The only direct development dependency is **`@playwright/test` 1.65.0**; it supports reproducible browser testing rather than application execution (`package.json`).

## Locked package graph

`package-lock.json` uses lockfile version 3 and contains exactly three installed package entries, in addition to the root project:

| Package | Version | Relationship |
| --- | --- | --- |
| `@playwright/test` | 1.65.0 | Direct development dependency |
| `playwright` | 1.65.0 | Required by the test package |
| `playwright-core` | 1.65.0 | Required by Playwright |

All three entries are development-only and declare Apache-2.0 package licenses. These are lockfile facts, not a claim of dependency freshness or a vulnerability audit (`package-lock.json`).

Use `npm ci` to install the locked graph. Browser binaries are a separate installation:

```sh
npx playwright install chromium firefox webkit
```

Linux CI uses `npx playwright install --with-deps chromium firefox webkit` for system libraries as well (`.github/workflows/e2e.yml`). No global Playwright installation is needed.

## Node and browser platform APIs

The repository declares **Node.js >=22**; CI selects **24** (`package.json`, `.github/workflows/e2e.yml`). Serving uses Node HTTP, filesystem and URL modules; the optional browser runner additionally uses child-process and event APIs (`scripts/serve.js`, `scripts/browser-test.js`). Logic tests use Node's built-in test runner rather than another package (`tests/model.test.js`).

The app itself uses browser ES modules, DOM APIs, `localStorage` and `crypto.randomUUID()` (`index.html`, `js/app.js`, `js/storage.js`, `js/controller.js`). Running `npm start`, Node tests or syntax checks requires no package installation. There is no bundler or application build dependency.

## Optional and hosted tooling

`agent-browser` is an external, optional CLI invoked by `scripts/browser-test.js`; it is not declared in the npm graph and is not needed for Playwright. Its browser setup must be available separately. This suite was not run during the documentation validation.

GitHub-hosted actions are pinned separately in `.github/workflows/e2e.yml` and `.github/workflows/deploy.yml`; they are not npm runtime packages. Pages deployment copies static source assets without installing dependencies.

See [Getting started](overview--getting-started) for setup and [Testing](how-to-contribute--testing) for coverage and known skips.
