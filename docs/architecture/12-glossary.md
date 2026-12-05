# 12. Glossary

## Domain terms

| Term                 | Meaning in this repository                                                                                |
| -------------------- | --------------------------------------------------------------------------------------------------------- |
| Order                | A customer purchase, with items, pricing, payment, address, promised window, optional shipment and events |
| Haatbox              | The fictional store that owns the screen                                                                  |
| SwiftBD Express      | The fictional carrier in the mock data                                                                    |
| Milestone            | One of five steps: placed, processing, shipped, out for delivery, delivered                               |
| Carrier scan         | A tracking event from the carrier. Its presence means tracking is live.                                   |
| Merchant event       | A tracking event from the store, such as "order placed"                                                   |
| Exception            | A reason code on an event: weather, hub backlog, transport disruption, failed attempt, or address issue   |
| Promised window      | The delivery window shown at checkout                                                                     |
| Revised window       | A new window from the carrier. It can be later or earlier than the promise.                               |
| Proof of delivery    | The record of where and to whom a parcel was delivered, with a photo                                      |
| Severity             | none, late or severe. Based on delay in Dhaka calendar days.                                              |
| Late                 | One or more Dhaka days past the expected date. Also used when overdue.                                    |
| Severely late        | Three or more Dhaka days past the promise                                                                 |
| Tracking pending     | An order with no carrier scan yet                                                                         |
| Stale pending        | A pending order more than 48 hours after it was placed                                                    |
| Case                 | A missing-parcel report with a case reference (for example CASE-XXXXXX), a reason and a next update time  |
| Cancellation request | A customer request to cancel a severely late order. Refund is null for cash on delivery.                  |
| Client state         | Customer actions and alert toggles for one order, kept on the device                                      |
| Scenario             | One of six demo orders, each showing a different situation                                                |
| Simulation           | A demo condition forced with the simulate parameter: loading, error, notfound or empty                    |
| Asia/Dhaka           | The time zone for all customer-facing dates and times. It is a fixed UTC+6 offset.                        |
| Taka (৳, BDT)        | The currency. Amounts are whole numbers.                                                                  |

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

| Term            | Meaning                                                                        |
| --------------- | ------------------------------------------------------------------------------ |
| View model      | The object the UI renders. Built by `deriveTrackingView`.                      |
| Derive          | Compute the view model from order, time and client state, without side effects |
| Repository      | The `OrderRepository` interface and its mock implementation                    |
| Rules R1 to R10 | Architecture rules listed in `ARCHITECTURE.md` and partly enforced by lint     |
| Hero            | The top status block: pill, headline and subline                               |
| Sheet           | A bottom sheet (native dialog). Only one is open at a time (rule R10).         |
| Flow            | A multi-step sheet: missing-parcel report or refund or cancel                  |
| Hydration       | React attaching to server-rendered HTML. A mismatch causes errors.             |
| arc42           | A template for architecture documentation, used for this folder                |
| ADR             | Architecture Decision Record                                                   |
| RTM             | Requirements traceability matrix                                               |
| axe             | An automated accessibility checker used in E2E tests                           |
