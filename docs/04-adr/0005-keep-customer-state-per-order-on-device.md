---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Keep customer actions per order on the device, not in the order

## Context and Problem Statement

Customers can file a missing-parcel report, request a cancellation and turn on alerts. These actions must survive a page reload, and the demo must show them persisting. The order data comes from the repository and should stay as the API sends it. Rule R6 says customer actions never change the order. Where should these actions be stored?

## Decision Drivers

- Actions must persist after a reload.
- The order object must stay unchanged by customer actions (rule R6).
- The app has no backend.

## Considered Options

- Store customer state per order in the browser's localStorage, outside the order (chosen)
- Write the actions into the order object
- Store the actions on a server

## Decision Outcome

Chosen option: "Store customer state per order in the browser's localStorage, outside the order", because it keeps the order data unchanged, persists across reloads, and needs no backend.

### Consequences

- Good, because reports and cancellations persist after a reload, and the order data stays untouched.
- Good, because the version prefix lets a future shape change ignore old data safely.
- Bad, because actions do not sync between devices or browsers.
- Bad, because clearing site data removes the actions. The demo has a reset action for this.

### Confirmation

`src/features/order-tracking/data/client-state-store.ts` stores `OrderClientState` under the key prefix `haatbox:v1:order:`, and `parseClientState` falls back to an empty state for an unknown version or shape. `src/lib/storage.ts` is the failure-safe wrapper. Review checks that customer actions are written only through `updateClientState`.

## Pros and Cons of the Options

### Write the actions into the order object

- Good, because there is one object to read (inferred).
- Bad, because it mixes merchant and carrier data with customer actions. Rule R6 forbids it (from `ARCHITECTURE.md`).
- Bad, because ownership of the data would be unclear (inferred).

### Store the actions on a server

- Good, because the state would be shared across devices (inferred).
- Bad, because there is no backend in this repository (inferred).
- Bad, because the README says persistence is per device.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/features/order-tracking/data/client-state-store.ts`, `src/lib/storage.ts`, `src/features/order-tracking/domain/types.ts`, `README.md`, `ARCHITECTURE.md`. The date is the first commit that adds the client state store (2026-09-23). The original reasoning was not recorded; points marked (inferred) are reconstructed.
