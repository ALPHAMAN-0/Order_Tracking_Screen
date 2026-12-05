---
status: accepted
date: 2026-09-23
decision-makers: project maintainers
---

# Reach data only through an OrderRepository, backed by a mock

## Context and Problem Statement

The repository has no backend. The product still needs realistic loading, error and empty states, and the screen must work for a reviewer without a server. The README and `ARCHITECTURE.md` say a real API will replace the mock later. Swapping the data source must not touch the UI. How should the screen get its orders?

## Decision Drivers

- The screen must run without a server.
- Loading, error, not-found and empty states must be demonstrable.
- A real API must be added without changing the UI.

## Considered Options

- An `OrderRepository` interface with a mock default, supplied through React context (chosen)
- Call fixture data directly from components
- A mock server with HTTP routes

## Decision Outcome

Chosen option: "An `OrderRepository` interface with a mock default", because the UI depends only on the interface, the mock can inject loading, error, not-found and empty cases, and tests can inject a zero-latency version.

### Consequences

- Good, because a real API client needs one new file and one export change in `src/features/order-tracking/data/index.ts`, as the README and `ARCHITECTURE.md` describe.
- Good, because tests run fast and do not need a network.
- Bad, because the mock data is fictional and is not kept in sync with any real system.

### Confirmation

`src/features/order-tracking/data/order-repository.ts` defines `getOrder` and `listOrders`. Hooks reach the repository through `src/features/order-tracking/hooks/repository-context.tsx`. Rule R5 in `ARCHITECTURE.md` says the data source is used only through this interface. No lint rule or test enforces R5 today (see the [RTM](../05-rtm/README.md)).

## Pros and Cons of the Options

### Call fixture data directly from components

- Good, because it is the least code (inferred).
- Bad, because a real API would need changes across the UI (inferred).
- Bad, because rule R5 keeps the data source in one place (from `ARCHITECTURE.md`).

### A mock server with HTTP routes

- Good, because it is closer to a real network call (inferred).
- Bad, because it adds moving parts for a demo with no server (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `src/features/order-tracking/data/order-repository.ts`, `src/features/order-tracking/data/mock-order-repository.ts`, `src/features/order-tracking/data/index.ts`, `src/features/order-tracking/hooks/repository-context.tsx`, `ARCHITECTURE.md`. The date is the first commit that adds the repository files (2026-09-23). The mock adds about 650 ms of latency by default. The original reasoning was not recorded; points marked (inferred) are reconstructed.
