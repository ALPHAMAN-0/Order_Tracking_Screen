# ADR-0006: Use no state management or UI component library

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The screen needs a shared clock, persisted per-order state and modal sheets. The app is small, with a few screens and about six sheets. The README lists the runtime dependencies as lucide-react, clsx and tailwind-merge only. Dependencies are a cost for security review and upgrades.

## Decision

We use React built-ins and the platform. `useSyncExternalStore` drives the clock (`src/lib/hooks/useNow.ts`) and the storage subscription (`src/lib/storage.ts`). Modals are native `<dialog>` elements in `src/components/ui/BottomSheet.tsx`. Styling uses Tailwind CSS v4 (`src/app/globals.css`). No global state library or component kit is used.

## Alternatives Considered

### Alternative 1: A state library such as Redux or Zustand

- **Pros**: Familiar patterns and devtools.
- **Cons**: Extra dependency and boilerplate for state that is mostly derived.
- **Why not**: Most state is derived from the repository and the clock. (inferred)

### Alternative 2: A component kit such as Material UI or shadcn

- **Pros**: Ready-made components.
- **Cons**: Large dependency and styling conflicts with the custom design.
- **Why not**: The README says the design is custom. (inferred)

## Consequences

### Positive

- Few runtime dependencies to audit and upgrade.
- Native `<dialog>` gives focus handling and Escape-to-close without a library.

### Negative

- The team writes its own primitives (`src/components/ui/`). Each needs accessibility tests.

### Risks

- Custom primitives can miss accessibility details. Axe tests in `e2e/a11y.spec.ts` reduce this risk.
