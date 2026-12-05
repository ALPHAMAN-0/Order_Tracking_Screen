# Architecture Decision Records

ADRs record the significant architecture decisions of this repository, in the Nygard format from [adr.github.io](https://adr.github.io). The format is described in [template.md](template.md).

Five of these ADRs were reconstructed from the code on 2026-12-05 (marked Backfilled). The original decision dates are unknown.

| ADR                                                             | Title                                                           | Status   | Date       |
| --------------------------------------------------------------- | --------------------------------------------------------------- | -------- | ---------- |
| [0001](0001-record-architecture-decisions.md)                   | Record architecture decisions                                   | accepted | 2026-12-05 |
| [0002](0002-use-next-app-router-with-time-free-server-shell.md) | Use Next.js App Router with a time-free server shell            | accepted | unknown    |
| [0003](0003-derive-ui-from-pure-tracking-view-model.md)         | Derive the screen from a pure view model                        | accepted | unknown    |
| [0004](0004-data-access-behind-order-repository-with-mock.md)   | Reach data only through an OrderRepository, backed by a mock    | accepted | unknown    |
| [0005](0005-keep-customer-state-per-order-on-device.md)         | Keep customer actions per order on the device, not in the order | accepted | unknown    |
| [0006](0006-no-state-management-or-ui-library.md)               | Use no state management or UI component library                 | accepted | unknown    |

Related: the [arc42 solution strategy](../architecture/04-solution-strategy.md) links each choice to its ADR, and the [decisions section](../architecture/09-architecture-decisions.md) repeats this table.
