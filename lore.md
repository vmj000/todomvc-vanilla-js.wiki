# Lore

Data collected on **2026-11-08** at `8978c72`. This short history has **six reachable commits**, including one merge. The three phases below use **Git author timestamps in their recorded `+11:00` offset**: every commit is dated November 8, 2026 locally. The first four fall on November 7 UTC; the final two fall on November 8 UTC. [By the numbers](by-the-numbers) uses UTC activity buckets.

## 1. November 8, 2026 — A local-first app, then Pages

At **08:06:43 +11:00**, `2963c1d` introduced the working app: `index.html`, `styles.css`, five `js/` modules, local tooling, tests and `README.md`. The original row template used a `<ul>` / `<li>` list. It already supported creation, completion, editing, deletion, bulk actions, hash filters and validated version-1 `localStorage`, with warnings when storage could not be used.

At **08:15:03 +11:00**, `c346ee2` added `.github/workflows/deploy.yml` and `docs/deployment.md` for static GitHub Pages delivery. It did not add a task backend. The [browser-only architecture](overview--architecture) and [static deployment model](deployment) survive today.

## 2. November 8, 2026 — Cross-browser checks, then a table and locations

At **09:55:14 +11:00**, `041bb49` added Playwright configuration, `tests/e2e/`, the locked development dependency and `.github/workflows/e2e.yml`. This extended the existing Node tests and optional browser harness rather than replacing them. See [Testing](how-to-contribute--testing).

At **10:21:12 +11:00**, `2e9fbd2` replaced the visible list layout with a semantic task table and added optional free-text locations. `index.html` and `styles.css` supplied the new layout; `js/model.js`, `js/controller.js`, `js/storage.js`, `js/view.js` and `js/app.js` carried location data and two-field editing through the existing layers. Tests expanded alongside the change, including `tests/e2e/location.spec.js`.

The storage version stayed **1**: older records without `location` still load, defaulting to an empty string. This is a layout replacement and an additive data capability—not evidence of a deprecated public API or a wholesale architectural rewrite. See [Editing](features--editing), [Persistence](features--persistence) and [Table and accessibility](features--table-accessibility).

## 3. November 8, 2026 — Merge, then a branch-only heading

At **11:16:49 +11:00**, `0bb1c62` merged the table/location work. Its tree matches `2e9fbd2`; the merge did not introduce another independent implementation. The local `origin/main` reference points to this merge.

At **13:12:33 +11:00**, `8978c72` changed the main heading from `todos` to **MY-TODOS** in `index.html` and added heading/navigation coverage in `tests/e2e/todos.spec.js`. This is the checked-out `feat/my-todos-heading` branch, **not yet contained in local `origin/main`**. The document title remains `todos · Vanilla JavaScript`. Since Pages follows `main`, this snapshot does not establish that the feature-branch heading is deployed; see [Deployment](deployment).

## What survived, and how much changed?

All **16 paths introduced by the root commit still exist**. The core capabilities—task actions, hash filters, local persistence and storage-failure warnings—survive, while list rows became table rows and locations extended the data and editing transaction.

“Later changing commits” here means non-merge descendants after `2963c1d` that modify at least one **browser asset**: `index.html`, `styles.css` or `js/*.js`. There are **two**: `2e9fbd2` (table/location) and `8978c72` (heading). Each of the **five runtime modules** was modified in exactly **one** later non-merge commit, `2e9fbd2`. Deployment and E2E infrastructure changes do not count in that browser-asset scope; the merge is not counted twice.

For comparison, there are **five later reachable commits overall**, **four** excluding the merge. The measured tracked-file scope grew from **16 files / 1,119 physical lines** at the root to **25 files / 2,287 physical lines** at HEAD, excluding the later lockfile and generated outputs. Physical lines include blanks and comments, not just executable code. [By the numbers](by-the-numbers) defines the measurements and their limits.
