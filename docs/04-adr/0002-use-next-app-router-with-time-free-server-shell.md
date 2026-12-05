---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Use Next.js App Router with a time-free server shell

## Context and Problem Statement

The screen shows times relative to "now", such as "Arriving tomorrow". Server-rendered HTML built at one time and hydrated later can show different text on the server and in the browser. The app is a mobile customer page that the README says is deployed on Vercel. Its routes are a fixed set of orders plus an order list, and each route must return a real HTTP 404 for an unknown ID. The dependency manifest pins Next.js 16.3.6 and React 19.2.8.

## Decision Drivers

- An unknown order ID must return a real HTTP 404 (README).
- The server HTML and the first client render must match for time-relative text.
- Known orders should paint quickly.

## Considered Options

- Next.js App Router with a time-free server shell (chosen)
- Pure client-side single-page app
- Server-render the time-relative data

## Decision Outcome

Chosen option: "Next.js App Router with a time-free server shell", because `dynamicParams = false` gives a real 404 for unknown IDs, and because keeping time-relative data out of the server HTML avoids hydration mismatches.

### Consequences

- Good, because unknown order IDs return a real 404 through Next.js.
- Good, because known orders are prerendered, so the shell is fast.
- Good, because the hydration rule is explicit and tested: the E2E fixture fails a test on hydration console errors.
- Bad, because the first paint shows a skeleton, and data appears after about 650 ms of mock latency.
- Bad, because Next.js 16 has breaking changes against older versions, as `AGENTS.md` warns.

### Confirmation

`src/app/orders/[id]/page.tsx` sets `dynamicParams = false` and provides `generateStaticParams`. `e2e/fixtures.ts` fails a test on hydration console errors. A change that reads the time in a server component would break the hydration rule, and review should reject it. Lint rule R2 limits where time is read, but it does not cover server components directly.

## Pros and Cons of the Options

### Pure client-side single-page app

- Good, because there are no server rendering concerns (inferred).
- Good, because deployment is simple (inferred).
- Bad, because there is no real 404 for unknown IDs without extra work (inferred from the README requirement).

### Server-render the time-relative data

- Good, because the content is ready on first paint.
- Bad, because the HTML depends on the build or request time, so the client can show different text and cause hydration mismatches.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `package.json`, `src/app/orders/[id]/page.tsx`, `src/app/layout.tsx`, `e2e/fixtures.ts`, `ARCHITECTURE.md`. The date is the first commit that adds `package.json` with Next.js (2026-09-23). The original reasoning was not recorded; points marked (inferred) are reconstructed.
