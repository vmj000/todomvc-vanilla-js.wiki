# Persistence
Active contributors: Jinu

Tasks persist in browser `localStorage`. Invalid or unavailable storage produces a visible warning rather than stopping in-memory task management. There is no server copy or automatic synchronization.

## Storage boundary

`createStorage()` in `js/storage.js` exposes `load()` and `save(todos)`. Its injectable storage getter defaults to `window.localStorage`, allowing tests to simulate failures even when accessing the property itself throws.

The key is `vanilla-todomvc:v1`; its JSON envelope is `{ version: 1, todos: [...] }`. Saved task properties are `id`, `title`, `location` and `completed`. Only task data is persisted, not filters, drafts or warning state. See [Data models](reference--data-models) for the complete shapes.

`createController()` in `js/controller.js` receives the loaded todos and warning, plus the storage save callback. A changed array triggers a synchronous full-collection save before the render. Model no-ops do not write.

## Load and validation

A missing key loads an empty list without a warning. Otherwise loading parses JSON and validates the entire collection:

- The envelope must have numeric version `1` and an array of todos.
- Every ID must be a nonblank string and unique by its exact string value.
- Every title must be a nonblank string.
- Completion must be boolean.
- A supplied location must be a string; missing location is accepted.

One bad item rejects the whole payload. Broken JSON, unsupported versions and invalid fields produce an empty in-memory list with “Saved todos could not be loaded. Starting with an empty list.”

After validation, loading trims titles and locations and reconstructs only the supported fields. IDs are preserved, not trimmed. Extra properties are dropped from the in-memory result.

Loading never writes or deletes storage, including malformed data. A later successful mutation saves the current in-memory collection over the same key. This means a first mutation after an invalid load replaces the unreadable payload, not merges or repairs it.

## Legacy locations

Location was added without changing the key or version. Legacy version-1 records lacking location gain `location: ''` in memory. Mixed legacy and located records preserve IDs, order and completion. The next successful changed-state save writes explicit locations for every record.

This is additive normalization, not a general migration engine. Explicit `null`, numeric, object, array and boolean locations remain invalid.

## Failures and recovery

Blocked getters, read failures and quota/write failures return the shared warning: “Your browser could not save your todos. You can keep working, but changes may not survive a reload.”

A failed save does not roll back the mutation. There is no timer retry or write queue. The next real mutation retries saving the entire current collection, including earlier in-memory work; success clears the warning. No-ops and rendering alone leave warnings intact.

Storage is scoped to browser origin, including scheme, host and port, not URL path. Different ports have separate lists; apps sharing an origin can share this key. Reload can lose unsaved work, and another tab is not observed through a storage listener. Treat locations as ordinary unencrypted browser data, not secure or synced records. See [Security boundaries](security).

## Modification and validation

Keep load validation separate from mutation rules. `save()` serializes supported fields but does not revalidate arbitrary caller data; normal callers supply controller-managed todos.

`tests/storage.test.js` checks validation, legacy normalization, untouched raw storage and exceptions. `tests/controller.test.js` checks warning retention and save identity. `tests/e2e/storage.spec.js` tests browser corruption recovery, legacy rows, blocked storage and quota recovery.

## Scope and statistics

Scope: **2 source files**, `js/storage.js` and `js/controller.js`, **117 physical lines**. The three named suites total **465 physical lines**, a **3.97:1 test-to-source ratio**. Blank/comment lines and whole suites are included; tests overlap other features and this is not coverage. `origin/main` history has **1 unique human contributor**, Jinu.

## Key source files

| Repository-root path | Responsibility |
| --- | --- |
| `js/storage.js` | Storage key, envelope, validation, normalization and warnings |
| `js/controller.js` | Save-on-change behavior and in-memory recovery |
