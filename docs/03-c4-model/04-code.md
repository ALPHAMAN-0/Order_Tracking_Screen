# C4 Level 4: Code, the core domain model

This page shows the main types of the order and the customer's saved state. Only the fields that matter for the model are shown. Address and contact fields are left out on purpose. The types are in `src/features/order-tracking/domain/types.ts`.

```mermaid
classDiagram
    class Order {
        +string id
        +string placedAt
        +LineItem[] items
        +Payment payment
        +EtaWindow promisedWindow
        +Shipment shipment
        +TrackingEvent[] events
    }
    class LineItem {
        +string name
        +int quantity
        +Money unitPrice
    }
    class Shipment {
        +string trackingNumber
        +EtaWindow revisedWindow
        +ProofOfDelivery proofOfDelivery
    }
    class TrackingEvent {
        +string at
        +string source
        +Milestone milestone
        +ExceptionCode exception
        +string message
    }
    class OrderClientState {
        +int v
        +NotifySettings notify
    }
    class SupportCase {
        +string id
        +MissingReason reason
        +string openedAt
        +string nextUpdateBy
    }
    class CancellationRequest {
        +string id
        +string requestedAt
        +Money refund
    }
    Order "1" *-- "1..*" LineItem : contains
    Order "1" *-- "0..1" Shipment : ships with
    Order "1" *-- "0..*" TrackingEvent : has events
    OrderClientState "1" o-- "0..1" SupportCase : reports
    OrderClientState "1" o-- "0..1" CancellationRequest : requests
```

## Notes

- `Order` is read-only in the app. Customer actions are stored in `OrderClientState`, which is kept separately (rule R6, [ADR-0005](../04-adr/0005-keep-customer-state-per-order-on-device.md)).
- `Shipment` is null when the order has not been handed to the carrier. In that case tracking is not available, and the status can be `preparing`.
- `TrackingEvent.source` is `merchant` or `carrier`. Tracking is live when a carrier event exists.
- `Money` is whole taka, in the currency `BDT`.

**Evidence:** `src/features/order-tracking/domain/types.ts`, `src/features/order-tracking/domain/status.ts`
