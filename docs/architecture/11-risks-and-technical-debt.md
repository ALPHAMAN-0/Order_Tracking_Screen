# 11. Risks and technical debt

Each item was seen in the code or the README. Mitigations are suggestions for the maintainers to decide on.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| RK-1 | Demo controls may run in production. The demo switcher is rendered from the root layout. It is hidden only when `NEXT_PUBLIC_DEMO` is `off`. The `simulate` parameter works when demo is on. | `src/app/layout.tsx`, `src/features/demo/DemoSwitcher.tsx`, `src/features/order-tracking/data/simulation.ts` | Confirm the production build sets `NEXT_PUBLIC_DEMO` to `off`, or remove the switcher for production. The hosting setting is not in the repository. |
| RK-2 | A stray starter file sits in the app folder. The file `src/app/page 2.tsx` is the default Next.js starter page. It is not a route. The TypeScript config includes `src` (inferred that it is compiled too). | `src/app/page 2.tsx` | Delete the file after a maintainer confirms it is not needed. This documentation task did not change it. |
| RK-3 | The `simulate=notfound` demo state returns HTTP 200. The real unknown-ID case returns 404. | README "Known limitations" | Document as a demo-only behaviour, or return 404 for this state. |
| RK-4 | Times are relative, so a late-night view can show odd clock times, such as 3 AM delivery windows. | README "Known limitations" | Keep the known limitation, or clamp windows to a sensible time of day in the fixtures. |
| RK-5 | Customer actions live only in the browser. Clearing site data removes them, and they do not sync between devices. | `src/features/order-tracking/data/client-state-store.ts`, ADR-0005 | Accept for the demo. Move to a server-side store when a real API exists. |
| RK-6 | The test count in the README may not match the code. The README says 78 Vitest tests. A static count of `it(` and `test(` calls at the start of a line gives 56 unit tests and 20 top-level E2E tests. E2E loops and parameterised tests add more, so the static count is not final. | README "Run it locally", the test files | Not verified by running the tests. Update the README from the CI output. |
| RK-7 | Dependence on a major version line. TypeScript must stay on 5.x (`CLAUDE.md`). Next.js 16 has breaking changes (`AGENTS.md`). | `CLAUDE.md`, `AGENTS.md`, `package.json` | Keep the version pins. Read the Next.js upgrade notes before any upgrade. |
| RK-8 | The mock repository is the only data source. Its latency and failure modes are not what a real API will show. | `src/features/order-tracking/data/mock-order-repository.ts` | Replace the mock when the API exists. Add contract tests for the real client. |
| RK-9 | Obsidian-style links in the existing component notes do not render on GitHub. | `docs/components/*.md` | Convert to standard Markdown links in a later change. This documentation task kept those files as they are. |
| RK-10 | No authentication. Anyone who knows an order ID can view its page. | `src/app/orders/[id]/page.tsx` | Not an issue for the mock. Add access control with the real API. |
| RK-11 | Public demo links and fictional contact details are in the README and source. A reader could mistake them for real contacts. | README, `src/features/order-tracking/domain/constants.ts` | The values are reserved or unallocated by design. Keep them that way. |

## Technical debt summary

- RK-2 is leftover code.
- RK-6 is documentation drift.
- RK-9 is a documentation format issue.
- RK-3 and RK-8 are known limits of the mock approach.
