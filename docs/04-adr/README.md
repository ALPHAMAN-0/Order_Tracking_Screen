# Architecture Decision Records

This folder records the significant technical decisions of the Order Tracking Screen in the [MADR](https://adr.github.io/madr/) format (version 4): one file per decision, numbered, never deleted. The blank template is [template.md](template.md).

Six records (0001 to 0006) were backfilled from the code on 2026-12-05 and converted to MADR on 2026-12-06. Each one says in its More Information section what evidence it uses. Record 0007 was added on 2026-12-06 for a rule the code already follows.

| ADR                                                             | Title                                                           | Status   | Date       |
| --------------------------------------------------------------- | --------------------------------------------------------------- | -------- | ---------- |
| [0001](0001-use-markdown-architectural-decision-records.md)     | Use Markdown Architectural Decision Records                     | accepted | 2026-12-05 |
| [0002](0002-use-next-app-router-with-time-free-server-shell.md) | Use Next.js App Router with a time-free server shell            | accepted | 2026-09-23 |
| [0003](0003-derive-ui-from-pure-tracking-view-model.md)         | Derive the screen from a pure view model                        | accepted | 2026-09-23 |
| [0004](0004-data-access-behind-order-repository-with-mock.md)   | Reach data only through an OrderRepository, backed by a mock    | accepted | 2026-09-23 |
| [0005](0005-keep-customer-state-per-order-on-device.md)         | Keep customer actions per order on the device, not in the order | accepted | 2026-09-23 |
| [0006](0006-no-state-management-or-ui-library.md)               | Use no state management or UI component library                 | accepted | 2026-09-23 |
| [0007](0007-read-system-time-in-one-place.md)                   | Read system time in one place and pass now into the domain      | accepted | 2026-09-23 |

The date is the earliest git evidence for each decision. The first commit of the project is dated 2026-09-23.

## Adding a decision

1. Copy [template.md](template.md) to the next free number, `NNNN-short-title.md`. Numbers are never reused.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the code change.
3. Set `status: accepted` once the change is in `main`, add a row to the table above and to [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one's status to `superseded by ADR-NNNN`. Do not edit the content of the old ADR.
