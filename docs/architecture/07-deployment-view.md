# 7. Deployment view

## Build and run

| Task                        | Command                                                 | Source                              |
| --------------------------- | ------------------------------------------------------- | ----------------------------------- |
| Install                     | `npm install` (CI uses `npm ci`)                        | README, `.github/workflows/ci.yml`  |
| Development server          | `npm run dev` (port 3000)                               | `package.json`, README              |
| Production build and server | `npm run build` then `npm start`                        | `package.json`                      |
| Lint and format check       | `npm run lint`                                          | `package.json`, `eslint.config.mjs` |
| Type check                  | `npm run typecheck`                                     | `package.json`                      |
| Unit and component tests    | `npm test`                                              | `vitest.config.mts`                 |
| E2E tests                   | `npm run test:e2e` (builds first, then runs Playwright) | `playwright.config.ts`              |
| Screenshots                 | `npm run screenshots`                                   | `e2e/screenshots.spec.ts`           |

No Dockerfile, compose file or Vercel configuration file is in the repository. The live demo is hosted on Vercel, as stated in the README and ARCHITECTURE.md. The hosting settings are not in the repository, so the Vercel project configuration is unverified.

## Environment variables

Only names are listed. Values are not stored in the repository.

| Name               | Read in                                          | Effect                                                                                                                             |
| ------------------ | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| `NEXT_PUBLIC_DEMO` | `src/features/order-tracking/data/simulation.ts` | When set to `off`, the demo switcher is hidden and the simulate parameter is ignored. Any other value, or no value, keeps demo on. |
| `BASE_URL`         | `playwright.config.ts`                           | Runs E2E tests against a deployed site instead of a local build                                                                    |
| `CI`               | `playwright.config.ts`                           | Enables retries, CI reporters and `forbidOnly` in Playwright                                                                       |
| `SCREENSHOTS`      | `playwright.config.ts`                           | Includes the `@screens` tagged tests when set                                                                                      |

The variable `NEXT_PUBLIC_DEMO` has the `NEXT_PUBLIC_` prefix. Next.js normally inlines such variables at build time (inferred from the prefix convention). This means a change needs a new build.

## Continuous integration

`.github/workflows/ci.yml` runs on pushes to `main` and on every pull request. It has two jobs. The README says CI runs "on every push". That differs from the workflow file, and the difference is listed in the [traceability gaps](../requirements/traceability-matrix.md#gaps).

```mermaid
flowchart LR
    Push["Push to main or pull request"] --> Quality["Job quality: npm ci, lint, typecheck, unit tests"]
    Push --> E2E["Job e2e: npm ci, Playwright install, build, Playwright tests"]
    E2E --> Report["On failure: upload playwright-report, kept 7 days"]
```

Node version comes from `.nvmrc`. Concurrency cancels older runs on the same ref.

## Runtime environment

- Server: Next.js runs the prerendered pages. Known order pages are generated at build time. Unknown IDs return 404.
- Client: the browser runs the resolved data code and stores customer actions in localStorage.
- Fonts: Inter, loaded with the next/font/google loader in `src/app/layout.tsx`.
