# ADR-0002: Use Next.js App Router with a time-free server shell

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown.

## Context

The screen shows times relative to "now", such as "Arriving tomorrow". Server-rendered HTML built at one time and hydrated later can show different text on the server and in the browser. The app is a mobile customer page deployed on Vercel (README, ARCHITECTURE.md). Its routes are a fixed set of orders plus an order list, and each route must return a real 404 for unknown IDs. The dependency manifest pins Next.js 16.3.6 and React 19.2.8.

## Decision

We use Next.js App Router (`src/app/`). The route files are thin server components. They prerender every known order with `generateStaticParams` and set `dynamicParams = false`, so unknown IDs return a real 404. The server renders a time-free shell, and the client resolves all "now"-relative data.

## Alternatives Considered

### Alternative 1: Pure client-side single-page app

- **Pros**: No server rendering concerns. Simple deployment.
- **Cons**: No real 404 for unknown IDs without extra work. Slower first paint for the shell. (inferred)
- **Why not**: The README requires a real HTTP 404 for unknown orders. (inferred from README)

### Alternative 2: Server-render the time-relative data

- **Pros**: Content is ready on first paint.
- **Cons**: The HTML depends on the time of the build or request. The client can show different text, which causes hydration mismatches.
- **Why not**: The code states "no hydration mismatches by design" and resolves time on the client.

## Consequences

### Positive

- Unknown order IDs return a real 404 through Next.js.
- Known orders are prerendered, so the shell is fast.
- The hydration rule is explicit and tested in E2E (the fixture fails on hydration console errors).

### Negative

- The first paint shows a skeleton, and data appears after about 650 ms of mock latency.
- Next.js 16 has breaking changes against older versions. AGENTS.md warns about this.

### Risks

- A change that reads the time on the server would break the hydration rule. Lint rule R2 limits where time is read, but it does not cover server components directly.
