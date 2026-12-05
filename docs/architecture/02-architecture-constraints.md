# 2. Architecture constraints

## Technical constraints

| Constraint                                                                                                                                     | Source                                                                         |
| ---------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Node.js 22 (`.nvmrc` and `engines` in `package.json`)                                                                                          | `.nvmrc`, `package.json`                                                       |
| Next.js 16 App Router (version 16.3.6 pinned in `package.json`). AGENTS.md warns that Next 16 has breaking changes against older versions.     | `package.json`, `AGENTS.md`                                                    |
| React 19.2.8                                                                                                                                   | `package.json`                                                                 |
| TypeScript in strict mode, kept on the 5.x line. Do not upgrade to TypeScript 7, because the Next and ESLint tooling needs the JavaScript API. | `tsconfig.json`, `CLAUDE.md`                                                   |
| Tailwind CSS v4 through the Tailwind PostCSS plugin. Theme tokens live in `src/app/globals.css`.                                               | `postcss.config.mjs`, `package.json`                                           |
| No backend. All order data comes from a mock repository.                                                                                       | `ARCHITECTURE.md`, `src/features/order-tracking/data/mock-order-repository.ts` |
| Widths of 360 to 430 px are the design target. The layout column is capped at 430 px.                                                          | README, `src/app/layout.tsx`                                                   |
| Dates and money are formatted for Asia/Dhaka. Tests run in a New York time zone to prove it.                                                   | `vitest.config.mts`, `playwright.config.ts`, rule R8                           |
| Only `src/lib/clock.ts` reads the system time.                                                                                                 | Rule R2, `eslint.config.mjs`                                                   |
| Runtime dependencies are limited to lucide-react, clsx and tailwind-merge (plus React and Next).                                               | README, `package.json`                                                         |
| Fixtures are relative to "now". Dates must not be hard-coded.                                                                                  | `CLAUDE.md`                                                                    |

## Organisational and convention constraints

- Layering rules R1 to R10 are written in `ARCHITECTURE.md` and enforced in part by `eslint.config.mjs`.
- File naming: PascalCase for components, camelCase with a `use` prefix for hooks, kebab-case for domain and data modules, tests next to the code as `*.test.ts(x)` (`ARCHITECTURE.md`).
- Every customer-visible string, date and amount is produced in `src/features/order-tracking/domain`. Components only lay them out (`CLAUDE.md`).
- The design source is `UI Degine.pen` in the repository root. It is an encrypted design file and was not read for this documentation (inferred: it is a design file, the README does not mention it).
- Verification commands: `npm run lint`, `npm run typecheck`, `npm test`, `npm run test:e2e`, and `npm run verify` for all of them (`package.json`).
- Docs must change in the same pull request as the code (see [docs index](../README.md)).

## Legal and content constraints

- All people, stores and carriers in the data are fictional. The README and the screen footer say so.
- Support phone numbers use an unallocated prefix and the email uses the reserved `.example` domain (`src/features/order-tracking/domain/constants.ts`).
- No personal data is stored by the code. Saved actions are kept in the browser's localStorage only.
