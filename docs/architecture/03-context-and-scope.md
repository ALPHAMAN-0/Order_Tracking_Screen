# 3. Context and scope

## Business context

The screen is the customer-facing order tracking page of a fictional online store, Haatbox. It answers four customer questions: where is my order, when will it arrive, what do I do next, and how do I get help. The carrier, SwiftBD Express, is also fictional (README, `src/features/order-tracking/data/fixtures/orders.ts`).

| Partner                           | Exchange                                                        | Status in code                                  |
| --------------------------------- | --------------------------------------------------------------- | ----------------------------------------------- |
| Customer                          | Views status, files reports, requests cancellation, sets alerts | Implemented in UI                               |
| Store support team (Haatbox Care) | Receives contact by phone or email, or through the mock chat    | Links only. Chat is a mock.                     |
| Carrier                           | Provides scans, proof of delivery and revised estimates         | Modelled by mock fixtures. No real integration. |

## Technical context

The browser requests a page. The Next.js server returns prerendered HTML for the list and for each known order. The browser then runs the client code, which resolves the mock data against the current time. Customer actions are stored in localStorage.

```mermaid
flowchart LR
    Customer["Customer on a phone browser"]
    NextApp["Next.js app: pages and client code"]
    MockRepo["Mock OrderRepository in the bundle"]
    LocalStore["Browser localStorage"]
    MailApp["Mail app via mailto link"]
    PhoneApp["Phone app via tel link"]
    GoogleFonts["Inter font, fetched by next/font at build time (inferred)"]

    Customer --> NextApp
    NextApp --> MockRepo
    NextApp --> LocalStore
    Customer --> MailApp
    Customer --> PhoneApp
    NextApp --> GoogleFonts
```

## External interfaces

| Interface                  | Direction          | Detail                                                                                       |
| -------------------------- | ------------------ | -------------------------------------------------------------------------------------------- |
| HTTP pages                 | Browser to Next.js | The home page (order list), the order page for each known ID, and a real 404 for unknown IDs |
| `OrderRepository`          | App to data layer  | Two methods, `getOrder` and `listOrders`. A real API would implement this interface.         |
| `tel:` and `mailto:` links | App to device      | Opens the phone or mail app. The mail link is prefilled with the order and the issue.        |
| Query parameter `simulate` | Browser to app     | Demo only. Values: loading, error, notfound, empty. Ignored when demo is off.                |
| localStorage               | App to browser     | Per order, versioned key prefix                                                              |

There are no third-party analytics, payment or authentication calls in the reviewed source.

## Scope

In scope: the tracking screen, the order list, the support and report flows, the demo switcher and the tests.

Out of scope: a real order API, payments, authentication, a real carrier integration, and server-side storage of customer actions. None of these exist in the repository.
