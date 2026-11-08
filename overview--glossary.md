# Glossary

These terms describe the task data and browser behavior used throughout the app. The [data model reference](reference--data-models) gives their exact shapes.

| Term | Meaning and source |
| --- | --- |
| Todo / task | An item with `id`, `title`, optional-on-load `location`, and boolean `completed` (`js/model.js`, `js/storage.js`) |
| Location | A trimmed free-text task note. It does not request geolocation or call a map service (`index.html`, `js/app.js`, `README.md`) |
| Active | A todo whose `completed` value is false (`js/model.js`) |
| Filter | One of `all`, `active` or `completed`; controls visible rows, not the mutation target set (`js/model.js`, `js/controller.js`) |
| Hash route | The fragment `#/`, `#/active` or `#/completed`; unknown fragments select All (`js/model.js`, `js/app.js`) |
| Draft | The task text being edited, held as `editing.draft` until save (`js/controller.js`) |
| Location draft | `editing.locationDraft`, committed or canceled together with the task draft (`js/controller.js`) |
| Snapshot | The controller's `{ todos, editing, filter, storageError }` render input (`js/controller.js`) |
| No-op | An action returning the same array reference; the controller skips a storage write (`js/model.js`, `js/controller.js`) |
| Keyed row | A visible DOM table row tracked by todo ID in a `Map` (`js/view.js`) |
| Storage envelope | The JSON object `{ version: 1, todos: [...] }` saved under `vanilla-todomvc:v1` (`js/storage.js`) |
| Origin | Browser storage boundary formed by scheme, host and port; URL path is not an isolation boundary (`README.md`, `docs/deployment.md`) |
| Storage warning | `storageError`, a user-facing string returned by storage and shown in a status element (`js/storage.js`, `js/view.js`, `index.html`) |
| Empty filtered state | Todos exist globally but none match the filter; table controls remain available (`js/view.js`) |

See [Task management](features--task-management), [Editing](features--editing) and [Persistence](features--persistence) for behavior.
