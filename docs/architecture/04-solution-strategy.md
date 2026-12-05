# 4. Solution strategy

The main strategy is to compute every customer-facing fact in one pure function and render it in a thin UI. Time and storage sit behind small seams, so tests can control them.

| Choice                                           | What it means in this repository                                                                                                            | Decision record                                                            |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------- |
| Record decisions as ADRs                         | Numbered ADRs in `docs/adr/`                                                                                                                | [ADR-0001](../adr/0001-record-architecture-decisions.md)                   |
| Next.js App Router with a time-free server shell | Routes are thin. Known orders are prerendered. Time-relative data is resolved on the client.                                                | [ADR-0002](../adr/0002-use-next-app-router-with-time-free-server-shell.md) |
| Pure view model                                  | `deriveTrackingView` in `src/features/order-tracking/domain/derive-tracking-view.ts` is the only code that reads raw orders for the screen. | [ADR-0003](../adr/0003-derive-ui-from-pure-tracking-view-model.md)         |
| Data behind an interface                         | `OrderRepository` with a mock default, supplied through React context                                                                       | [ADR-0004](../adr/0004-data-access-behind-order-repository-with-mock.md)   |
| Customer actions kept per order on the device    | `OrderClientState` in localStorage, never written into the order                                                                            | [ADR-0005](../adr/0005-keep-customer-state-per-order-on-device.md)         |
| No state or component library                    | `useSyncExternalStore`, native `<dialog>`, Tailwind CSS                                                                                     | [ADR-0006](../adr/0006-no-state-management-or-ui-library.md)               |

## How the strategy meets the quality goals

- **Clarity at a glance** is met by the status precedence in `src/features/order-tracking/domain/status.ts`. The first matching rule wins, so one status is always shown.
- **Correct time behaviour** is met by reading time only in `src/lib/clock.ts` (rule R2) and by the Dhaka day arithmetic in `src/features/order-tracking/domain/time.ts`.
- **Swappable data** is met by the repository seam (rule R5).
- **Layering** is met by ESLint rules R1 and R3 in `eslint.config.mjs`.

## Structure choice

The app is one Next.js project with the feature code under `src/features/order-tracking`. Shared primitives are in `src/components/ui` and shared utilities in `src/lib`. The layout of folders is described in [building block view](05-building-block-view.md). There is no monorepo and no separate package for the domain (`package.json` has one `name`).
