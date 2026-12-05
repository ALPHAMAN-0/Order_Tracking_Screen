# 8. Crosscutting concepts

## Authentication and authorisation

Not applicable: the code has no login and no user accounts. Orders are looked up by their public ID in the page address, and anyone who knows an ID sees the mock data for it. A real API would need its own access control (risk RK-10).

## Validation

- The `simulate` parameter is checked against an allow list (`loading`, `error`, `notfound`, `empty`) in `src/features/order-tracking/data/simulation.ts`. Unknown values are ignored.
- Saved customer state is parsed defensively in `parseClientState` (`src/features/order-tracking/data/client-state-store.ts`). A wrong version or a wrong shape falls back to an empty state.
- Missing-parcel notes are trimmed, and an empty note is dropped (`createSupportCase` in `src/features/order-tracking/domain/flows.ts`).
- Unknown order IDs are rejected by the route (`dynamicParams = false` in `src/app/orders/[id]/page.tsx`).

## Error handling

| Case                                       | Behaviour                                                                        | Source                                                                                                                                                            |
| ------------------------------------------ | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fetch failure (also simulated in the demo) | `OrderFetchError` is raised. The screen shows an inline error with Try again.    | `src/features/order-tracking/data/order-repository.ts`, `src/features/order-tracking/ui/states/ErrorState.tsx`, `src/features/order-tracking/hooks/useRequest.ts` |
| Render error on an order page              | Error boundary for the order route                                               | `src/app/orders/[id]/error.tsx`                                                                                                                                   |
| Root render error                          | Global error page                                                                | `src/app/global-error.tsx`                                                                                                                                        |
| Unknown order                              | Real 404 with a way back                                                         | `src/app/not-found.tsx`, `src/features/order-tracking/ui/states/NotFoundState.tsx`                                                                                |
| Storage blocked or full                    | Silent fallback to an in-memory copy for the page session                        | `src/lib/storage.ts`                                                                                                                                              |
| Focus after Try again                      | Focus moves to the status headline on success, or to the retry button on failure | `src/features/order-tracking/ui/TrackingScreen.tsx`                                                                                                               |

## Logging

Not applicable: no logging library is listed in `package.json`, and no logging calls were found in the reviewed source. (inferred from a review of the source files, not a full search)

## Persistence

- Order data is read-only and comes from the mock repository.
- Customer actions are stored per order under the prefix `haatbox:v1:order:` in localStorage (`src/features/order-tracking/data/client-state-store.ts`). See [ADR-0005](../04-adr/0005-keep-customer-state-per-order-on-device.md).
- Reset: the demo switcher calls `resetAllClientState`.
- Customer actions never change the order (rule R6).

## Time

- `src/lib/clock.ts` is the only code that reads the system time (rule R2). ESLint blocks `Date.now()` and argument-less `new Date()` elsewhere. See [ADR-0007](../04-adr/0007-read-system-time-in-one-place.md).
- Every time-dependent function receives `now`. The React hook `src/lib/hooks/useNow.ts` provides it on the client after mount.
- Day arithmetic uses the Dhaka fixed offset in `src/features/order-tracking/domain/time.ts`. The file comment says Asia/Dhaka has had no daylight saving time since 2009, so the offset is exact.

## Formatting, currency and language

- Dates, times and money are produced in `src/features/order-tracking/domain/format.ts` with the time zone set to Asia/Dhaka and `formatToParts`, so browsers and Node give the same text.
- Money is in whole taka with the taka sign. The mock totals stay below one lakh, so lakh grouping does not appear (`src/features/order-tracking/domain/types.ts`).
- The UI language is English (`lang="en"` in `src/app/layout.tsx`). No translation system is present.

## Styling and themes

- Tailwind CSS v4 theme tokens are in `src/app/globals.css`.
- Light and dark themes are supported, and the theme colour meta tags follow the system colour scheme (`src/app/layout.tsx`).
- Tone-to-class mapping uses static maps in `src/components/ui/tones.ts`. Class names are not built from strings (rule R9).

## Accessibility

- Colour is never the only signal (README).
- Tap targets are at least 44 px, and inputs use 16 px text so iOS does not zoom (README, `ARCHITECTURE.md`).
- Sheets are native `<dialog>` elements in `src/components/ui/BottomSheet.tsx`, with focus return.
- Timeline steps have `aria-current="step"` on the current step (`src/features/order-tracking/ui/DeliveryTimeline.tsx`).
- Reduced motion is respected (`src/lib/hooks/useReducedMotion.ts`).
- axe runs in E2E tests with WCAG 2.2 A and AA tags (`e2e/a11y.spec.ts`).

## Hydration

The server renders a time-free shell. All time-relative content is resolved after mount. The E2E fixture (`e2e/fixtures.ts`) fails a test when the browser logs a console error or a message that mentions hydration.

## Testing conventions

- Fixtures are relative to now. The 72-hour sweep in `src/features/order-tracking/data/fixtures.test.ts` must keep passing.
- Unit tests run in a New York time zone (`vitest.config.mts`). E2E tests run in the same zone at 360 and 430 px (`playwright.config.ts`).
- Component tests build the repository with zero latency through `src/test/render.tsx`.

**Evidence:** `src/app`, `src/features/order-tracking/data`, `src/features/order-tracking/domain`, `src/lib`, `src/components/ui`, `e2e/fixtures.ts`, `vitest.config.mts`, `playwright.config.ts`
