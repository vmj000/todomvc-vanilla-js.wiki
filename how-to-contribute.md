# Contributing

Start with a reproducible behavior change, identify its module boundary, and add regression coverage. The workflow below is recommended contributor practice, not an enforced repository policy. There is no AGENTS, CONTRIBUTING or CODEOWNERS file defining additional requirements.

## Pick the right boundary

Read `README.md` and [Architecture](overview--architecture) before changing behavior:

- Task transformations and selectors belong in `js/model.js`.
- Editing, filter state and save/render coordination belong in `js/controller.js`.
- Browser event handling belongs in `js/app.js`.
- Persistence belongs in `js/storage.js`.
- DOM updates and focus recovery belong in `js/view.js`.
- Structure and presentation belong in `index.html` and `styles.css`.

For a bug, record the initial tasks, selected filter, input method, browser engine and expected result. For storage issues, record the origin and warning without exposing personal task text. Feature pages explain the existing edge cases; [Patterns and conventions](how-to-contribute--patterns-and-conventions) describes observed code style.

## Recommended change checklist

1. Work on a focused branch and preserve unrelated local changes.
2. Add a failing test at the narrowest useful layer, then implement the change.
3. Preserve global bulk actions, literal text rendering, atomic title/location editing and graceful storage failure unless intentionally changing their contracts.
4. Run logic tests, syntax checks and relevant browser tests. See [Testing](how-to-contribute--testing).
5. Update user-facing documentation when behavior or commands change.
6. Review the diff for generated reports, dependencies or unrelated files before opening a pull request to `main`.

## Recommended review information

Include the problem, chosen approach, affected behavior, exact checks run and any checks not run. Mention storage-format compatibility and keyboard/focus implications when relevant. A useful definition of done is a focused diff, reproducible validation and clear documentation of remaining limitations.

`.github/workflows/e2e.yml` runs checks on pull requests targeting `main`, pushes to `main` and manual dispatch. Its existence does not establish required reviews or branch protection. Deployment is a separate workflow, not a downstream test gate; see [Development workflow](how-to-contribute--development-workflow).
