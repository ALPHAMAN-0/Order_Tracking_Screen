# Requirements traceability matrix

**Last updated:** 2026-12-05 (reconstructed from the code by reading source files. The tests were not run.)

## Where the requirements came from

- **Original brief**: `AI_PROMPT_HISTORY.md` records the first task prompt. It asks for a clear delivery timeline, current status, estimated delivery, order summary, support contact, loading, empty and error states, 360 to 430 px layout, and handling of a delayed order, a delivered-but-not-received order and a tracking-not-yet-available order.
- **README**: `README.md` lists the situations, the edge-state rationale, accessibility rules and known limitations.
- **Architecture rules**: `ARCHITECTURE.md` and `CLAUDE.md` list rules R1 to R10 and time and currency rules.
- **Inferred from code**: a few requirements exist only in the code. Each is marked `Inferred from code`.

Requirement IDs: `FR-` for functional and `NFR-` for non-functional.

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code exists and the repository has a test or check for it, or the requirement is simple and visible in the code. |
| Partial | The code exists but part of the requirement is missing or not tested. |
| Not implemented | Described in a document but missing from the code. |
| Unverified | Cannot be decided by reading the code. |

Note: "Implemented" here means the code exists. The test files listed were not run for this document.

## Functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | Show the current order status as a status pill, a plain headline and a one-line explanation | README, `AI_PROMPT_HISTORY.md` | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-derive-ui-from-pure-tracking-view-model.md) | `src/features/order-tracking/domain/derive-tracking-view.ts`, `src/features/order-tracking/ui/StatusHero.tsx` | `src/features/order-tracking/domain/derive-tracking-view.test.ts`, `e2e/scenarios.spec.ts` | Implemented |
| FR-02 | Show a 5-step delivery timeline (placed, processing, shipped, out for delivery, delivered) with done, current and upcoming steps | `AI_PROMPT_HISTORY.md`, README | [§5](../architecture/05-building-block-view.md), [ADR-0003](../adr/0003-derive-ui-from-pure-tracking-view-model.md) | `src/features/order-tracking/domain/timeline.ts`, `src/features/order-tracking/ui/DeliveryTimeline.tsx` | `src/features/order-tracking/ui/DeliveryTimeline.test.tsx`, `src/features/order-tracking/domain/derive-tracking-view.test.ts` | Implemented |
| FR-03 | Show the estimated delivery window, and a carrier-revised window with the original date struck through | `AI_PROMPT_HISTORY.md`, README | [§5](../architecture/05-building-block-view.md) | `src/features/order-tracking/domain/derive-tracking-view.ts`, `src/features/order-tracking/ui/EtaCard.tsx` | `src/features/order-tracking/domain/derive-tracking-view.test.ts` | Implemented |
| FR-04 | Show an order and product summary, and a details sheet with items, price breakdown, payment and address | `AI_PROMPT_HISTORY.md` | [§5](../architecture/05-building-block-view.md) | `src/features/order-tracking/domain/order-summary.ts`, `src/features/order-tracking/ui/OrderSummaryCard.tsx`, `src/features/order-tracking/ui/sheets/OrderDetailsSheet.tsx` | `e2e/flows.spec.ts` | Implemented |
| FR-05 | Let the customer contact support from the header, the support card and the action bar, with phone and email links and an in-app mock chat | `AI_PROMPT_HISTORY.md`, README | [§5](../architecture/05-building-block-view.md) | `src/features/order-tracking/domain/support.ts`, `src/features/order-tracking/ui/sheets/SupportSheet.tsx`, `src/features/order-tracking/ui/sheets/MockChat.tsx`, `src/features/order-tracking/ui/SupportCard.tsx` | `src/features/order-tracking/domain/support.test.ts`, `src/features/order-tracking/domain/derive-tracking-view.test.ts`, `e2e/flows.spec.ts` | Implemented |
| FR-06 | Handle a delayed order: amber for 1 to 2 days late, red for 3 or more days, with a delay banner and any new estimate | `AI_PROMPT_HISTORY.md`, README | [§6](../architecture/06-runtime-view.md), [§8](../architecture/08-crosscutting-concepts.md) | `src/features/order-tracking/domain/status.ts`, `src/features/order-tracking/domain/constants.ts`, `src/features/order-tracking/ui/DelayBanner.tsx` | `src/features/order-tracking/domain/derive-tracking-view.test.ts`, `e2e/scenarios.spec.ts` | Implemented |
| FR-07 | Offer refund or cancel for a severely late order, behind a confirmation step, and show a cancellation banner after the request | README | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-keep-customer-state-per-order-on-device.md) | `src/features/order-tracking/domain/flows.ts`, `src/features/order-tracking/ui/sheets/RefundCancelSheet.tsx`, `src/features/order-tracking/hooks/useTrackingScreen.ts` | `src/features/order-tracking/domain/flows.test.ts`, `e2e/flows.spec.ts` | Implemented |
| FR-08 | Handle a delivered parcel that was not received: show proof of delivery, run a 3-step report flow that returns a case reference, and show "Investigation open" on the device | `AI_PROMPT_HISTORY.md`, README | [§6](../architecture/06-runtime-view.md), [ADR-0005](../adr/0005-keep-customer-state-per-order-on-device.md) | `src/features/order-tracking/domain/flows.ts`, `src/features/order-tracking/ui/ProofOfDelivery.tsx`, `src/features/order-tracking/ui/sheets/MissingPackageFlow.tsx`, `src/features/order-tracking/data/client-state-store.ts` | `src/features/order-tracking/domain/flows.test.ts`, `e2e/flows.spec.ts` | Implemented |
| FR-09 | Handle an order with no carrier scan: "Preparing your order", an explanation, the expected window kept, and a "taking longer than usual" notice after 48 hours | `AI_PROMPT_HISTORY.md`, README | [§6](../architecture/06-runtime-view.md) | `src/features/order-tracking/domain/status.ts`, `src/features/order-tracking/domain/derive-tracking-view.ts`, `src/features/order-tracking/ui/TrackingPendingCard.tsx` | `src/features/order-tracking/domain/derive-tracking-view.test.ts` | Implemented |
| FR-10 | Let the customer turn alerts on or off per order, and keep the setting after a reload | README | [ADR-0005](../adr/0005-keep-customer-state-per-order-on-device.md) | `src/features/order-tracking/ui/NotifyToggle.tsx`, `src/features/order-tracking/hooks/useTrackingScreen.ts`, `src/features/order-tracking/data/client-state-store.ts` | `e2e/flows.spec.ts` | Implemented |
| FR-11 | Show a "My orders" list grouped into in-progress and delivered orders, with a loading skeleton and an empty state | Inferred from code | [§5](../architecture/05-building-block-view.md), [§6](../architecture/06-runtime-view.md) | `src/features/order-tracking/hooks/useOrdersList.ts`, `src/features/order-tracking/ui/orders/OrdersScreen.tsx`, `src/features/order-tracking/ui/orders/OrderListItem.tsx`, `src/features/order-tracking/ui/states/EmptyState.tsx` | `e2e/scenarios.spec.ts`, `e2e/states.spec.ts` | Implemented |
| FR-12 | Show loading and error states: a skeleton announced to screen readers, and a friendly error with Try again that recovers, with support still reachable | `AI_PROMPT_HISTORY.md` | [§8](../architecture/08-crosscutting-concepts.md) | `src/features/order-tracking/hooks/useRequest.ts`, `src/features/order-tracking/ui/states/TrackingSkeleton.tsx`, `src/features/order-tracking/ui/states/ErrorState.tsx`, `src/features/order-tracking/data/mock-order-repository.ts` | `e2e/states.spec.ts` | Implemented |
| FR-13 | Return a real HTTP 404 for an unknown order ID, with a way back | README | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0002](../adr/0002-use-next-app-router-with-time-free-server-shell.md) | `src/app/orders/[id]/page.tsx` (sets `dynamicParams = false`), `src/app/not-found.tsx`, `src/features/order-tracking/ui/states/NotFoundState.tsx` | None (no automated test for a real 404; the E2E test covers only the simulated not-found state) | Implemented |
| FR-14 | Provide a reviewer demo switcher to jump between six scenarios, force loading, error, not-found and empty states, and reset device data | README, `src/features/demo/DemoSwitcher.tsx` (comment: "Evaluator-only") | [§5](../architecture/05-building-block-view.md), [§11](../architecture/11-risks-and-technical-debt.md) (RK-1) | `src/features/demo/DemoSwitcher.tsx`, `src/features/order-tracking/data/scenarios.ts`, `src/features/order-tracking/data/simulation.ts` | `e2e/states.spec.ts`, `e2e/flows.spec.ts` | Implemented |
| FR-15 | Show all dates, times and amounts in Asia/Dhaka time and in taka | README, `CLAUDE.md` | [§8](../architecture/08-crosscutting-concepts.md) | `src/features/order-tracking/domain/format.ts`, `src/features/order-tracking/domain/time.ts` | `src/features/order-tracking/domain/format.test.ts`, `src/features/order-tracking/domain/time.test.ts` | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| NFR-01 | Work at 360 to 430 px widths, with no horizontal overflow | `AI_PROMPT_HISTORY.md`, README | [§2](../architecture/02-architecture-constraints.md), [§10](../architecture/10-quality-requirements.md) | `src/app/layout.tsx`, `src/app/globals.css` | `e2e/flows.spec.ts` (the 360 and 430 px projects in the Playwright config) | Implemented |
| NFR-02 | Meet WCAG 2.2 AA: axe checks, focus return after sheets, and a semantic timeline | README, `AI_PROMPT_HISTORY.md` | [§8](../architecture/08-crosscutting-concepts.md) | `src/components/ui/BottomSheet.tsx`, `src/features/order-tracking/ui/DeliveryTimeline.tsx` | `e2e/a11y.spec.ts`, `src/components/ui/BottomSheet.test.tsx` | Implemented |
| NFR-03 | Make time-dependent results deterministic: only the clock module reads the system time, and tests run in a New York time zone | `ARCHITECTURE.md` (rule R2), `CLAUDE.md` | [§8](../architecture/08-crosscutting-concepts.md), [§10](../architecture/10-quality-requirements.md) | `src/lib/clock.ts`, `eslint.config.mjs` | `src/features/order-tracking/domain/derive-tracking-view.test.ts` (determinism test), `vitest.config.mts` | Implemented |
| NFR-04 | Keep the domain free of framework code, and let UI read only view models (rules R1 and R3) | `ARCHITECTURE.md`, `CLAUDE.md` | [§4](../architecture/04-solution-strategy.md), [ADR-0003](../adr/0003-derive-ui-from-pure-tracking-view-model.md) | `eslint.config.mjs`, `src/features/order-tracking/domain/view-model.ts` | None (no automated test. The ESLint rules run in `npm run lint`, not in a test.) | Implemented |
| NFR-05 | Avoid hydration mismatches: the server renders a time-free shell and the client resolves time-relative data | ARCHITECTURE.md, README | [§6](../architecture/06-runtime-view.md), [ADR-0002](../adr/0002-use-next-app-router-with-time-free-server-shell.md) | `src/app/orders/[id]/page.tsx`, `src/features/order-tracking/hooks/useTrackingScreen.ts`, `src/lib/hooks/useNow.ts` | `e2e/fixtures.ts` (the E2E fixture fails tests on hydration errors) | Implemented |
| NFR-06 | Keep the app working when browser storage is blocked or full | README, `src/lib/storage.ts` comments | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0005](../adr/0005-keep-customer-state-per-order-on-device.md) | `src/lib/storage.ts` | `src/lib/storage.test.ts` | Implemented |
| NFR-07 | Respect reduced motion for sheet transitions | README | [§8](../architecture/08-crosscutting-concepts.md) | `src/lib/hooks/useReducedMotion.ts`, `src/components/ui/BottomSheet.tsx` | `e2e/a11y.spec.ts` | Implemented |
| NFR-08 | Support light and dark themes | README | [§8](../architecture/08-crosscutting-concepts.md) | `src/app/globals.css`, `src/app/layout.tsx` | `e2e/a11y.spec.ts` (dark mode test) | Implemented |

