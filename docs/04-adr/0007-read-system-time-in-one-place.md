---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Read system time in one place and pass now into the domain

## Context and Problem Statement

The screen shows times relative to "now", such as "5 days late", and the fixtures are offsets from the current time. Tests must give the same result on every run, and the server HTML must not depend on the time of the request (see [ADR-0002](0002-use-next-app-router-with-time-free-server-shell.md)). If any code reads the system clock directly, results change from run to run and between server and browser. Where should the code read the time?

## Decision Drivers

- Tests must be deterministic.
- Server and client must not disagree about time-relative text.
- The domain must stay pure (see [ADR-0003](0003-derive-ui-from-pure-tracking-view-model.md)).

## Considered Options

- Only `src/lib/clock.ts` reads the system time, and every other function receives `now` (chosen)
- Read the system time wherever it is needed
- Use fake timers in every test and leave the code unchanged

## Decision Outcome

Chosen option: "Only `src/lib/clock.ts` reads the system time, and every other function receives `now`", because pure functions that take `now` are deterministic in tests, and ESLint can block direct clock reads in the rest of the code.

### Consequences

- Good, because tests pin time by passing `now` or by spying on `clock.now`, and the results are stable.
- Good, because ESLint blocks `Date.now()` and argument-less `new Date()` outside the clock module.
- Good, because the test runners set the time zone to America/New_York, so a formatter that forgets Asia/Dhaka fails.
- Bad, because every time-dependent function needs a `now` argument, and the hook layer must supply it.

### Confirmation

`src/lib/clock.ts` is the only file that calls `Date.now()`. The lint rules in `eslint.config.mjs` (the `no-restricted-syntax` selectors for `Date.now` and argument-less `new Date()`) enforce the rule when `npm run lint` runs. `src/features/order-tracking/domain/derive-tracking-view.test.ts` contains a determinism test. The time zone is set in `vitest.config.mts` and `playwright.config.ts`.

## Pros and Cons of the Options

### Read the system time wherever it is needed

- Good, because there is no extra argument to pass (inferred).
- Bad, because results change between runs and between the server and the browser (inferred).

### Use fake timers in every test and leave the code unchanged

- Good, because the production code stays as it is (inferred).
- Bad, because the server and client can still disagree, and every test must remember to set the timers (inferred).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `src/lib/clock.ts`, `src/lib/hooks/useNow.ts`, `eslint.config.mjs`, `vitest.config.mts`, `playwright.config.ts`, `src/features/order-tracking/domain/derive-tracking-view.ts`, `ARCHITECTURE.md` (rule R2). The date is the first commit that adds the lint rules and the clock rule (2026-09-23). This record was not in the repository before 2026-12-05; it is written now because the rule is visible in the code. The original reasoning was not recorded; points marked (inferred) are reconstructed.
