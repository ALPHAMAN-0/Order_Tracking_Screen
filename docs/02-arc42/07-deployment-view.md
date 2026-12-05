# 7. Deployment view

This section says how the app is built, run and deployed. The deployment diagram is in [C4 Deployment](../03-c4-model/05-deployment.md).

## Build and run

| Task                        | Command                                                                   | Source                                    |
| --------------------------- | ------------------------------------------------------------------------- | ----------------------------------------- |
| Install                     | `npm install` (CI uses `npm ci`)                                          | README, `.github/workflows/ci.yml`        |
| Development server          | `npm run dev` (port 3000 by default)                                      | `package.json`, README                    |
| Production build and server | `npm run build`, then `npm start`                                         | `package.json`                            |
| Lint and format check       | `npm run lint` (ESLint and Prettier)                                      | `package.json`, `eslint.config.mjs`       |
| Type check                  | `npm run typecheck`                                                       | `package.json`                            |
| Unit and component tests    | `npm test` (Vitest)                                                       | `vitest.config.mts`                       |
| E2E tests                   | `npm run test:e2e` (builds first, then runs Playwright at 360 and 430 px) | `playwright.config.ts`                    |
| Screenshots                 | `npm run screenshots` (regenerates `docs/screenshots/`)                   | `package.json`, `e2e/screenshots.spec.ts` |
| All checks                  | `npm run verify`                                                          | `package.json`                            |

The commands are listed here from the manifests and the README. They were not run for this documentation.

## Where it runs

- **Local:** a developer runs `npm run dev`, or builds with `npm run build` and serves with `npm start`.
- **Hosted demo:** the README and `ARCHITECTURE.md` say the live demo is hosted on Vercel. The repository has no Vercel configuration file, and the hosting settings are not in the repository, so the hosting setup is unverified.
- **Continuous integration:** GitHub Actions (see below).

No Dockerfile, compose file or Procfile is in the repository.

## Environments

| Environment            | How it is reached                                                | Evidence                  |
| ---------------------- | ---------------------------------------------------------------- | ------------------------- |
| Local development      | `http://localhost:3000` with `npm run dev`                       | README, `package.json`    |
| Local production build | Port 3100 in the E2E configuration, or the port `npm start` uses | `playwright.config.ts`    |
| Hosted demo            | Public URL on the hosting platform (not recorded here)           | README, `ARCHITECTURE.md` |

## Environment variables

Only names are listed. Values are never stored in the repository.

| Name               | Read in                                          | Required | Purpose                                                                                                                                |
| ------------------ | ------------------------------------------------ | -------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `NEXT_PUBLIC_DEMO` | `src/features/order-tracking/data/simulation.ts` | No       | When set to `off`, the demo switcher is hidden and the simulate parameter is ignored. Any other value, or no value, keeps the demo on. |
| `BASE_URL`         | `playwright.config.ts`                           | No       | Runs the E2E tests against a deployed site instead of a local build                                                                    |
| `CI`               | `playwright.config.ts`                           | No       | Enables retries, the CI reporters and `forbidOnly` in Playwright                                                                       |
| `SCREENSHOTS`      | `playwright.config.ts`                           | No       | Includes the `@screens` tagged tests when set                                                                                          |

`NEXT_PUBLIC_DEMO` has the `NEXT_PUBLIC_` prefix. Next.js inlines such variables at build time (inferred from the prefix convention), so a change needs a new build. Because the demo is on when the variable is unset, see [risk RK-1](11-risks-and-technical-debt.md).

## Continuous integration

`.github/workflows/ci.yml` runs on pushes to `main` and on every pull request. It has two jobs. The README says CI runs "on every push", which differs from the workflow file. The difference is listed in the [RTM gaps](../05-rtm/README.md#gaps).

```mermaid
flowchart LR
    Push["Push to main, or a pull request"] --> Quality["Job quality: npm ci, lint, typecheck, unit tests"]
    Push --> E2E["Job e2e: npm ci, Playwright install, build, Playwright tests"]
    E2E --> Report["On failure: upload playwright-report, kept 7 days"]
```

Node version comes from `.nvmrc`. Concurrency cancels older runs on the same ref.

## Runtime environment

- **Server:** Next.js serves the prerendered pages. Known order pages are generated at build time. Unknown IDs return 404.
- **Browser:** the browser runs the resolved data code and stores customer actions in localStorage.
- **Fonts:** Inter, loaded with `next/font/google` in `src/app/layout.tsx`. The font is fetched at build time, not by the browser.

**Evidence:** `package.json`, `.nvmrc`, `.github/workflows/ci.yml`, `playwright.config.ts`, `src/app/layout.tsx`, `src/features/order-tracking/data/simulation.ts`, `README.md`
