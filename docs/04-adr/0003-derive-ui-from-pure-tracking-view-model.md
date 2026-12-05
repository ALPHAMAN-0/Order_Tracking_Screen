---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Derive the screen from a pure view model

## Context and Problem Statement

An order can be on track, late, severely late, preparing, delivered, under investigation or cancelled. Each state needs different copy, colours, sections and actions. If components read raw order fields and branch on status strings, the business rules spread across many JSX files and become hard to test. The rules also depend on the current time, which must be controlled in tests. How should the screen get its content from the order data?

## Decision Drivers

- Business rules must be testable without rendering.
- One screen must serve every order state.
- The same rules must feed the order list and the tracking screen.

## Considered Options

- One pure view model, `deriveTrackingView`, rendered by thin components (chosen)
- Business logic inside components
- A state-machine library

## Decision Outcome

Chosen option: "One pure view model, `deriveTrackingView`", because the rules are then unit-tested without rendering, components only lay out what the view model says, and ESLint rules R1 and R3 keep the layers apart.

### Consequences

- Good, because the domain is unit-tested without rendering (for example `src/features/order-tracking/domain/derive-tracking-view.test.ts`).
- Good, because components are simple: a section appears only when its view-model field exists (rule R4).
- Good, because the same function feeds the order list and the tracking screen.
- Bad, because every new screen section needs a field in the view model, a derivation and a component.

### Confirmation

ESLint rule R1 forbids React, Next and browser imports in `src/features/order-tracking/domain/**`. Rule R3 limits UI imports to view-model types and hooks. Review checks that new status rules are added in `src/features/order-tracking/domain/status.ts` and the view model is changed in `src/features/order-tracking/domain/view-model.ts`.

## Pros and Cons of the Options

### Business logic inside components

- Good, because there are fewer files at first (inferred).
- Bad, because the rules are duplicated and hard to test. Each new state adds branches to many components (inferred).
- Bad, because the architecture rules R3 and R4 forbid it (from `ARCHITECTURE.md`).

### A state-machine library

- Good, because states and transitions are explicit (inferred).
- Bad, because it adds a dependency for a small set of states (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/features/order-tracking/domain/derive-tracking-view.ts`, `src/features/order-tracking/domain/status.ts`, `src/features/order-tracking/domain/view-model.ts`, `eslint.config.mjs`, `ARCHITECTURE.md`. The date is the first commit that adds `derive-tracking-view.ts` (2026-09-23). The status precedence list in `ARCHITECTURE.md` must match `resolveStatus` in `src/features/order-tracking/domain/status.ts`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
