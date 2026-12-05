# C4 model: the architecture at four zoom levels

The [C4 model](https://c4model.com) shows a software architecture as a set of maps at different zoom levels. These pages are the single source of the diagrams. [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page                                   | Shows                                                                                 | Audience              |
| ----- | -------------------------------------- | ------------------------------------------------------------------------------------- | --------------------- |
| 1     | [System context](01-system-context.md) | The system as one box, its users and the external systems it talks to                 | Everyone              |
| 2     | [Container](02-container.md)           | The web app and the browser storage, and how they talk                                | Technical people      |
| 3     | [Component](03-component.md)           | The main parts inside the web app                                                     | Developers            |
| 4     | [Code](04-code.md)                     | The core domain model (types of the order and the customer's saved state)             | Developers            |
| +     | [Deployment](05-deployment.md)         | Where the app runs: the developer machine, the hosted demo and the customer's browser | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

## Notation rules

1. Every element shows its name, its type in brackets, its technology (for containers and components) and a one-line responsibility.
2. Every arrow has a label: what it does, and the protocol or technology.
3. Every diagram has a heading that says its level and scope.
4. Each diagram has at most about twenty elements.
5. The same names are used in every level, in arc42, in the ADRs and in the RTM. The names are: Customer, Reviewer, Order Tracking Screen, Web App, Browser Local Storage, Route Files, Tracking UI, Tracking Hooks, Tracking Domain, Data Layer, Order Repository, Client State Store, Design System Primitives, Shared Lib, Demo Switcher, Phone Dialer, Mail App, Google Fonts.
6. Only what exists in the code or the configuration is drawn. Platform behaviour that the code relies on is marked `(inferred)`.

**Evidence:** `ARCHITECTURE.md`, `src/app`, `src/features/order-tracking`, `src/lib`, `src/components/ui`, `eslint.config.mjs`
