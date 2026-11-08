# By the numbers

Data collected on **2026-11-08**. Snapshot: `8978c72` (`HEAD`); the local `origin/main` reference is `0bb1c62`. These are repository measurements, not production usage metrics. See [Architecture](overview--architecture) and [Lore](lore).

## Scope and counting

Inventory comes from `git ls-tree -r --name-only HEAD`; contents come from `git show HEAD:<path>`, not the working tree. There are **26 tracked files**. Excluding `package-lock.json` leaves **25 measured files, 2,287 physical lines and 119,481 bytes**. Generated wiki files, `node_modules/`, `playwright-report/` and `test-results/` are outside the inventory. The lockfile is consulted only for dependency counts.

A physical line is one element of the blob's `bytes.splitlines()`: blanks and comments count, and a terminal newline adds no empty line. This is **not executable LOC**. Language is classified by extension; `.gitignore` is counted separately. All following size, category, directory and hotspot tables use the same 25-file scope.

### Size by language

```mermaid
xychart-beta horizontal
    title "Physical lines at HEAD"
    x-axis ["JavaScript", "Markdown", "CSS", "YAML", "HTML", "JSON", "Ignore rules"]
    y-axis "Physical lines" 0 --> 1800
    bar [1769, 144, 119, 113, 111, 22, 9]
```

| Language / format | Files | Physical lines | Bytes |
| --- | ---: | ---: | ---: |
| JavaScript | 17 | 1,769 | 90,439 |
| Markdown | 2 | 144 | 10,534 |
| CSS | 1 | 119 | 8,338 |
| YAML | 2 | 113 | 3,034 |
| HTML | 1 | 111 | 6,032 |
| JSON | 1 | 22 | 1,006 |
| Ignore rules | 1 | 9 | 98 |
| **Total** | **25** | **2,287** | **119,481** |

### Exhaustive, disjoint file categories

| Category | Exact definition | Files | Physical lines |
| --- | --- | ---: | ---: |
| Source | `js/*.js`, `scripts/*.js`, `index.html`, `styles.css`; includes development tooling | 9 | 738 |
| Test | Every tracked file under `tests/`, including fixtures and browser checks | 9 | 1,229 |
| Configuration | `.gitignore`, `package.json`, `playwright.config.js`, `.github/workflows/*.yml` | 5 | 176 |
| Documentation | `README.md`, `docs/deployment.md` | 2 | 144 |
| **Total** | No overlap; no uncategorized measured files | **25** | **2,287** |

### Average physical lines by directory

Directories mean **immediate parents**, not recursive subtrees; `.` contains root files only.

| Directory | Files | Physical lines | Average / file |
| --- | ---: | ---: | ---: |
| `.` | 6 | 386 | 64.33 |
| `.github/workflows/` | 2 | 113 | 56.50 |
| `docs/` | 1 | 51 | 51.00 |
| `js/` | 5 | 352 | 70.40 |
| `scripts/` | 2 | 156 | 78.00 |
| `tests/` | 4 | 602 | 150.50 |
| `tests/e2e/` | 5 | 627 | 125.40 |

## Runtime shape and static imports

There is **one application package**, **five browser JavaScript modules**, and **seven browser assets** when HTML/CSS are included. `package.json` declares **zero runtime dependencies** and **one direct development dependency**, `@playwright/test`; `package-lock.json` has **three non-root package entries**. See [Dependencies](reference--dependencies).

The deepest browser static-import paths each have **two local edges / three modules**:

```text
js/app.js → js/controller.js → js/model.js
js/app.js → js/view.js       → js/model.js
```

Across all measured JavaScript, `tests/controller.test.js → js/controller.js → js/model.js` also reaches two local edges; no longer local chain exists. An E2E spec reaches `tests/e2e/fixtures.js` in one local edge, then `@playwright/test` in one external edge. External packages and Node built-ins are terminal dependencies here: their internals are not traversed. The HTML module-script reference is startup wiring, not a JavaScript import edge. Dynamic evaluation, process launches and function calls are not import edges.

| Runtime module | Named exported symbols | Count |
| --- | --- | ---: |
| `js/app.js` | None; browser entry point | 0 |
| `js/controller.js` | `createController` | 1 |
| `js/model.js` | `FILTERS`, `filterFromHash`, `visibleTodos`, `remainingCount`, `updateTodos` | 5 |
| `js/storage.js` | `STORAGE_KEY`, `STORAGE_UNAVAILABLE`, `STORAGE_INVALID`, `createStorage` | 4 |
| `js/view.js` | `createView` | 1 |
| **Total** | Top-level exports only, not methods of returned objects | **11** |

