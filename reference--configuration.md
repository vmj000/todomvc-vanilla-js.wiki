# Configuration

Configuration lives in Node tooling and fixed browser constants; there is no application environment file or runtime secret injection mechanism. The browser reads static modules and origin-local storage (`js/app.js`, `js/storage.js`, `package.json`).

## Environment variables

| Variable | Meaning |
| --- | --- |
| `PORT` | Development server port; defaults to 3000 when unset or empty |
| `CI` | Any nonempty value enables Playwright CI behavior |
| `FACTORY_DESKTOP_CDP_PORT` | One of two nonempty values required for optional desktop attachment |
| `AGENT_BROWSER_CDP` | Other required value; passed as the optional harness's CDP endpoint |
| `AGENT_BROWSER_SESSION` | Optional harness session name; otherwise generated from the process ID |

`scripts/serve.js` converts `PORT` with `Number()` and requires an integer from **0 through 65535**. Zero requests an ephemeral port. The host is fixed to **127.0.0.1**, not configurable.

`scripts/browser-test.js` attaches to the desktop only when both CDP-related values are truthy. It passes `AGENT_BROWSER_CDP` to the CLI; `FACTORY_DESKTOP_CDP_PORT` is a mode gate, not the endpoint used by this script. The default session name is `todomvc-test-<pid>`. The harness always starts its own server with port 0.

## Playwright defaults

`playwright.config.js` fixes base URL and server port to **http://127.0.0.1:4173**, with server reuse disabled and a 15-second startup timeout. It runs fully parallel, with zero retries, a 30-second test timeout and a 5-second assertion timeout.

Local workers: **3**. With truthy `CI`: **2**, and focused-only tests are forbidden. Even a string such as `CI=false` is truthy; it is not parsed as a boolean.

Shared settings declare a 1280×800 viewport and reduced motion; projects apply Desktop Chrome, Desktop Firefox and Desktop Safari device descriptors for Chromium, Firefox and WebKit engines. Individual layout tests set 320px and 1280px viewports (`tests/e2e/layout.spec.js`). Failure traces/videos are retained and screenshots are failure-only.

## Browser constants

The storage key and numeric envelope version are fixed in `js/storage.js`. Hash mapping is fixed in `js/model.js`: `#/active`, `#/completed`, otherwise All. DOM selectors in `js/app.js` and `js/view.js` depend on the markup in `index.html`; they are not user settings.

For commands, see [Tooling](how-to-contribute--tooling). For stored fields and compatibility, see [Data models](reference--data-models).
