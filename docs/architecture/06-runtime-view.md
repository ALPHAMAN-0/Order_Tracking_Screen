# 6. Runtime view

Four scenarios show the important runtime behaviour. Each is taken from the code path named in the diagram.

## Scenario 1: open a delayed order

The customer opens an order page. The server has already rendered the shell. The client loads the order after the mock latency, then derives the view model with the current time.

```mermaid
sequenceDiagram
    participant C as Customer
    participant P as Order page
    participant H as useTrackingScreen
    participant R as OrderRepository
    participant D as deriveTrackingView
    C->>P: Open order page
    P-->>C: Server shell with header and skeleton
    P->>H: Mount TrackingScreen
    H->>R: getOrder(id, simulate)
    R-->>H: Raw order after about 650 ms
    H->>D: order, now, client state
    D-->>H: TrackingViewModel with status late or severely_late
    H-->>P: view ready with vm
    P-->>C: Status hero, delay banner, timeline
```

Source: `src/app/orders/[id]/page.tsx`, `src/features/order-tracking/ui/TrackingScreen.tsx`, `src/features/order-tracking/hooks/useTrackingScreen.ts`, `src/features/order-tracking/domain/derive-tracking-view.ts`.

## Scenario 2: report a delivered parcel that was not received

```mermaid
sequenceDiagram
    participant C as Customer
    participant S as TrackingScreen
    participant F as MissingPackageFlow
    participant H as useTrackingScreen
    participant St as Client state store
    C->>S: Tap I didn't receive it
    S->>F: Open flow with snapshot of missingFlow
    C->>F: Choose reason and submit
    F->>H: reportMissing(reason, note)
    H->>St: updateClientState adds case
    St-->>H: Subscribers notified
    H-->>S: Re-derive view with case
    S-->>C: Banner Investigation open with case reference
```

Source: `src/features/order-tracking/domain/flows.ts` (`createSupportCase`), `src/features/order-tracking/data/client-state-store.ts`. After a reload, the same case is read from localStorage (E2E test `e2e/flows.spec.ts`).

## Scenario 3: cancel a severely late order

The refund or cancel action appears only when the status is `severely_late`. The confirmation step lives in the sheet. Cancelling stores a cancellation request in client state. The order itself does not change (rule R6). The screen then shows the cancelled state, and the refund amount is shown only for non-cash-on-delivery orders.

Source: `src/features/order-tracking/ui/sheets/RefundCancelSheet.tsx`, `src/features/order-tracking/domain/flows.ts` (`createCancellationRequest`, `refundFlowView`), `src/features/order-tracking/domain/derive-tracking-view.ts`.

## Scenario 4: list orders and open one

```mermaid
sequenceDiagram
    participant C as Customer
    participant L as OrdersScreen
    participant U as useOrdersList
    participant R as OrderRepository
    participant D as deriveTrackingView
    C->>L: Open home page
    L->>U: Mount
    U->>R: listOrders(simulate)
    R-->>U: Orders sorted by placed time, newest first
    U->>D: Each order with its stored client state
    D-->>U: List item views
    U-->>L: inProgress and delivered groups
    C->>L: Tap an order
    L-->>C: Navigate to the order page
```

Source: `src/features/order-tracking/hooks/useOrdersList.ts`, `src/features/order-tracking/ui/orders/OrdersScreen.tsx`, `src/features/order-tracking/data/mock-order-repository.ts`.
