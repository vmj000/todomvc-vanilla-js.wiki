# Features
Active contributors: Jinu

The app manages an ordered collection of tasks with optional free-text locations. All behavior runs in the browser; there is no account, application API, location lookup or synchronization service.

## Workflow map

| Capability | Read next | Main implementation |
| --- | --- | --- |
| Create, complete, delete and filter tasks; apply global bulk actions | [Task management](features--task-management) | `js/model.js`, `js/controller.js`, `js/app.js` |
| Edit task and location together, with keyboard and pointer controls | [Editing](features--editing) | `js/controller.js`, `js/app.js` |
| Restore validated tasks and continue after storage failures | [Persistence](features--persistence) | `js/storage.js`, `js/controller.js` |
| Navigate a semantic table with responsive scrolling and focus recovery | [Table and accessibility](features--table-accessibility) | `index.html`, `styles.css`, `js/view.js` |

## Integration and modification

Browser listeners call the controller, which applies immutable model actions, saves changed collections and renders snapshots. Filters select displayed rows, not the targets of bulk mutations. Drafts remain separate from saved todos until commit. The view reuses visible rows by task ID.

For a new capability, start with the relevant feature page, then follow [Architecture](overview--architecture) and [Patterns and conventions](how-to-contribute--patterns-and-conventions). Keep pure state assertions in Node tests and browser event/focus assertions in Playwright.

## Scope and statistics

The complete runtime scope is **7 source files, 582 physical lines**: the five `js/` modules plus `index.html` and `styles.css`. The seven related suites, `tests/model.test.js`, `tests/controller.test.js`, `tests/storage.test.js`, `tests/e2e/todos.spec.js`, `tests/e2e/location.spec.js`, `tests/e2e/storage.spec.js` and `tests/e2e/layout.spec.js`, contain **1,057 physical lines**, a **1.82:1 test-to-source ratio**. Counts include blank and comment lines and exclude fixtures, tooling and generated output.

There is **1 unique human contributor** in `origin/main` history, displayed here as Jinu. Feature scopes and whole test files overlap, so page ratios are not additive or coverage percentages.

## Key source files

| Repository-root path | Responsibility |
| --- | --- |
| `js/app.js` | Startup, hash routing and DOM events |
| `js/controller.js` | State, editing transaction and save/render coordination |
| `js/model.js` | Immutable actions and selectors |
| `js/storage.js` | Versioned local storage validation and error handling |
| `js/view.js` | Keyed rendering and focus recovery |
| `index.html`, `styles.css` | Semantic controls, row template and responsive layout |
