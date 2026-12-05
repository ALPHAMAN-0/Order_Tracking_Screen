# 4. Solution strategy

The main strategy is to compute every customer-facing fact in one pure function and render it in a thin UI. Time and storage sit behind small seams, so tests can control them.

| Goal or problem                | Approach                                                                                                                                    | Decision                                                                      |
| ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Record decisions               | Numbered MADR files in `docs/04-adr/`                                                                                                       | [ADR-0001](../04-adr/0001-use-markdown-architectural-decision-records.md)     |
| Routing and the hydration rule | Next.js App Router. Routes are thin. Known orders are prerendered. Time-relative data is resolved on the client.                            | [ADR-0002](../04-adr/0002-use-next-app-router-with-time-free-server-shell.md) |
| Business rules                 | `deriveTrackingView` in `src/features/order-tracking/domain/derive-tracking-view.ts` is the only code that reads raw orders for the screen. | [ADR-0003](../04-adr/0003-derive-ui-from-pure-tracking-view-model.md)         |
| Swappable data                 | `OrderRepository` with a mock default, supplied through React context                                                                       | [ADR-0004](../04-adr/0004-data-access-behind-order-repository-with-mock.md)   |
| Customer actions               | Kept per order on the device, in localStorage, never written into the order                                                                 | [ADR-0005](../04-adr/0005-keep-customer-state-per-order-on-device.md)         |
| Few dependencies               | `useSyncExternalStore`, native `<dialog>`, Tailwind CSS                                                                                     | [ADR-0006](../04-adr/0006-no-state-management-or-ui-library.md)               |
| Deterministic time             | Only `src/lib/clock.ts` reads the clock; everything else receives `now`                                                                     | [ADR-0007](../04-adr/0007-read-system-time-in-one-place.md)                   |

## How the strategy meets the quality goals

- **Clarity at a glance** (quality goal 1): one status is always shown, because the first matching rule in the status precedence wins (`src/features/order-tracking/domain/status.ts`).
- **Correct time behaviour** (goal 2): time is read only in `src/lib/clock.ts` (rule R2), and the Dhaka day arithmetic is in `src/features/order-tracking/domain/time.ts`.
- **Accessibility** (goal 3): native dialogs, axe checks in E2E tests, and timeline states marked in the DOM.
- **Responsive layout** (goal 4): the layout column is capped at 430 px and tested at 360 and 430 px.
- **Swappable data** (goal 5): the repository seam (rule R5).

Layering is kept by the ESLint rules R1 and R3 in `eslint.config.mjs`.

## Structure choice

The app is one Next.js project, with the feature code under `src/features/order-tracking`. Shared primitives are in `src/components/ui`, and shared utilities are in `src/lib`. The folders are described in the [building block view](05-building-block-view.md). There is no monorepo and no separate package for the domain (`package.json` has one `name`).

**Evidence:** `src/features/order-tracking/domain/status.ts`, `src/features/order-tracking/domain/derive-tracking-view.ts`, `src/lib/clock.ts`, `eslint.config.mjs`, `package.json`
