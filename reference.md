# Reference

This section collects concrete settings, data shapes and dependency facts for the current application. It complements the behavior-oriented [Features](features) pages rather than defining a server API: the app has no task backend (`README.md`, `package.json`).

## Choose a reference

| Page | Use it to answer |
| --- | --- |
| [Configuration](reference--configuration) | Which ports, environment variables and test defaults affect a run? |
| [Data models](reference--data-models) | What is stored, what is transient, and what does loading validate? |
| [Dependencies](reference--dependencies) | Which packages are installed, and which tools are optional? |

## Fixed application contracts

`js/storage.js` uses `vanilla-todomvc:v1` with a numeric version-1 JSON envelope. Optional locations are additive: absent legacy locations load as empty strings. Storage belongs to the browser origin, not to a repository URL path or signed-in account.

`js/model.js` recognizes active and completed hash routes and defaults other hashes to All. Bulk actions and counts use the full collection; filtering only changes visible rows. `js/controller.js` holds drafts separately and saves only when a mutation changes the todo-array identity.

The local HTTP endpoint is an asset server, not a data API. It serves seven allowlisted files on loopback, with no todo creation or editing endpoints (`scripts/serve.js`). The hosted deployment also publishes only static assets (`.github/workflows/deploy.yml`).

## Commands and operational context

`package.json` declares Node.js 22 or newer, zero runtime package dependencies and one direct development dependency. Running `npm start` requires no installation. Playwright requires installing the locked test dependency and browser binaries.

For command sequences, use [Getting started](overview--getting-started) and [Tooling](how-to-contribute--tooling). For failures, use [Debugging](how-to-contribute--debugging). For origin/privacy limits, use [Security boundaries](security).

These references describe observed source behavior. There is no application environment-secret configuration, release automation contract or cross-device synchronization protocol to configure (`js/app.js`, `.github/workflows/deploy.yml`).
