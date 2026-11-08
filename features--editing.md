# Editing
Active contributors: Jinu

Task and location are edited as one transaction. Changes remain drafts until commit; cancel discards both fields, including a blank task draft that would otherwise delete the todo.

## Transaction state

`createController()` in `js/controller.js` holds either no editor or `{ id, draft, locationDraft }`. `startEdit()` copies the saved title and location, defaulting a legacy missing location to an empty string. Starting a different row first commits the previous edit; starting the same row again leaves its drafts intact.

`setDraft()` and `setLocationDraft()` update only the matching edit session. They do not mutate todos, save storage or emit a render. The browser input already displays the typed value. Exact task and snapshot shapes are described in [Data models](reference--data-models).

`finishEdit()` captures both drafts and clears editing state **before** mutation and rendering. It then either commits one `edit` action or cancels without changing the task. Later blur events cannot commit again, and events carrying an old row ID cannot alter a different active editor.

## Browser interaction

`js/app.js` delegates row events from the table body:

| Interaction | Result |
| --- | --- |
| Edit button or double-click task text | Start the combined editor |
| Enter in either editor | Commit both fields |
| Escape in either editor | Cancel both fields |
| Save or Cancel button | Explicitly finish or cancel |
| Focus moves within the edited row | Keep both drafts open |
| Focus leaves a real edit control for outside the row | Commit both fields |
| Filter changes | Commit before changing the filter |

Key handling ignores composing input events. Both keyboard commands prevent their default behavior rather than submitting another form.

Two guards protect event ordering. Save/Cancel `pointerdown` prevents the editor losing focus before the button's click runs, including browsers that do not focus clicked buttons. `finishEditOnFocusOut()` accepts only `editor`, `save` and `cancel` source actions. Hiding a previously focused Edit button while opening the editor must not reentrantly close the session. A focusout whose `relatedTarget` remains inside the row also does nothing.

Leaving one editor to activate another row's action commits first without replacing the target row, so the original click can still execute.

## Rendering and commit semantics

`createView()` in `js/view.js` hides the display text and Edit/Delete buttons during editing, disables that row's completion checkbox and shows both inputs plus Save/Cancel. When a new edit starts, it focuses and selects the title. Subsequent renders update input values only when different, avoiding unnecessary resets.

On commit, `updateTodos()` in `js/model.js` trims both fields. A blank title deletes the task; a blank location only clears location. An unchanged normalized edit does not write storage. Cancel preserves the original completion, identity and both field values. If another dispatched action removes the edited task, the controller closes the session and ignores its later blur.

For focus after commit, cancel or deletion, see [Table and accessibility](features--table-accessibility).

## Modification and validation

Additional editable fields should join the same draft/commit boundary, rather than saving on each keystroke. Preserve the clear-before-render ordering and source-action focus guard.

`tests/controller.test.js` covers atomic saves, stale events, reentrant focusout and switching sessions. `tests/e2e/location.spec.js` validates moving between controls, pointer Save/Cancel, combined cancellation and blank-field semantics. `tests/e2e/todos.spec.js` adds title selection, native keyboard behavior and cross-row clicks.

## Scope and statistics

Scope: **3 source files**, `js/controller.js`, `js/app.js` and `js/view.js`, totaling **254 physical lines**. The three named test suites contain **651 physical lines**, a **2.56:1 test-to-source ratio**. Physical lines include blanks/comments; whole suites include other behavior and overlap other feature scopes, so this is not coverage. `origin/main` history has **1 unique human contributor**, Jinu.

## Key source files

| Repository-root path | Responsibility |
| --- | --- |
| `js/controller.js` | Draft state, atomic finishing and focusout guard |
| `js/app.js` | Delegated input, keyboard, pointer and focus events |
| `js/view.js` | Editor visibility, values and focus transitions |
| `js/model.js` | Trimmed edit, no-op and blank-field semantics; outside the measured source scope |
