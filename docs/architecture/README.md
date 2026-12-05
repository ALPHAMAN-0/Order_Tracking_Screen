# Architecture (arc42)

This folder follows the [arc42](https://arc42.org) template, one file per section. The app is a mobile-width order tracking screen built with Next.js. It shows a customer what is happening to an order, when it arrives, and what to do next. It has no backend. A mock repository stands in for the API, and customer actions are kept on the device.

| Section | File                                                       | What it covers                                       |
| ------- | ---------------------------------------------------------- | ---------------------------------------------------- |
| 1       | [Introduction and goals](01-introduction-and-goals.md)     | Purpose, key features, quality goals, stakeholders   |
| 2       | [Architecture constraints](02-architecture-constraints.md) | Technical, organisational and convention constraints |
| 3       | [Context and scope](03-context-and-scope.md)               | Business and technical context, context diagram      |
| 4       | [Solution strategy](04-solution-strategy.md)               | Key technology and structure choices, linked to ADRs |
| 5       | [Building block view](05-building-block-view.md)           | Level 1 and level 2 decomposition                    |
| 6       | [Runtime view](06-runtime-view.md)                         | Important scenarios as sequence diagrams             |
| 7       | [Deployment view](07-deployment-view.md)                   | Build, run, CI and environment variables             |
| 8       | [Crosscutting concepts](08-crosscutting-concepts.md)       | Validation, errors, persistence, time, accessibility |
| 9       | [Architecture decisions](09-architecture-decisions.md)     | Index of all ADRs                                    |
| 10      | [Quality requirements](10-quality-requirements.md)         | Quality tree and concrete quality scenarios          |
| 11      | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks seen in the code, with mitigations             |
| 12      | [Glossary](12-glossary.md)                                 | Domain and technical terms                           |

## Summary

The code is one Next.js App Router application. Pure TypeScript in `src/features/order-tracking/domain` turns a raw order, the current time and the customer's saved actions into one view model. Hooks in `src/features/order-tracking/hooks` combine the repository, the clock and the saved state. Components in `src/features/order-tracking/ui` only render that view model. Lint rules enforce these layers. The route files in `src/app` are thin.

Existing notes live in the repository root [README](../../README.md) and [ARCHITECTURE.md](../../ARCHITECTURE.md). The per-component notes in [docs/components](../components/) are also kept. The traceability matrix is in [requirements](../requirements/traceability-matrix.md).
