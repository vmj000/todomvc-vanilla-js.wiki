# Tooling

The toolchain is intentionally small: Node core serves the app and runs logic tests, while one development dependency supplies Playwright. No bundler, linter, formatter or type checker is configured (`package.json`).

## Command map

Run these from the repository root:

| Command | Actual purpose |
| --- | --- |
| `npm start` / `npm run dev` | Run the same loopback static server |
| `npm test` | Run Node's built-in runner over the top-level logic-test files |
| `npm run check` | Run `node --check` against an explicit file list |
| `npm run test:e2e` | Run all configured Playwright projects |
| `npm run test:e2e:ui` | Open Playwright's interactive test UI |
| `npm run test:browser` | Run the optional external agent-browser harness |

These mappings come from `package.json`. The syntax list does not include `tests/e2e/location.spec.js`; Playwright's test discovery does include it. Adding a source file does not automatically extend the syntax list.

## Local server

`scripts/serve.js` uses only Node HTTP, filesystem and URL APIs. It binds to `127.0.0.1`, defaults to port 3000, and prints its actual URL. `PORT=0 npm start` requests an operating-system-assigned port. Only seven known application files are served; adding a runtime module requires updating that allowlist.

No package installation is needed for serving or Node tests. Browser tests require `npm ci` and the Playwright browser installation described in [Testing](how-to-contribute--testing).

## Playwright

`playwright.config.js` owns port 4173, uses no server reuse, runs fully parallel tests with zero retries and retains failure diagnostics. CI uses two workers; local runs use three. HTML reports do not open automatically. Generated dependency and report directories are ignored by `.gitignore`.

## Optional agent-browser harness

`scripts/browser-test.js` starts its own server with port 0, invokes the external `agent-browser` CLI and evaluates `tests/browser-checks.js`. It checks DOM behavior, persistence, warnings and iframe layouts, including synthetic Enter/Escape events rather than native keyboard navigation.

Desktop attachment requires both `FACTORY_DESKTOP_CDP_PORT` and `AGENT_BROWSER_CDP` to be nonempty. Otherwise the runner uses a named session, closing it afterward. The desktop tab remains open; the temporary server is stopped either way. This optional suite was not run during this documentation pass.

See [Configuration](reference--configuration) for environment semantics and [Development workflow](how-to-contribute--development-workflow) for the independent CI pipelines.
