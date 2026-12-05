# 1. Introduction and goals

## Purpose

The Order Tracking Screen is a redesigned order tracking page for mobile. A customer can see at a glance what is happening to an order, when it will arrive, and what to do next. The same screen adapts to four situations: an order on track, a delayed order, a parcel marked delivered that was not received, and an order with no carrier scan yet. The original brief is recorded in `AI_PROMPT_HISTORY.md`, and the product summary is in the [README](../../README.md).

## Key features

- Current status as a status pill, a plain headline, a one-line explanation and a 5-step progress timeline (README, `src/features/order-tracking/domain/timeline.ts`).
- Estimated delivery window. A carrier-revised window is shown with the original date struck through (`src/features/order-tracking/ui/EtaCard.tsx`).
- Delay handling: amber for 1 to 2 days late, red for 3 or more days (`src/features/order-tracking/domain/status.ts`).
- Refund or cancel for severely late orders, behind a confirmation step (`src/features/order-tracking/domain/flows.ts`).
- Missing-parcel report that returns a case reference and shows "Investigation open" (`src/features/order-tracking/ui/sheets/MissingPackageFlow.tsx`).
- Tracking-pending state with a "taking longer than usual" notice after 48 hours.
- Order summary and a details sheet with items, price breakdown, payment and address.
- Support by phone link, email link prefilled with the order, and an in-app mock chat.
- My orders list grouped into in-progress and delivered orders.
- Loading, error, empty and not-found states.

## Quality goals

| Priority | Goal                                        | Why (source)                                                                                         |
| -------- | ------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| 1        | Status is clear at a glance                 | The brief says users found the old status hard to understand (`AI_PROMPT_HISTORY.md`).               |
| 2        | Time-relative content is correct and stable | Times are relative to "now" in Asia/Dhaka. Tests must be deterministic (`ARCHITECTURE.md`, rule R2). |
| 3        | Accessible on mobile                        | WCAG 2.2 AA is checked with axe (`e2e/a11y.spec.ts`).                                                |
| 4        | Works at 360 to 430 px widths               | Stated in the brief and the README.                                                                  |
| 5        | Data source can be swapped                  | Rule R5: a real API replaces one file (`ARCHITECTURE.md`).                                           |

## Stakeholders

| Role                   | Interest                                       | Source                                                           |
| ---------------------- | ---------------------------------------------- | ---------------------------------------------------------------- |
| Customer               | Knows the order state and next step, gets help | README                                                           |
| Reviewer or evaluator  | Uses the demo switcher to see each scenario    | `src/features/demo/DemoSwitcher.tsx` (comment: "Evaluator-only") |
| Repository maintainers | Change and extend the code, keep docs current  | `CLAUDE.md`, `AGENTS.md`                                         |
| Future API team        | Replaces the mock repository                   | `ARCHITECTURE.md` ("Real API")                                   |

No product owner or team names are stated in the repository, so none are listed here.
