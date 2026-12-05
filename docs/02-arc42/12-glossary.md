# 12. Glossary

## Domain terms

| Term                 | Meaning in this repository                                                                                                       |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Asia/Dhaka           | The time zone for all customer-facing dates and times. It is a fixed UTC+6 offset.                                               |
| Carrier scan         | A tracking event from the carrier. Its presence means tracking is live.                                                          |
| Case                 | A missing-parcel report with a case reference (for example `CASE-` followed by six characters), a reason and a next update time. |
| Cancellation request | A customer request to cancel a severely late order. The refund is null for cash on delivery.                                     |
| Client state         | Customer actions and alert toggles for one order, kept on the device                                                             |
| Exception            | A reason code on a tracking event: weather, hub backlog, transport disruption, failed attempt or address issue                   |
| Haatbox              | The fictional store that owns the screen                                                                                         |
| Late                 | One or more Dhaka days past the promised date. Also used when overdue.                                                           |
| Merchant event       | A tracking event from the store, such as "order placed"                                                                          |
| Milestone            | One of five steps: placed, processing, shipped, out for delivery, delivered                                                      |
| Order                | A customer purchase, with items, pricing, payment, address, promised window, optional shipment and events                        |
| Promised window      | The delivery window shown at checkout                                                                                            |
| Proof of delivery    | The record of where a parcel was delivered and to whom, with a photo                                                             |
| Revised window       | A new window from the carrier. It can be later or earlier than the promise.                                                      |
| Scenario             | One of six demo orders, each showing a different situation                                                                       |
| Severely late        | Three or more Dhaka days past the promise                                                                                        |
| Simulation           | A demo condition forced with the `simulate` parameter: loading, error, notfound or empty                                         |
| Stale pending        | A pending order more than 48 hours after it was placed                                                                           |
| SwiftBD Express      | The fictional carrier in the mock data                                                                                           |
| Taka (BDT)           | The currency. Amounts are whole numbers.                                                                                         |
| Tracking pending     | An order with no carrier scan yet                                                                                                |

## Status values

The status is one of seven values, chosen by the precedence rules in `src/features/order-tracking/domain/status.ts`.

| Status          | Meaning                                     |
| --------------- | ------------------------------------------- |
| `on_track`      | Tracking is live and the order is not late  |
| `late`          | One or two days late, or overdue            |
| `severely_late` | Three or more days late                     |
| `preparing`     | No carrier scan yet                         |
| `delivered`     | Delivered, with no open case                |
| `investigating` | Delivered, with an open missing-parcel case |
| `cancelled`     | A cancellation has been requested           |

## Technical terms

| Term            | Meaning                                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------------------- |
| ADR             | Architecture Decision Record. See [docs/04-adr](../04-adr/README.md).                                   |
| arc42           | The template used for this folder: a standard set of twelve architecture sections                       |
| axe             | An automated accessibility checker used in the E2E tests                                                |
| C4              | A model of software architecture at four zoom levels. See [docs/03-c4-model](../03-c4-model/README.md). |
| Derive          | Compute the view model from order, time and client state, without side effects                          |
| Flow            | A multi-step sheet: the missing-parcel report, or refund or cancel                                      |
| Hero            | The top status block: the pill, the headline and the subline                                            |
| Hydration       | React attaching to server-rendered HTML. A mismatch causes errors.                                      |
| MADR            | Markdown Architectural Decision Records, the ADR format used here                                       |
| Repository      | The `OrderRepository` interface and its mock implementation                                             |
| Rules R1 to R10 | Architecture rules listed in `ARCHITECTURE.md`, partly enforced by lint                                 |
| RTM             | Requirements traceability matrix. See [docs/05-rtm](../05-rtm/README.md).                               |
| Sheet           | A bottom sheet (a native dialog). Only one is open at a time (rule R10).                                |
| View model      | The object the UI renders. Built by `deriveTrackingView`.                                               |
