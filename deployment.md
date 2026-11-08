# Deployment

GitHub Pages publishes a prepared static artifact from `main`. Deployment needs no application build, package installation, backend or deployment secret. It runs independently of the E2E workflow (`.github/workflows/deploy.yml`, `.github/workflows/e2e.yml`).

## Setup and triggers

A repository administrator selects **GitHub Actions** under **Settings → Pages → Build and deployment**. The workflow does not enable Pages itself. The expected site is **https://vmj000.github.io/todomvc-vanilla-js/**; the deployment environment reports the actual URL (`docs/deployment.md`).

Automatic deployment runs on `main` pushes changing `index.html`, `styles.css`, files under `js/`, or `.github/workflows/deploy.yml`. Manual dispatch is available, but only the `main` ref can publish. There is no pull-request deployment trigger.

## Artifact boundary

The build job copies this allowlisted set into a runner-temporary site directory:

- `index.html`
- `styles.css`
- JavaScript files directly inside `js/`, selected by the workflow's glob

Currently those modules are `js/app.js`, `js/controller.js`, `js/model.js`, `js/storage.js` and `js/view.js`. Tests, documentation, installed packages, Git metadata and environment files are not copied. This packaging selection is broader than the development server's fixed seven-file set if new direct modules are added (`.github/workflows/deploy.yml`, `scripts/serve.js`).

Relative assets support the repository URL prefix. Hash filters require no server-side route fallback (`index.html`, `js/model.js`).

## Permissions and ordering

Top-level permissions are empty. Build has `contents: read`; publishing has `pages: write` and `id-token: write` and depends only on that workflow's build. The deploy job does not check out repository code. Checkout credentials are not persisted, and actions are pinned to commit SHAs. Shared deployment concurrency does not cancel an in-progress run (`.github/workflows/deploy.yml`).

Pages artifacts expire after one day; an already deployed site does not disappear when its artifact expires (`docs/deployment.md`). E2E failure artifacts instead last 14 days. Deployment does not wait for E2E success.

## Verify and recover

Recommended verification: confirm the intended `main` commit and successful workflow, load CSS/modules, add and complete a task, switch filters and reload. Local and hosted storage are separate; paths on the same hosted origin share storage.

There are no release tags or automated rollback steps configured. Recommended recovery is to identify the faulty change, create a normal revert commit on a working branch, validate it, merge through the normal process and verify the resulting deployment. Ensure the correction changes a deployment-triggering path, or manually dispatch on `main`.

See [Development workflow](how-to-contribute--development-workflow) and [Security boundaries](security).
