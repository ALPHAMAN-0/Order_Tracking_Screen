# 8. Crosscutting concepts

## Authentication and authorisation

Not applicable: the code has no login and no user accounts. Orders are looked up by their public ID in the page address. Anyone who knows an ID sees the mock data for it. A real API would need its own access control.

## Validation

- The simulate parameter is checked against an allow list (`loading`, `error`, `notfound`, `empty`) in `src/features/order-tracking/data/simulation.ts`. Unknown values are ignored.
- Saved customer state is parsed defensively in `parseClientState` (`src/features/order-tracking/data/client-state-store.ts`). Wrong versions or wrong shapes fall back to an empty state.
- Missing-parcel notes are trimmed, and an empty note is dropped (`createSupportCase` in `src/features/order-tracking/domain/flows.ts`).
- Unknown order IDs are rejected by the route (`dynamicParams = false` in `src/app/orders/[id]/page.tsx`).

## Error handling

| Case                      | Behaviour                                                                        | Source                                                                                                                                                            |
| ------------------------- | -------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Fetch failure in the demo | `OrderFetchError` is raised. The screen shows an inline error with Try again.    | `src/features/order-tracking/data/order-repository.ts`, `src/features/order-tracking/ui/states/ErrorState.tsx`, `src/features/order-tracking/hooks/useRequest.ts` |
| Render error              | Error boundary for the order route                                               | `src/app/orders/[id]/error.tsx`                                                                                                                                   |
| Root render error         | Global error page                                                                | `src/app/global-error.tsx`                                                                                                                                        |
| Unknown order             | Real 404 with a way back                                                         | `src/app/not-found.tsx`, `src/features/order-tracking/ui/states/NotFoundState.tsx`                                                                                |
| Storage blocked or full   | Silent fallback to an in-memory copy for the page session                        | `src/lib/storage.ts`                                                                                                                                              |
| Try again focus           | Focus moves to the status headline on success, or to the retry button on failure | `src/features/order-tracking/ui/TrackingScreen.tsx`                                                                                                               |

## Logging

Not applicable: no logging library is listed in `package.json`, and no logging calls were found in the reviewed source. (inferred from a review of the source files, not a full search)

## Persistence

- Order data is read-only and comes from the mock repository.
- Customer actions are stored per order under the prefix `haatbox:v1:order:` in localStorage (`src/features/order-tracking/data/client-state-store.ts`).
- Reset: the demo switcher calls `resetAllClientState`.
- Customer actions never change the order (rule R6).

## Time

- `src/lib/clock.ts` is the only code that reads the system time (rule R2). ESLint blocks `Date.now()` and argument-less `new Date()` elsewhere.
- Every time-dependent function receives `now`. The React hook `src/lib/hooks/useNow.ts` provides it on the client after mount.
- Day arithmetic uses the Dhaka fixed offset in `src/features/order-tracking/domain/time.ts`. Asia/Dhaka has no daylight saving time, so this is exact (per the file comment).

## Formatting, currency and language

- Dates, times and money are produced in `src/features/order-tracking/domain/format.ts` with `timeZone` set to Asia/Dhaka and `formatToParts`, so browsers and Node give the same text.
- Money is in whole taka with the ৳ sign. Mock totals stay below 1,00,000 so the lakh grouping does not appear.
- The UI language is English (`lang="en"` in `src/app/layout.tsx`). No translation system is present.

## Styling and themes

- Tailwind CSS v4 theme tokens are in `src/app/globals.css`.
- Light and dark themes are supported. The theme colour meta tags follow the system colour scheme (`src/app/layout.tsx`).
- Tone to class mapping uses static maps in `src/components/ui/tones.ts`. Dynamic class names are not built from strings (rule R9).

## Accessibility

- Colour is never the only signal (README).
- Tap targets are at least 44 px. Input text is 16 px so iOS does not zoom.
- Sheets are native `<dialog>` elements in `src/components/ui/BottomSheet.tsx`, with focus return.
- Timeline steps have `aria-current="step"` on the current step (`src/features/order-tracking/ui/DeliveryTimeline.tsx`).
- Reduced motion is respected (`src/lib/hooks/useReducedMotion.ts`).
- axe runs in E2E with WCAG 2.2 AA tags (`e2e/a11y.spec.ts`).

## Hydration

The server renders a time-free shell. All time-relative content is resolved after mount. The E2E fixture (`e2e/fixtures.ts`) fails a test when the browser logs any console error or a message that mentions hydration.

## Testing conventions

- Fixtures are relative to now, so the 72-hour sweep in `src/features/order-tracking/data/fixtures.test.ts` must keep passing.
- Unit tests run in a New York time zone (`vitest.config.mts`). E2E tests run in the same zone at 360 and 430 px.