## Coverage summary

- Total requirements: 23 (15 FR, 8 NFR).
- With an automated test path: 21 (14 FR, 7 NFR).
- Without an automated test: 2 (FR-13, NFR-04).
- Partial: 0. Not implemented: 0. Unverified: 0.
- Tests were counted from file names and test names. The tests were not run. The static count of `it(` and `test(` calls is 56 unit tests and 20 top-level E2E tests. The README states 78 Vitest tests.

## Gaps

### Requirements without an automated test

- **FR-13**: the real 404 for unknown order IDs has no test. The E2E test covers only `?simulate=notfound`, which returns HTTP 200 (README known limitation).
- **NFR-04**: the layer rules (R1 and R3) are enforced only by ESLint at lint time. No test checks them.

### Documented behaviour missing or different from the code

- **CI trigger**: README says "CI (GitHub Actions) runs lint, typecheck, unit tests and E2E on every push". `.github/workflows/ci.yml` runs on pushes to `main` and on pull requests. Pushes to other branches do not run CI unless a pull request is open.
- **Test count**: README says 78 Vitest tests. The static count is 56 unit tests. The number was not checked by running the suite.
- **Production demo controls**: the README describes the Demo button as a reviewer tool. The switcher is rendered from the root layout, and is hidden only when `NEXT_PUBLIC_DEMO` is `off`. See RK-1 in [§11](../architecture/11-risks-and-technical-debt.md).
- **Hosting**: README and ARCHITECTURE.md say the app is deployed on Vercel. The repository has no Vercel configuration file. The hosting setup is unverified.
