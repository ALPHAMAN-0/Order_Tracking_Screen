# 2. arc42: the architecture

This folder follows the [arc42](https://arc42.org) template, one file per section. The Order Tracking Screen is a mobile-width Next.js page that shows a customer what is happening to an order, when it arrives, and what to do next. It has no backend: a mock repository stands in for the order API, and customer actions are kept on the device.

| §   | Section                                                    | Summary for this project                                                           |
| --- | ---------------------------------------------------------- | ---------------------------------------------------------------------------------- |
| 1   | [Introduction and goals](01-introduction-and-goals.md)     | The customer's questions, the key features, the top quality goals                  |
| 2   | [Architecture constraints](02-architecture-constraints.md) | Versions, no backend, 360 to 430 px, Asia/Dhaka time, layer rules                  |
| 3   | [Context and scope](03-context-and-scope.md)               | The customer, the store support team and the carrier (mock), phone and mail links  |
| 4   | [Solution strategy](04-solution-strategy.md)               | One pure view model, data behind an interface, no extra libraries                  |
| 5   | [Building block view](05-building-block-view.md)           | The app routes, the feature layers, the shared folders and the tests               |
| 6   | [Runtime view](06-runtime-view.md)                         | Four scenarios: open a delayed order, report a missing parcel, cancel, list orders |
| 7   | [Deployment view](07-deployment-view.md)                   | Build and run commands, CI, environment variables, the live demo host              |
| 8   | [Crosscutting concepts](08-crosscutting-concepts.md)       | Validation, errors, persistence, time, formatting, accessibility, testing          |
| 9   | [Architecture decisions](09-architecture-decisions.md)     | Index of the seven ADRs                                                            |
| 10  | [Quality requirements](10-quality-requirements.md)         | Quality tree and concrete quality scenarios                                        |
| 11  | [Risks and technical debt](11-risks-and-technical-debt.md) | Risks seen in the code and the README, with mitigations                            |
| 12  | [Glossary](12-glossary.md)                                 | Domain terms, status values and technical terms                                    |

## Quick tour

For a ten-minute overview, read [section 1](01-introduction-and-goals.md), [section 3](03-context-and-scope.md), [section 4](04-solution-strategy.md) and [section 5](05-building-block-view.md). The diagrams are in [C4 model](../03-c4-model/README.md).

## Summary

The code is one Next.js App Router application. Pure TypeScript in `src/features/order-tracking/domain` turns a raw order, the current time and the customer's saved actions into one view model. Hooks in `src/features/order-tracking/hooks` combine the repository, the clock and the saved state. Components in `src/features/order-tracking/ui` only render that view model. ESLint rules enforce the layers. The route files in `src/app` are thin.

**Evidence:** `src/app`, `src/features/order-tracking`, `ARCHITECTURE.md`, `README.md`
