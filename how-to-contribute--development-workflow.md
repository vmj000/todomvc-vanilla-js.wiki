# Development workflow

Local development serves the source directly; there is no compilation or bundling step. The branch and review sequence below is recommended, while the CI triggers describe actual configuration in `.github/workflows/e2e.yml` and `.github/workflows/deploy.yml`.

## Local loop

Use Node.js 22 or newer (`package.json`). From the repository root:

```sh
npm start
```

No package installation is needed to start the app. Open **http://127.0.0.1:3000**; `npm run dev` is the same command. Use `PORT=3001 npm start` if the default port is occupied (`scripts/serve.js`).

Recommended sequence:

1. Create a focused working branch from the intended base.
2. Reproduce the issue and add a regression test.
3. Change the relevant source modules and inspect the app locally.
4. Run the checks below and review the diff.
5. Open a pull request targeting `main`, describing results and limitations.

```sh
npm test
npm run check
npm ci
npx playwright install chromium firefox webkit
npm run test:e2e
```

Only the browser-test path requires the dependency installation. Keep port **4173** free: Playwright starts its own server and refuses reuse (`playwright.config.js`). See [Testing](how-to-contribute--testing) for targeted runs and platform limitations.

## What CI actually does

The E2E workflow runs on pushes to `main`, pull requests targeting `main`, and manual dispatch. It uses Ubuntu, Node.js 24, `npm ci`, Node tests, explicit syntax checks, browser installation and all three Playwright projects. It has read-only repository-content permission; newer runs for the same workflow/ref cancel older ones (`.github/workflows/e2e.yml`).

The Pages workflow independently prepares static assets on qualifying `main` pushes or manual dispatch. Only its own build job is a dependency of publishing; it does not wait for the E2E workflow. A successful check run is not evidence that a deployment ran, and a successful deployment is not evidence that tests passed (`.github/workflows/deploy.yml`).

No branch protection, required review policy or release-tag procedure is established by these files. The live site follows `main`, not an unmerged feature branch (`README.md`). See [Deployment](deployment) for triggers and verification.
