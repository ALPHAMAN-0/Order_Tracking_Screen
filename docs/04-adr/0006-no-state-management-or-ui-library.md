---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Use no state management or UI component library

## Context and Problem Statement

The screen needs a shared clock, persisted per-order state and modal sheets. The app is small, with a few screens and about six sheets. The README lists the runtime dependencies as `lucide-react`, `clsx` and `tailwind-merge` only. Every dependency is a cost for security review and upgrades. Should the app add a state library or a component kit?

## Decision Drivers

- Few runtime dependencies to audit and upgrade.
- Most state is derived from the repository and the clock.
- The design is custom.

## Considered Options

- React built-ins and the platform (chosen)
- A state library such as Redux or Zustand
- A component kit such as Material UI or shadcn

## Decision Outcome

Chosen option: "React built-ins and the platform", because `useSyncExternalStore` covers the clock and the storage subscription, native `<dialog>` covers the modal sheets, and Tailwind CSS covers styling, so no extra library is needed.

### Consequences

- Good, because there are few runtime dependencies to audit and upgrade.
- Good, because native `<dialog>` gives focus handling and Escape-to-close without a library.
- Bad, because the team writes its own primitives in `src/components/ui/`, and each needs accessibility tests.

### Confirmation

`package.json` lists three runtime dependencies besides React and Next.js: `clsx`, `lucide-react` and `tailwind-merge`. `src/lib/hooks/useNow.ts` and `src/lib/storage.ts` use `useSyncExternalStore`. `src/components/ui/BottomSheet.tsx` uses a native `<dialog>`. A new runtime dependency for state or UI needs a new ADR.

## Pros and Cons of the Options

### A state library such as Redux or Zustand

- Good, because it has familiar patterns and developer tools (inferred).
- Bad, because it adds a dependency and boilerplate for state that is mostly derived (inferred).

### A component kit such as Material UI or shadcn

- Good, because it provides ready-made components (inferred).
- Bad, because it is a large dependency and can conflict with the custom design (inferred from the README statement that the design is custom).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `package.json`, `src/lib/hooks/useNow.ts`, `src/lib/storage.ts`, `src/components/ui/BottomSheet.tsx`, `src/app/globals.css`, `README.md`. The date is the first commit that adds `package.json` (2026-09-23). The original reasoning was not recorded; points marked (inferred) are reconstructed. The custom primitives are checked by `e2e/a11y.spec.ts`.
