# 6. Runtime view

Four scenarios show the important runtime behaviour. Each one follows the code path named under it.

## Scenario 1: open a delayed order

The customer opens an order page. The server has already rendered the shell. The client loads the order after the mock latency, then derives the view model with the current time.

```mermaid
sequenceDiagram
    participant C as Customer
    participant P as Order page
    participant H as Tracking Hooks
    participant R as OrderRepository
    participant D as Tracking Domain
    C->>P: Open order page
    P-->>C: Server shell with header and skeleton
    P->>H: Mount TrackingScreen
    H->>R: getOrder(id, simulate)
    R-->>H: Raw order after about 650 ms
    H->>D: order, now, client state
    D-->>H: TrackingViewModel with status late or severely_late
    H-->>P: View ready
    P-->>C: Status hero, delay banner, timeline
```

**Points to note:** the server renders the shell only, so no time-relative text reaches the HTML (see [ADR-0002](../04-adr/0002-use-next-app-router-with-time-free-server-shell.md)). The view model carries the severity, and the UI does not branch on it.

**Evidence:** `src/app/orders/[id]/page.tsx`, `src/features/order-tracking/ui/TrackingScreen.tsx`, `src/features/order-tracking/hooks/useTrackingScreen.ts`, `src/features/order-tracking/domain/derive-tracking-view.ts`

## Scenario 2: report a delivered parcel that was not received

```mermaid
sequenceDiagram
    participant C as Customer
    participant S as TrackingScreen
    participant F as MissingPackageFlow
    participant H as Tracking Hooks
    participant St as Client State Store
    C->>S: Tap I didn't receive it
    S->>F: Open the flow with a snapshot of the view model
    C->>F: Choose a reason and submit
    F->>H: reportMissing(reason, note)
    H->>St: updateClientState adds the case
    St-->>H: Subscribers notified
    H-->>S: Re-derive the view with the case
    S-->>C: Banner "Investigation open" with case reference
```

**Points to note:** the case reference has the form `CASE-` followed by six characters from an alphabet without 0, O, 1 and I, so that it can be read aloud (`src/features/order-tracking/domain/ids.ts`). The state is in localStorage, so after a reload the same case is read back (`e2e/flows.spec.ts`).

**Evidence:** `src/features/order-tracking/domain/flows.ts` (`createSupportCase`), `src/features/order-tracking/domain/ids.ts`, `src/features/order-tracking/data/client-state-store.ts`, `e2e/flows.spec.ts`

## Scenario 3: cancel a severely late order

The refund or cancel action appears only when the status is `severely_late`. The confirmation step lives in the sheet. Cancelling stores a cancellation request in the client state, and the order itself does not change (rule R6). The screen then shows the cancelled state with the headline "Refund on its way", or "Order cancelled" when no refund applies. The refund amount is null for cash on delivery, because nothing was charged.

**Evidence:** `src/features/order-tracking/ui/sheets/RefundCancelSheet.tsx`, `src/features/order-tracking/domain/flows.ts` (`createCancellationRequest`, `refundFlowView`), `src/features/order-tracking/domain/derive-tracking-view.ts`

## Scenario 4: list orders and open one

```mermaid
sequenceDiagram
    participant C as Customer
    participant L as OrdersScreen
    participant U as useOrdersList
    participant R as OrderRepository
    participant D as Tracking Domain
    C->>L: Open the home page
    L->>U: Mount
    U->>R: listOrders(simulate)
    R-->>U: Orders sorted by placed time, newest first
    U->>D: Each order with its stored client state
    D-->>U: List item views
    U-->>L: In-progress and delivered groups
    C->>L: Tap an order
    L-->>C: Navigate to the order page
```

**Evidence:** `src/features/order-tracking/hooks/useOrdersList.ts`, `src/features/order-tracking/ui/orders/OrdersScreen.tsx`, `src/features/order-tracking/data/mock-order-repository.ts`
