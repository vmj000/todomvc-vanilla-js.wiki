# Table and accessibility
Active contributors: Jinu

The task list is a semantic four-column table with native controls, explicit labels and contained horizontal scrolling. Rendering preserves surviving rows and recovers focus when actions remove or hide the focused control.

## Structure and accessible names

`index.html` defines the table, caption, `scope="col"` headers and reusable `#todo-template`. Every task row has Completion, Task, Location and Actions cells. The surrounding `.table-scroll` region has a descriptive accessible name and `tabindex="0"` so keyboard users can focus the scrolling container.

`createView()` in `js/view.js` supplies task-specific names for completion, Edit, Delete, Save, Cancel and both editor inputs. A blank location displays a dash with the accessible label “No location”. Icon SVGs are hidden from accessibility APIs; the containing buttons carry their names.

Editor inputs reference shared instructions explaining Enter, Escape, within-row movement and blank-field behavior. The task count is a polite, atomic live status; storage warnings use a separate status element. The selected filter gets `aria-current="page"`. Global completion labels and states describe the complete collection, including filtered-out tasks. See [Task management](features--task-management).

## Keyed rendering

The view keeps a `Map` from visible task IDs to DOM rows. Each render computes visible IDs, removes rows no longer visible, creates missing rows from the template and positions rows in task order. Surviving visible rows are reused rather than replacing the whole table body.

This is not virtualization or an offscreen row cache: filtered-out rows leave the map and are recreated if shown again. Reuse protects active browser controls and cross-row event targets during ordinary updates.

Task/location text uses `textContent`; inputs use `.value`. HTML-like user text remains data rather than markup. During editing, the checkbox is disabled and display/action controls switch to two editors and Save/Cancel. Transaction rules live in [Editing](features--editing).

## Focus recovery

Before updating, the view records the active row, its action and visible index. After rendering:

- A newly opened edit focuses and selects the task-title input.
- Finishing an edit returns editor/Save/Cancel focus to the row's Edit button.
- If the focused row disappears, the same action is targeted on the row now occupying its index, or the preceding final row.
- With no suitable row, focus falls back to the new-task input.
- When focused Clear completed disappears, focus moves to the current filter link.
- If a focused global toggle disappears with the last task, focus returns to creation.

These are explicit recovery paths, not a general focus trap. Native Tab navigation remains available.

## Responsive presentation

`styles.css` sets the table minimum width to 640px and applies `overflow-x: auto` to its container. Narrow viewports scroll the table internally instead of widening the document. Long task/location text wraps anywhere; location whitespace is preserved.

At widths up to 700px the creation form rearranges. At widths up to 560px the footer rearranges and row actions stay visible. Coarse pointers also keep actions visible; desktop actions otherwise appear on row hover or `:focus-within`. Focus-visible outlines provide keyboard cues.

## Modification and validation

Preserve table semantics, `data-action` hooks, accessible labels and keyed identity when changing row markup. Update CSS and the template together if adding a column.

`tests/e2e/layout.spec.js` checks long text and reachable controls/editors at 320px and 1280px. `tests/e2e/location.spec.js` checks four headers/cells and blank-location labeling. `tests/e2e/todos.spec.js` exercises keyboard and action focus recovery. Its sequential-Tab case skips WebKit on macOS because host Full Keyboard Access affects tab order. These assertions are not a full accessibility audit or screen-reader certification; see [Testing](how-to-contribute--testing).

## Scope and statistics

Scope: **3 source files**, `index.html`, `styles.css` and `js/view.js`, **336 physical lines**. The three named suites contain **465 physical lines**, a **1.38:1 test-to-source ratio**. Counts include blank/comment lines and unrelated cases within those suites; scopes overlap other pages and are not coverage percentages. `origin/main` history has **1 unique human contributor**, Jinu.

## Key source files

| Repository-root path | Responsibility |
| --- | --- |
| `index.html` | Semantic table, native controls, labels and edit instructions |
| `styles.css` | Responsive containment, wrapping, action visibility and focus cues |
| `js/view.js` | Keyed rows, dynamic accessible names and focus recovery |
