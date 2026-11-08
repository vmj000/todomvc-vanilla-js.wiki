# Data models

Todos are plain objects in an ordered array. The controller adds transient editing and display state; storage persists only the todo collection (`js/model.js`, `js/controller.js`, `js/storage.js`).

## Persisted envelope

`js/storage.js` writes JSON under `vanilla-todomvc:v1`:

```json
{
  "version": 1,
  "todos": [
    {
      "id": "example-id",
      "title": "Write notes",
      "location": "Office",
      "completed": false
    }
  ]
}
```

Read validation requires numeric version **1** and an array whose every record has:

| Field | Read contract |
| --- | --- |
| `id` | Nonblank string, unique by exact value across the array |
| `title` | Nonblank string |
| `location` | Optional; if present, must be a string |
| `completed` | Boolean |

IDs are preserved, not trimmed. Titles and locations are trimmed on load; absent locations become `''`. Extra item properties are discarded in the returned objects. Array order remains unchanged. A malformed record rejects the whole collection, returning an empty list and warning without modifying the original stored value (`js/storage.js`, `tests/storage.test.js`).

`save()` projects known fields, supplies absent locations and serializes the envelope; it does **not** call the read validator or guarantee validation of arbitrary input. Normal application mutations supply the expected shapes. Loading performs no write, including for legacy records.

## Controller snapshot

`js/controller.js` renders this in-memory shape:

```js
{
  todos,
  editing: null, // or { id, draft, locationDraft }
  filter: 'all', // also 'active' or 'completed'
  storageError: ''
}
```

Drafts are strings separate from saved todo fields. Commit trims both fields together; a blank committed title deletes the item, whereas a blank location only clears location. Cancel discards both drafts. Filters, drafts and warnings are not persisted. See [Editing](features--editing).

## Actions and routing

`updateTodos()` in `js/model.js` handles `add`, `toggle`, `toggle-all`, `edit`, `delete` and `clear-completed`. Add uses `id`, `title` and optional `location`; edit uses `id`, `title` and optional `location`. Omitting location on a title-only edit preserves the existing value. No-ops return the original array, which suppresses controller saves.

The controller defaults ID creation to `crypto.randomUUID()`. Hashes `#/active` and `#/completed` map to their filters; every other hash maps to All (`js/model.js`).

There are no timestamps, due dates, accounts, coordinates or sync metadata. Location is free text. See [Persistence](features--persistence).
