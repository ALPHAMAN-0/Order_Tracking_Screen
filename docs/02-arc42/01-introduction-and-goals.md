# 1. Introduction and goals

The Order Tracking Screen shows a customer, on a phone, what is happening to an order, when it arrives, and what to do next.

## Requirements overview

The screen adapts to four situations: an order on track, a delayed order, a parcel marked delivered that was not received, and an order with no carrier scan yet. The original brief is recorded in `AI_PROMPT_HISTORY.md`, and the product summary is in the [README](../../README.md). The key features are:

- Current status as a status pill, a plain headline, a one-line explanation and a five-step progress timeline (`src/features/order-tracking/domain/timeline.ts`).
- Estimated delivery window. A carrier-revised window is shown with the original date struck through (`src/features/order-tracking/ui/EtaCard.tsx`).
- Delay handling: amber for one to two days late, red for three or more days (`src/features/order-tracking/domain/status.ts`).
- Refund or cancel for severely late orders, behind a confirmation step (`src/features/order-tracking/domain/flows.ts`).
- Missing-parcel report that returns a case reference and shows "Investigation open" (`src/features/order-tracking/ui/sheets/MissingPackageFlow.tsx`).
- A tracking-pending state with a "taking longer than usual" notice after 48 hours.
- Order summary and a details sheet with items, price breakdown, payment and address.
- Support by phone link, email link prefilled with the order, and an in-app mock chat.
- A "My orders" list grouped into in-progress and delivered orders.
- Loading, error, empty and not-found states.

The full list, with IDs, is in the [RTM](../05-rtm/README.md).

## Quality goals

| Priority | Goal                                                 | Motivation                                                                                               |
| -------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| 1        | Status is clear at a glance (FR-01, FR-02)           | The brief asks for a clear status and timeline (`AI_PROMPT_HISTORY.md`).                                 |
| 2        | Time-relative content is correct and stable (NFR-03) | Times are relative to "now" in Asia/Dhaka, and tests must be deterministic (`ARCHITECTURE.md`, rule R2). |
| 3        | Accessible on mobile (NFR-02)                        | WCAG 2.2 AA is checked with axe (`e2e/a11y.spec.ts`).                                                    |
| 4        | Works at 360 to 430 px widths (NFR-01)               | Stated in the brief and the README.                                                                      |
| 5        | Data source can be swapped (NFR-10)                  | Rule R5: a real API replaces one file (`ARCHITECTURE.md`).                                               |

## Stakeholders

| Role            | Expectation                                                                                                   |
| --------------- | ------------------------------------------------------------------------------------------------------------- |
| Customer        | Knows the order state and the next step, and can get help                                                     |
| Reviewer        | Uses the demo switcher to see each scenario (`src/features/demo/DemoSwitcher.tsx` is marked "Evaluator-only") |
| Maintainer      | Changes and extends the code and keeps the docs current (`CLAUDE.md`, `AGENTS.md`)                            |
| Future API team | Replaces the mock repository (`ARCHITECTURE.md`, "Real API")                                                  |

No product owner or team names are in the repository, so none are listed here.

**Evidence:** `README.md`, `AI_PROMPT_HISTORY.md`, `ARCHITECTURE.md`, `src/features/order-tracking/domain/status.ts`, `src/features/demo/DemoSwitcher.tsx`
