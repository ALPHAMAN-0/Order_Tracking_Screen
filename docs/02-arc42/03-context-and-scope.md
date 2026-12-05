# 3. Context and scope

The system is the customer-facing order tracking page of a fictional online store, Haatbox. It answers four customer questions: where is my order, when will it arrive, what do I do next, and how do I get help.

## Business context

| Partner                              | What it sends to the system                                           | What it gets back                                     | Status in code                  |
| ------------------------------------ | --------------------------------------------------------------------- | ----------------------------------------------------- | ------------------------------- |
| Customer                             | Opens the order, files a report, requests a cancellation, sets alerts | Status, timeline, next actions                        | Implemented in the UI           |
| Store support team (Haatbox Care)    | Receives calls, emails or chat messages from the customer             | The customer's contact, prefilled with the order      | Links only. The chat is a mock. |
| Carrier (SwiftBD Express, fictional) | Would provide scans, proof of delivery and revised estimates          | Scans and estimates are modelled by mock fixtures     | No real integration             |
| Reviewer                             | Uses the demo switcher and the `simulate` parameter                   | The forced loading, error, not-found and empty states | Implemented (demo only)         |

The carrier name and the store name come from the mock data (`src/features/order-tracking/data/fixtures/orders.ts`).

## Technical context

| Interface                                                               | Protocol / format                                 | Channel                       |
| ----------------------------------------------------------------------- | ------------------------------------------------- | ----------------------------- |
| Pages: the order list, each known order, and a real 404 for unknown IDs | HTTP over HTTPS (Next.js)                         | Browser to Next.js            |
| `OrderRepository` (`getOrder`, `listOrders`)                            | TypeScript interface; the mock implements it      | In-process, inside the bundle |
| Phone call link                                                         | `tel:` link                                       | App to the phone's dialer     |
| Email link prefilled with the order and the issue                       | `mailto:` link                                    | App to the mail app           |
| Query parameter `simulate`                                              | Allow list: loading, error, notfound, empty       | Browser to app; demo only     |
| `NEXT_PUBLIC_DEMO`                                                      | Environment variable read at build time           | Build to app                  |
| Customer state                                                          | JSON under a versioned key prefix in localStorage | App to browser                |

Diagrams: [C4 Level 1: System Context](../03-c4-model/01-system-context.md) and [C4 Level 2: Container](../03-c4-model/02-container.md).

There are no third-party analytics, payment or authentication calls in the reviewed source. The only outside request at build time is the font download (see [section 7](07-deployment-view.md)).

## Scope

In scope: the tracking screen, the order list, the support and report flows, the demo switcher and the tests.

Out of scope: a real order API, payments, authentication, a real carrier integration, and server-side storage of customer actions. None of these exist in the repository.

**Evidence:** `src/features/order-tracking/data/fixtures/orders.ts`, `src/features/order-tracking/domain/support.ts`, `src/features/order-tracking/data/simulation.ts`, `src/features/order-tracking/data/client-state-store.ts`, `src/app/layout.tsx`
