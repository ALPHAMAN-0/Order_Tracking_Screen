# 10. Quality requirements

## Quality tree

```mermaid
flowchart TD
    Quality["Quality"]
    Quality --> Usability["Usability"]
    Quality --> Correctness["Correctness"]
    Quality --> Accessibility["Accessibility"]
    Quality --> Responsiveness["Responsiveness"]
    Quality --> Maintainability["Maintainability"]
    Usability --> U1["Status clear at a glance"]
    Usability --> U2["One clear next action"]
    Correctness --> C1["Time-relative text is right in Dhaka time"]
    Correctness --> C2["Same inputs give the same view"]
    Accessibility --> A1["WCAG 2.2 AA checked by axe"]
    Accessibility --> A2["Colour is not the only signal"]
    Responsiveness --> R1["No horizontal overflow at 360 and 430 px"]
    Maintainability --> M1["Layer rules enforced by lint"]
    Maintainability --> M2["Data source can be swapped"]
```

## Quality scenarios

These scenarios come from behaviour in the code and its tests. The repository states no numeric targets (such as response times), so none are given here.

| ID   | Scenario                                                                   | Expected response                                                                                     | Verified by                                                                                              |
| ---- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| QS-1 | A customer opens an order that is 5 days late                              | The status is severely late, the headline says "5 days late", and the refund or cancel action appears | `src/features/order-tracking/domain/derive-tracking-view.test.ts`, `e2e/flows.spec.ts`                   |
| QS-2 | A customer opens an order whose carrier scan has not happened for 48 hours | A "taking longer than usual" notice is shown                                                          | `src/features/order-tracking/domain/derive-tracking-view.test.ts`                                        |
| QS-3 | The same order and time are given twice                                    | The same view model comes back                                                                        | `src/features/order-tracking/domain/derive-tracking-view.test.ts` (determinism test)                     |
| QS-4 | The browser blocks storage                                                 | The customer can still file a report for the current page session                                     | `src/lib/storage.test.ts`                                                                                |
| QS-5 | The customer opens a screen at 360 px                                      | No horizontal scrolling                                                                               | `e2e/flows.spec.ts` (`expectNoHorizontalOverflow`)                                                       |
| QS-6 | The mock fetch fails the first time                                        | An inline error with Try again, and the retry succeeds                                                | `e2e/states.spec.ts`                                                                                     |
| QS-7 | The customer uses a screen reader on the timeline                          | Exactly one timeline step is marked with `aria-current="step"`                                        | `src/features/order-tracking/ui/DeliveryTimeline.test.tsx`                                               |
| QS-8 | A request for an unknown order ID                                          | HTTP 404 with a way back                                                                              | Not covered by an automated test (see the [traceability matrix](../requirements/traceability-matrix.md)) |

## Where the quality goals are tested

- Unit and component tests run with Vitest in `vitest.config.mts`.
- E2E tests run with Playwright in `playwright.config.ts` at two widths, 360 and 430 px.
- Lint rules are in `eslint.config.mjs`. They are checked by `npm run lint`, not by a test file.
