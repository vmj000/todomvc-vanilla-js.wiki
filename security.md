# Security boundaries

The app is a static browser application, not an authenticated task service. Its protections concern literal rendering, storage validation, restricted local serving and deployment privileges; they are not a security certification (`js/view.js`, `js/storage.js`, `scripts/serve.js`, `.github/workflows/deploy.yml`).

## User text and browser storage

Tasks and locations are untrusted text. `js/view.js` assigns display strings through `textContent` and editor strings through `.value`, rather than interpolating them into HTML. HTML-like title and location cases are exercised in `tests/e2e/todos.spec.js` and `tests/e2e/location.spec.js`.

`js/storage.js` validates the whole version-1 collection when loading, including unique nonblank string IDs, nonblank string titles, boolean completion and optional string location. One invalid record rejects the entire payload. Loading normalizes strings in memory without rewriting storage. This is read validation, not a promise that `save()` validates arbitrary caller input.

The app does not encrypt stored task text, authenticate users or synchronize devices. Same-origin scripts can access the same local storage; URL paths are not isolation boundaries. The app sends no task mutations to a backend. Shared devices, browser data removal and compromised same-origin code remain relevant risks. No cross-tab conflict handling exists (`js/app.js`, `js/storage.js`, `docs/deployment.md`). See [Persistence](features--persistence).

## Development HTTP boundary

`scripts/serve.js` binds only to loopback and accepts GET/HEAD. Other methods receive 405 with an Allow header; malformed URLs receive 400, non-allowlisted paths 404 and unreadable application files 500.

The seven allowed files are `index.html`, `styles.css`, `js/app.js`, `js/controller.js`, `js/model.js`, `js/storage.js` and `js/view.js`. Successful responses include the appropriate HTML/CSS/JavaScript content type, UTF-8 charset, content length, `Cache-Control: no-store` and `X-Content-Type-Options: nosniff`. HEAD omits the body. This development behavior does not establish GitHub Pages response headers or a production hardening guarantee.

## CI and deployment trust

`.github/workflows/e2e.yml` executes checked-out tests with repository-content read permission and no deployment privilege. `.github/workflows/deploy.yml` separately assembles allowlisted static assets and grants Pages/OIDC write privileges only to its publishing job on `main`. Official actions are SHA-pinned and checkout does not persist credentials.

These workflows have separate trust and scheduling boundaries: deployment does not depend on tests passing. They do not prove branch protection or required reviews. Source and workflow changes still deserve review; avoid putting secrets or sensitive task examples into published assets or failure artifacts.

See [Deployment](deployment) for packaging and [Configuration](reference--configuration) for local environment variables.
