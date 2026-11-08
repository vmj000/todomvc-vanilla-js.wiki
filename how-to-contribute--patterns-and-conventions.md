# Patterns and conventions

The code uses small ES modules with named factory exports and injected browser dependencies. These are observed conventions in the current source, not a separate enforced style policy (`js/controller.js`, `js/storage.js`, `js/view.js`, `package.json`).

## Module boundaries

Keep pure task transformations in `js/model.js`, state coordination in `js/controller.js`, browser listeners in `js/app.js`, persistence in `js/storage.js`, and DOM work in `js/view.js`. Source uses single-quoted strings, semicolons and two-space indentation. No formatter, linter or type-check command is configured in `package.json`.

## Immutable operations

`updateTodos()` in `js/model.js` returns new arrays for changes and the same array for no-ops. Unaffected todo objects are reused when possible. The controller uses reference identity to decide whether to save, so returning a fresh array for an unchanged operation would add writes (`js/controller.js`).

Completion counts and bulk actions use the whole collection. Only row selection uses the current filter (`js/model.js`, `js/view.js`). Tests cover hidden todos in `tests/controller.test.js` and `tests/e2e/todos.spec.js`.

## Inject dependencies

`createController()` accepts `save`, `render` and `createId` callbacks. `createStorage()` accepts a storage getter, which lets tests simulate blocked reads, throwing getters and failed writes. `createView()` takes a document (`js/controller.js`, `js/storage.js`, `js/view.js`).

Node tests record callback calls and use in-memory storage rather than a DOM library (`tests/controller.test.js`, `tests/storage.test.js`). Preserve these seams when extending behavior.

## Treat editing as one transaction

Keep title and location drafts separate from saved todos. `finishEdit()` clears editing state before mutation and rendering; later blur events become no-ops. Staying inside the edited row must not commit, and Escape must not turn a blank draft into a deletion (`js/controller.js`, `js/app.js`).

The pointer handler prevents Save/Cancel from losing editor focus before their click runs. The focus-out guard ignores controls hidden when editing starts (`js/app.js`, `js/controller.js`). See [Editing](features--editing).

## Handle storage failure without losing in-memory work

Storage methods return error strings rather than throwing into controller code. A failed save leaves the new list in memory. The next successful changed-state save clears the warning; a no-op does not (`js/storage.js`, `js/controller.js`).

Loading validates the whole payload and never writes it back. An absent legacy location becomes an empty string; a supplied non-string location rejects the saved collection (`js/storage.js`, `tests/storage.test.js`).

## Render text literally

Use `textContent` for task and location display and `.value` for editors. Do not construct HTML from user text. Preserve accessible labels and keyed rows when changing markup (`js/view.js`, `index.html`).

Keep browser interaction assertions in the Playwright suites and pure state assertions in Node tests. See [Testing](how-to-contribute--testing) and [Architecture](overview--architecture).
