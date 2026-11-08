# Getting started

Use Node.js 22 or newer. Running the app needs no package installation; browser tests need the locked development dependency and browser binaries (`package.json`, `README.md`).

## Run

From the repository root:

```sh
npm start
```

Open **http://127.0.0.1:3000** and stop with Ctrl+C. `npm run dev` runs the same server. Change the port when needed:

```sh
PORT=3001 npm start
```

`scripts/serve.js` binds to `127.0.0.1` and serves only the app's seven allowlisted assets. There is no build command. Use HTTP rather than opening `index.html` through `file://`, which does not load browser modules reliably (`README.md`).

## Check logic and syntax

```sh
npm test
npm run check
```

The logic suite uses Node's built-in test runner. `check` runs `node --check` over an explicit file list; it is not a linter or type checker (`package.json`). See [Testing](how-to-contribute--testing).

## Run browser tests

```sh
npm ci
npx playwright install chromium firefox webkit
npm run test:e2e
```

On Linux, browser system libraries may require:

```sh
npx playwright install --with-deps chromium firefox webkit
```

The suite starts its own server at **http://127.0.0.1:4173** and refuses to reuse an existing server. Keep that port free. It runs Chromium, Firefox and WebKit with isolated browser contexts (`playwright.config.js`).

To run one engine:

```sh
npm run test:e2e -- --project=chromium
```

The optional `npm run test:browser` path requires the external `agent-browser` CLI and its browser setup. It is not needed for Playwright (`scripts/browser-test.js`).

## Try a workflow

Add a task and optional location. Complete it, switch filters, then edit both fields using Enter to save or Escape to cancel. Reload to confirm persistence. Tasks stay on the current browser origin; changing the port gives a different local storage area (`js/app.js`, `js/controller.js`, `js/storage.js`).

For failures, use [Debugging](how-to-contribute--debugging). For hosted setup, use [Deployment](deployment).
