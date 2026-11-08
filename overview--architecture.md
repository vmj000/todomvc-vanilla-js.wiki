# Architecture

The app runs entirely in the browser. Five JavaScript ES modules separate event wiring, immutable task operations, editing state, local storage and DOM rendering. HTML and CSS supply the page and layout; there is no application API or server-side task store (`index.html`, `js/app.js`, `package.json`).

## Components

```mermaid
graph TD
    Page["index.html and styles.css"] -->|module startup| App["js/app.js"]
    App -->|load saved tasks| Storage["js/storage.js"]
    App -->|bind browser events| Controller["js/controller.js"]
    Controller -->|actions| Model["js/model.js"]
    Model -->|next array| Controller
    Controller -->|save changed list| Storage
    Storage -->|version 1 JSON| Local["Browser localStorage"]
    Controller -->|snapshot| View["js/view.js"]
    View -->|counts and visible tasks| Model
    View -->|keyed rows and focus| Page
```

| Module | Responsibility |
| --- | --- |
| `js/app.js` | Compose factories, read the hash, and translate browser events into controller calls |
| `js/model.js` | Filter mapping, selectors and immutable action handling |
| `js/controller.js` | Own todos, filter, editing drafts and storage warning; coordinate save and render |
| `js/storage.js` | Read, validate, normalize and save the version-1 envelope |
| `js/view.js` | Reuse rows by ID, update text and labels, and recover keyboard focus |

The runtime language mix is JavaScript for behavior, HTML for structure and CSS for presentation. Node JavaScript supports local tooling and tests; YAML configures CI (`scripts/serve.js`, `tests/model.test.js`, `.github/workflows/e2e.yml`). See [the measured size breakdown](by-the-numbers).

## Startup

`js/app.js` creates storage and calls `load()`, creates the view, then creates the controller with the loaded tasks and error. It derives the initial filter from `location.hash`, passes storage and rendering callbacks into the controller, installs listeners, and renders once.

Opening the page does not rewrite saved data. Storage normalization happens in memory; saving waits for a real mutation (`js/storage.js`, `js/controller.js`).

## Mutation and render

1. A DOM event reaches `js/app.js`.
2. `createController()` in `js/controller.js` passes an action to `updateTodos()` in `js/model.js`.
3. A changed array replaces controller state and triggers a save. A model no-op returns the original array, so it does not write storage.
4. The controller emits `{ todos, editing, filter, storageError }`.
5. `createView()` in `js/view.js` selects visible rows, computes global counts and updates the DOM.

Draft updates stay inside controller editing state until commit. A failed save returns a warning string without undoing the in-memory mutation (`js/controller.js`, `js/storage.js`). See [Editing](features--editing) and [Persistence](features--persistence).

## Rendering and navigation

The view keeps a `Map` of visible rows keyed by task ID. It removes rows outside the current filter and reuses surviving rows instead of replacing the entire table. This supports stable controls during editing and focus recovery (`js/view.js`).

Filter links use `#/`, `#/active` and `#/completed`. The `hashchange` listener updates controller state without a page request; unknown hashes select All (`index.html`, `js/app.js`, `js/model.js`).

## Runtime boundaries

`scripts/serve.js` is a loopback-only development asset server, not a task backend. Production copies static files to GitHub Pages through `.github/workflows/deploy.yml`. Neither server receives task mutations; storage belongs to the browser origin. See [Deployment](deployment) and [Security boundaries](security).
