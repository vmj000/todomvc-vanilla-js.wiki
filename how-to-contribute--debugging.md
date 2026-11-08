# Debugging

First distinguish browser state, event ordering, local serving and deployment version. There is no application backend or production telemetry pipeline; browser developer tools and test artifacts are the main investigation tools.

## Missing tasks or storage warnings

Check the full origin: scheme, hostname and port. `localhost`, `127.0.0.1`, another port and GitHub Pages have different storage areas. Paths on one origin share storage, however, so another Pages app using the same key can interfere (`js/storage.js`, `docs/deployment.md`).

Inspect the `vanilla-todomvc:v1` value in developer tools without editing it. Preserve a private copy before investigating important data, and avoid posting personal task text. Do not start by clearing site data.

`js/storage.js` rejects the entire saved collection for malformed JSON, an unsupported version or any invalid record. Loading never rewrites the original. A subsequent real mutation saves the current in-memory list and can replace the rejected payload. Blocked access or failed writes show a warning while work continues in memory; reloading may lose unsaved changes. A no-op does not retry saving or clear the warning (`js/controller.js`). See [Persistence](features--persistence).

## Editing or focus surprises

Record whether the action was Enter, Escape, Save, Cancel, leaving the row or changing filters. Moving between title, location and edit buttons must retain drafts. A committed blank title deletes the row; canceling a blank draft must not (`js/controller.js`).

Trace browser listeners in `js/app.js`, then controller state and focus restoration in `js/view.js`. Save/Cancel pointer handling prevents premature blur, and clearing editing state before rendering makes stale blur harmless. Reproduce with native Playwright input, not only synthetic events. See [Editing](features--editing).

## Server and test startup

Use HTTP, not `file://`, for ES modules. Check failed module requests and MIME types. `scripts/serve.js` intentionally returns 404 for files outside its seven-asset allowlist.

Change the development port if occupied. For E2E, free port **4173** instead of reusing a running app; `playwright.config.js` requires exclusive ownership. Use the HTML report and retained trace for browser failures; commands are in [Testing](how-to-contribute--testing).

## Hosted version differs

Confirm the deployed commit on `main` and inspect the Pages workflow jobs. The current branch's **MY-TODOS** heading is not evidence that `main` has deployed it (`index.html`, `README.md`). Test and deployment workflows are independent. Follow [Deployment](deployment) before attributing differences to caching.