## Activity, including quiet intervals

All **six commits reachable from HEAD** are included in activity, including **one merge**. Dates below use **author timestamps converted to UTC**. Four commits fall on November 7 UTC and two on November 8 UTC; all six are November 8 in their recorded `+11:00` offset. The collection date's bucket is partial, not a completed-day forecast.

| Monthly UTC interval `[start, end)` | Commits |
| --- | ---: |
| 2026-06-01–2026-07-01 | 0 |
| 2026-07-01–2026-08-01 | 0 |
| 2026-08-01–2026-09-01 | 0 |
| 2026-09-01–2026-10-01 | 0 |
| 2026-10-01–2026-11-01 | 0 |
| 2026-11-01–2026-11-09 | 6 |

The **13 Monday-based weekly buckets** span `[2026-08-10, 2026-11-09)` UTC. The first **12 buckets**, from August 10 through the bucket starting October 26, each contain **zero commits**; the final bucket `[2026-11-02, 2026-11-09)` contains **six**. Earlier zeros predate this repository's root commit; they do not imply a long-running project became inactive. The short history cannot establish a sustained velocity trend.

### 90-day hotspots

Interval: **`[2026-08-11, 2026-11-09)` UTC**, 90 calendar dates ending on the collection date. Count each non-merge commit once: diff the root against the empty tree and every other non-merge against its parent (`git diff --numstat <parent> <commit>`). Exclude the merge from churn/touches so the table/location patch is not counted twice. Its tree equals its second parent's tree. Activity above still counts that merge.

“Touches” means distinct changing commits per file; churn is added plus deleted physical diff lines, not surviving lines or effort. Creation counts as a touch. The following file table shows the top eight, ordered by touches, then churn; all 25 paths are retained in `.statistics.json`.

| File | Touches | Added | Deleted | Churn |
| --- | ---: | ---: | ---: | ---: |
| `tests/e2e/todos.spec.js` | 3 | 232 | 3 | 235 |
| `index.html` | 3 | 120 | 9 | 129 |
| `README.md` | 3 | 102 | 9 | 111 |
| `tests/controller.test.js` | 2 | 255 | 5 | 260 |
| `styles.css` | 2 | 133 | 14 | 147 |
| `tests/browser-checks.js` | 2 | 129 | 10 | 139 |
| `tests/model.test.js` | 2 | 132 | 5 | 137 |
| `tests/e2e/storage.spec.js` | 2 | 116 | 7 | 123 |

Directory aggregation uses immediate parents, with no recursive double-counting. “Changing commits” deduplicates commits within a directory; “file touches” sums its files' touches.

| Directory | Changing commits | File touches | Added | Deleted | Churn |
| --- | ---: | ---: | ---: | ---: | ---: |
| `tests/e2e/` | 3 | 10 | 651 | 24 | 675 |
| `tests/` | 2 | 8 | 625 | 23 | 648 |
| `.` | 4 | 13 | 420 | 34 | 454 |
| `js/` | 2 | 10 | 371 | 19 | 390 |
| `scripts/` | 2 | 3 | 159 | 3 | 162 |
| `.github/workflows/` | 2 | 2 | 113 | 0 | 113 |
| `docs/` | 1 | 1 | 51 | 0 | 51 |

### Recorded bot attribution

**6 / 6 reachable commits (100%)** have bot attribution, all through `Co-authored-by` trailers; **zero** have a detected bot author. Detection checks author metadata and those trailers, case-insensitively, for `[bot]`, the word `bot`, `dependabot` or `renovate`. A commit matching both channels would count only once.

This is a **lower-bound indicator of AI-assisted commits**, based on explicit recorded attribution—not a measure of AI-written lines, autonomy, correctness or productivity. Uncredited assistance is invisible; the heuristic can miss other bot identifiers, and bot activity in other repositories need not imply AI assistance. No individual contributor metrics are calculated.

## Reproduction

The machine-readable `.statistics.json` records the snapshot hashes, per-file line/byte counts, disjoint categories, dependency/export/import counts, UTC activity buckets, commit-level attribution booleans and complete hotspots, without identities or addresses.

Recompute from `git ls-tree -r --name-only HEAD` and `git show HEAD:<path>` using the exclusions and `bytes.splitlines()` rule above. Enumerate commits with `git rev-list HEAD`; read `%aI` for author time and `%P` for parents. Inspect author metadata and commit trailers only to produce attribution booleans; do not publish identities. Use root-to-empty and parent-to-commit `--numstat` diffs for non-merge hotspots. Worktree edits and other branches are intentionally outside this snapshot.
