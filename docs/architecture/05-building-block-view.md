# 5. Building block view

## Level 1: whole system

```mermaid
flowchart TD
    AppRoutes["App routes src/app"]
    OrderTracking["Order tracking feature src/features/order-tracking"]
    DemoSwitcher["Demo switcher src/features/demo"]
    UIPrimitives["Design-system primitives src/components/ui"]
    SharedLib["Shared lib src/lib"]
    Tests["Tests src and e2e"]

    AppRoutes --> OrderTracking
    AppRoutes --> DemoSwitcher
    OrderTracking --> UIPrimitives
    OrderTracking --> SharedLib
    DemoSwitcher --> OrderTracking
    DemoSwitcher --> UIPrimitives
    Tests -.-> OrderTracking
    Tests -.-> AppRoutes
```

| Block                    | Responsibility                                                                                               | Source path                          |
| ------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------ |
| App routes               | Thin server routes: static params, metadata, real 404, error and not-found boundaries, root layout           | `src/app`                            |
| Order tracking feature   | All business rules and screens for orders                                                                    | `src/features/order-tracking`        |
| Demo switcher            | Reviewer-only panel to jump scenarios and force states                                                       | `src/features/demo/DemoSwitcher.tsx` |
| Design-system primitives | Bottom sheet, button, switch, radio cards, toast, skeleton, status pill, tones                               | `src/components/ui`                  |
| Shared lib               | The single clock, failure-safe storage, generic hooks, class-name helper                                     | `src/lib`                            |
| Tests                    | Unit and component tests beside the code (files named `*.test.ts` or `*.test.tsx`), and Playwright E2E specs | `e2e` and the test files under `src` |

Dashed arrows show tests that exercise a block. The existing per-component notes in [docs/components](../components/) describe these blocks in more detail.

## Level 2: order tracking feature

```mermaid
flowchart TD
    Routes["Route files src/app"]
    Hooks["Hooks src/features/order-tracking/hooks"]
    UI["UI src/features/order-tracking/ui"]
    Domain["Domain src/features/order-tracking/domain"]
    Data["Data src/features/order-tracking/data"]

    Routes --> UI
    UI --> Hooks
    UI --> Domain
    Hooks --> Data
    Hooks --> Domain
    Hooks --> SharedLib["Shared lib src/lib"]
    Data --> Domain
    Data --> SharedLib
```

Arrows show allowed imports. UI never imports from Data or from the raw domain types (rule R3). Domain imports no outer layer (rule R1).

| Block  | Responsibility                                                                                                                   | Source path                          |
| ------ | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| Domain | Pure TypeScript: types, status rules, delay tiers, Dhaka time, formatters, flows, support scripts, timeline, view model          | `src/features/order-tracking/domain` |
| Data   | `OrderRepository` interface, mock repository, now-relative fixtures, scenario registry, client-state store, simulation parser    | `src/features/order-tracking/data`   |
| Hooks  | Compose repository, clock and client state into a view model. `useTrackingScreen` and `useOrdersList` are the UI's entry points. | `src/features/order-tracking/hooks`  |
| UI     | Screen sections, sheets, loading, error and empty states, the order list                                                         | `src/features/order-tracking/ui`     |

### Domain files

| File                                                         | Role                                                                 |
| ------------------------------------------------------------ | -------------------------------------------------------------------- |
| `src/features/order-tracking/domain/derive-tracking-view.ts` | Builds the whole view model from order, time and client state        |
| `src/features/order-tracking/domain/status.ts`               | Facts about the order at an instant, and status precedence           |
| `src/features/order-tracking/domain/constants.ts`            | Delay tiers, tracking thresholds, support contact values (fictional) |
| `src/features/order-tracking/domain/timeline.ts`             | Five-step timeline with done, current and upcoming states            |
| `src/features/order-tracking/domain/flows.ts`                | Missing-parcel flow, support case and cancellation request           |
| `src/features/order-tracking/domain/support.ts`              | Support channels, opening hours, mock chat scripts, mailto links     |
| `src/features/order-tracking/domain/format.ts`               | Dhaka dates, times, taka amounts, masked addresses                   |
| `src/features/order-tracking/domain/time.ts`                 | Dhaka day arithmetic (fixed UTC+6 offset)                            |
| `src/features/order-tracking/domain/view-model.ts`           | Types the UI receives                                                |
| `src/features/order-tracking/domain/types.ts`                | Raw order types, milestones, client-state types                      |
| `src/features/order-tracking/domain/copy.ts`                 | Labels and copy for statuses, steps and placements                   |

### Data files

| File                                                        | Role                                               |
| ----------------------------------------------------------- | -------------------------------------------------- |
| `src/features/order-tracking/data/order-repository.ts`      | Interface and fetch error type                     |
| `src/features/order-tracking/data/mock-order-repository.ts` | Mock with latency and simulated failures           |
| `src/features/order-tracking/data/fixtures/orders.ts`       | Six mock orders, relative to now                   |
| `src/features/order-tracking/data/scenarios.ts`             | Scenario registry used by routes, demo and tests   |
| `src/features/order-tracking/data/client-state-store.ts`    | Per-order saved actions (localStorage)             |
| `src/features/order-tracking/data/simulation.ts`            | Parses the simulate parameter and the demo flag    |
| `src/features/order-tracking/data/index.ts`                 | Public exports, including `defaultOrderRepository` |

### UI files

| Area             | Files                                                                                                                                                                                                                              |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Screen container | `src/features/order-tracking/ui/TrackingScreen.tsx` (one sheet at a time, rule R10)                                                                                                                                                |
| Sections         | `src/features/order-tracking/ui` (top-level files: StatusHero, EtaCard, DelayBanner, StatusBanner, TrackingPendingCard, ProofOfDelivery, DeliveryTimeline, OrderSummaryCard, SupportCard, NotifyToggle, ActionBar, TrackingHeader) |
| Sheets           | `src/features/order-tracking/ui/sheets` (SupportSheet, MockChat, MissingPackageFlow, RefundCancelSheet, OrderDetailsSheet)                                                                                                         |
| States           | `src/features/order-tracking/ui/states` (skeletons, error, not found, empty)                                                                                                                                                       |
| Order list       | `src/features/order-tracking/ui/orders` (OrdersScreen, OrderListItem)                                                                                                                                                              |

Detailed notes for these blocks: [TrackingScreen](../components/TrackingScreen.md), [SheetsAndFlows](../components/SheetsAndFlows.md), [OrdersScreen](../components/OrdersScreen.md), [TrackingDomain](../components/TrackingDomain.md), [TrackingHooks](../components/TrackingHooks.md), [OrderRepository](../components/OrderRepository.md), [MockFixtures](../components/MockFixtures.md), [ClientStateStore](../components/ClientStateStore.md).
