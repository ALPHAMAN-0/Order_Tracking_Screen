# ADR-0004: Reach data only through an OrderRepository, backed by a mock

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The repository has no backend. The product still needs realistic loading, error and empty states, and the screen must work for a reviewer without a server. The README and ARCHITECTURE.md say a real API will replace the mock later. Swapping the data source must not touch the UI.

## Decision

We define an `OrderRepository` interface in `src/features/order-tracking/data/order-repository.ts` with `getOrder` and `listOrders`. The app-wide default is a mock created by `createMockOrderRepository` in `src/features/order-tracking/data/mock-order-repository.ts`. The mock adds about 650 ms of latency and can inject loading, error, not-found and empty cases from the `simulate` query parameter. The repository is supplied through React context, so tests inject a zero-latency version.

## Alternatives Considered

### Alternative 1: Call fixture data directly from components

- **Pros**: Least code.
- **Cons**: A real API would need changes across the UI.
- **Why not**: Rule R5 keeps the data source in one place. (from ARCHITECTURE.md)

### Alternative 2: Mock server with HTTP routes

- **Pros**: Closer to a real network call.
- **Cons**: Extra moving parts for a demo with no server.
- **Why not**: The repository has no backend and no server routes for data. (inferred)

## Consequences

### Positive

- A real API client needs one new file and one export change in `src/features/order-tracking/data/index.ts`. The README calls this out.
- Tests run fast and do not need a network.

### Negative

- The mock data is fictional and not kept in sync with any real system.

### Risks

- Callers may assume the mock's timing and error behaviour match production. (inferred)
