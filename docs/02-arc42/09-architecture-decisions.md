# 9. Architecture decisions

Each decision has its own file in [docs/04-adr](../04-adr/README.md). The index below lists the same records as that folder's index. New decisions get the next number and a row here.

| ADR                                                                       | Title                                                           | Status   | Date       |
| ------------------------------------------------------------------------- | --------------------------------------------------------------- | -------- | ---------- |
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md)     | Use Markdown Architectural Decision Records                     | accepted | 2026-12-05 |
| [0002](../04-adr/0002-use-next-app-router-with-time-free-server-shell.md) | Use Next.js App Router with a time-free server shell            | accepted | 2026-09-23 |
| [0003](../04-adr/0003-derive-ui-from-pure-tracking-view-model.md)         | Derive the screen from a pure view model                        | accepted | 2026-09-23 |
| [0004](../04-adr/0004-data-access-behind-order-repository-with-mock.md)   | Reach data only through an OrderRepository, backed by a mock    | accepted | 2026-09-23 |
| [0005](../04-adr/0005-keep-customer-state-per-order-on-device.md)         | Keep customer actions per order on the device, not in the order | accepted | 2026-09-23 |
| [0006](../04-adr/0006-no-state-management-or-ui-library.md)               | Use no state management or UI component library                 | accepted | 2026-09-23 |
| [0007](../04-adr/0007-read-system-time-in-one-place.md)                   | Read system time in one place and pass now into the domain      | accepted | 2026-09-23 |

The ADR format and the blank template are in [docs/04-adr/template.md](../04-adr/template.md).
