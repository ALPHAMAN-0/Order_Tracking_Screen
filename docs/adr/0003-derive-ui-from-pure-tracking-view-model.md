# ADR-0003: Derive the screen from a pure view model

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

An order can be on track, late, severely late, preparing, delivered, under investigation or cancelled. Each state needs different copy, colours, sections and actions. If components read raw order fields and branch on status strings, the business rules spread across many JSX files and become hard to test. The rules also depend on the current time, which must be controlled in tests.

## Decision

We use one pure function, `deriveTrackingView({ order, now, clientState })` in `src/features/order-tracking/domain/derive-tracking-view.ts`, that returns a `TrackingViewModel`. Components render the view model and do not branch on status. The domain folder has no React, Next or browser imports (ESLint rule R1). UI files may import only view-model types and hooks (rule R3).

## Alternatives Considered

### Alternative 1: Business logic inside components

- **Pros**: Fewer files at first.
- **Cons**: Rules are duplicated and hard to test. Each new state adds branches to many components.
- **Why not**: The architecture rules R3 and R4 forbid it. (from ARCHITECTURE.md)

### Alternative 2: A state-machine library

- **Pros**: Explicit states and transitions.
- **Cons**: A new dependency for a small set of states.
- **Why not**: The repository keeps runtime dependencies to a minimum (README). (inferred)

## Consequences

### Positive

- The domain is unit-tested without rendering (for example `src/features/order-tracking/domain/derive-tracking-view.test.ts`).
- Components are simple. A section appears only when its view-model field exists (rule R4).
- The same function feeds the order list and the tracking screen.

### Negative

- Every new screen section needs a field in the view model, a derivation and a component.

### Risks

- The view model can grow large. The status precedence list in ARCHITECTURE.md must be kept in step with `resolveStatus` in `src/features/order-tracking/domain/status.ts`.
