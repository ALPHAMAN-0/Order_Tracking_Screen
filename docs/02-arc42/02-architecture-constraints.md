# 2. Architecture constraints

## Technical constraints

| Constraint                                                                              | Background / evidence                                                                                                                      |
| --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| Node.js 22                                                                              | `.nvmrc` and the `engines` field in `package.json`                                                                                         |
| Next.js 16.3.6, App Router                                                              | Pinned in `package.json`. `AGENTS.md` warns that Next.js 16 has breaking changes against older versions.                                   |
| React 19.2.8                                                                            | `package.json`                                                                                                                             |
| TypeScript 5.x in strict mode                                                           | `tsconfig.json`; `CLAUDE.md` says do not move to TypeScript 7, because the Next.js and ESLint tooling needs the JavaScript API.            |
| Tailwind CSS v4 through the PostCSS plugin                                              | `postcss.config.mjs`, `package.json`. Theme tokens live in `src/app/globals.css`.                                                          |
| No backend                                                                              | All order data comes from a mock repository: `ARCHITECTURE.md`, `src/features/order-tracking/data/mock-order-repository.ts`.               |
| Widths of 360 to 430 px                                                                 | The design target. The layout column is capped at 430 px: README, `src/app/layout.tsx`.                                                    |
| Dates and money in Asia/Dhaka                                                           | Formatted with an explicit time zone. Tests run in a New York time zone to prove it: `vitest.config.mts`, `playwright.config.ts`, rule R8. |
| Only `src/lib/clock.ts` reads the system time                                           | Rule R2, enforced by `eslint.config.mjs`.                                                                                                  |
| Runtime dependencies: `lucide-react`, `clsx`, `tailwind-merge` (plus React and Next.js) | README, `package.json`                                                                                                                     |
| Fixtures are relative to "now"                                                          | Dates must not be hard-coded: `CLAUDE.md`, `src/features/order-tracking/data/fixtures/relative-time.ts`.                                   |

## Organisational and convention constraints

| Constraint                                      | Background / evidence                                                                                                                                                           |
| ----------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Layer rules R1 to R10                           | Written in `ARCHITECTURE.md`. Some are enforced by `eslint.config.mjs`, the rest by review.                                                                                     |
| File naming                                     | PascalCase for components, camelCase with a `use` prefix for hooks, kebab-case for domain and data modules, tests beside the code as `*.test.ts(x)`: `ARCHITECTURE.md`.         |
| Strings, dates and amounts come from the domain | `CLAUDE.md`: components only lay them out.                                                                                                                                      |
| Design source                                   | `UI Degine.pen` in the repository root is an encrypted design file. It was not read for this documentation (inferred: it is a design file, and the README does not mention it). |
| Verification commands                           | `npm run lint`, `npm run typecheck`, `npm test`, `npm run test:e2e`, and `npm run verify` for all of them (`package.json`).                                                     |
| Docs change with the code                       | The owner commits straight to `main`. Docs change in the same commit (or pull request) as the code. See the [docs-as-code guide](../01-docs-as-code/README.md).                 |

## Legal and content constraints

- The people, store and carrier in the data are fictional. The README and the screen footer say so.
- Support phone numbers use an unallocated prefix, and the support email uses a reserved domain (`src/features/order-tracking/domain/constants.ts`). The values are not copied into these docs.
- The code stores no personal data itself. Saved actions are kept in the browser's localStorage only.

**Evidence:** `package.json`, `.nvmrc`, `tsconfig.json`, `postcss.config.mjs`, `vitest.config.mts`, `playwright.config.ts`, `eslint.config.mjs`, `ARCHITECTURE.md`, `CLAUDE.md`, `AGENTS.md`, `README.md`
