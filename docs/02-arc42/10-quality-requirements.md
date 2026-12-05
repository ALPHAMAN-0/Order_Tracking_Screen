# 10. Quality requirements

## Quality tree

```mermaid
flowchart LR
    Quality["Quality"]
    Quality --> Usability["Usability"]
    Quality --> Correctness["Correctness"]
    Quality --> Accessibility["Accessibility"]
    Quality --> Responsiveness["Responsiveness"]
    Quality --> Maintainability["Maintainability"]
    Usability --> U1["QS-1: status clear at a glance"]
    Usability --> U2["One clear next action"]
    Correctness --> C1["QS-2: time-relative text right in Dhaka time"]
    Correctness --> C2["QS-3: same inputs give the same view"]
    Accessibility --> A1["QS-4: WCAG 2.2 AA checked by axe"]
    Accessibility --> A2["Colour is not the only signal"]
    Responsiveness --> R1["QS-5: no horizontal overflow at 360 and 430 px"]
    Maintainability --> M1["QS-6: layer rules enforced by lint"]
    Maintainability --> M2["QS-7: data source can be swapped"]
```

## Quality scenarios

The scenarios come from behaviour in the code and its tests. The repository states no numeric targets (such as response times), so none are given. Each scenario is written as source, stimulus and response. The related requirement IDs link to the [RTM](../05-rtm/README.md).

| ID    | Quality         | Scenario                                                                                                                                                 | Measure            | Related requirement                                               |
| ----- | --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | ----------------------------------------------------------------- |
| QS-1  | Usability       | A customer opens an order that is five days late. The status is severely late, the headline says "5 days late", and the refund or cancel action appears. | Target not defined | FR-06, FR-07 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-2  | Correctness     | A customer opens an order with no carrier scan for 48 hours. A "taking longer than usual" notice is shown.                                               | Target not defined | FR-09, FR-15 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-3  | Correctness     | The same order and the same time are given twice. The same view model comes back.                                                                        | Target not defined | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements))   |
| QS-4  | Accessibility   | A screen reader user reaches the timeline. Exactly one step is marked `aria-current="step"`.                                                             | Target not defined | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements))   |
| QS-5  | Responsiveness  | A customer opens a screen at 360 px. The page has no horizontal scrolling.                                                                               | Target not defined | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements))   |
| QS-6  | Maintainability | A change imports the data layer from a UI file. The lint run fails.                                                                                      | Target not defined | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements))   |
| QS-7  | Maintainability | A real API client replaces the mock. Only the repository file and the export in the data index change.                                                   | Target not defined | NFR-10 ([RTM](../05-rtm/README.md#non-functional-requirements))   |
| QS-8  | Reliability     | The browser blocks storage. The customer can still file a report for the current page session.                                                           | Target not defined | NFR-06 ([RTM](../05-rtm/README.md#non-functional-requirements))   |
| QS-9  | Reliability     | The mock fetch fails the first time. An inline error with Try again appears, and the retry succeeds.                                                     | Target not defined | FR-12 ([RTM](../05-rtm/README.md#functional-requirements))        |
| QS-10 | Correctness     | A request for an unknown order ID arrives. The response is HTTP 404 with a way back.                                                                     | Target not defined | FR-13 ([RTM](../05-rtm/README.md#functional-requirements))        |

QS-6 is checked by lint when `npm run lint` runs, not by a test. QS-10 has no automated test (see the [RTM gaps](../05-rtm/README.md#gaps)).

## Where the quality goals are tested

- Unit and component tests run with Vitest (`vitest.config.mts`).
- E2E tests run with Playwright (`playwright.config.ts`) at two widths, 360 and 430 px.
- The lint rules are in `eslint.config.mjs`. They are checked by `npm run lint`, not by a test file.

**Evidence:** `src/features/order-tracking/domain/derive-tracking-view.test.ts`, `e2e/flows.spec.ts`, `e2e/states.spec.ts`, `e2e/a11y.spec.ts`, `src/lib/storage.test.ts`, `eslint.config.mjs`
