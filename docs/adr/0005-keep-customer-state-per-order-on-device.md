# ADR-0005: Keep customer actions per order on the device, not in the order

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

Customers can file a missing-parcel report, request a cancellation and turn on alerts. These actions must survive a page reload, and the demo must show them persisting. The order data comes from the repository and should stay as the API sends it. Rule R6 says customer actions never change the order.

## Decision

We store customer facts separately, as `OrderClientState`, under a versioned localStorage key per order (`haatbox:v1:order:<id>`). The store is in `src/features/order-tracking/data/client-state-store.ts`, and the failure-safe storage wrapper is in `src/lib/storage.ts`. The wrapper never throws, and it keeps an in-memory copy if storage is blocked.

## Alternatives Considered

### Alternative 1: Write the actions into the order object

- **Pros**: One object to read.
- **Cons**: Mixes merchant and carrier data with customer actions. Rule R6 forbids it.
- **Why not**: Ownership of the data would be unclear. (inferred)

### Alternative 2: Store the actions on a server

- **Pros**: Shared across devices.
- **Cons**: There is no backend in this repository.
- **Why not**: The README says persistence is per device. (from README)

## Consequences

### Positive

- Reports and cancellations persist after reload, and the order data stays untouched.
- The version prefix lets a future shape change ignore old data safely.

### Negative

- Actions do not sync between devices or browsers.
- Clearing site data removes the actions. The demo has a reset action for this.

### Risks

- Data written by this version can be read by a future version only if the version key is handled. Storage keys are checked in `parseClientState`.
