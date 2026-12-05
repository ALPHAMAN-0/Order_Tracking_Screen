# C4 Level 2: Container, Order Tracking Screen

This diagram zooms into the Order Tracking Screen. It shows the web app, which is one Next.js project that runs as prerendered pages on the server and as React code in the browser, and the browser storage. It is for technical people.

```mermaid
flowchart TB
    customer(["<b>Customer</b><br/>[Person]"])
    reviewer(["<b>Reviewer</b><br/>[Person]"])
    dialer["<b>Phone Dialer</b><br/>[External System]"]
    mail["<b>Mail App</b><br/>[External System]"]
    subgraph boundary ["Order Tracking Screen [Software System]"]
        web["<b>Web App</b><br/>[Container: Next.js 16, React 19]<br/>Prerenders the shell and runs the tracking screen in the browser"]
        store[("<b>Browser Local Storage</b><br/>[Container: Web Storage API]<br/>Customer actions per order, under a versioned key prefix")]
    end

    customer -->|"Tracks orders and files reports using<br/>[HTTPS]"| web
    reviewer -->|"Forces demo states using<br/>[HTTPS, simulate parameter]"| web
    web -->|"Reads and writes customer actions using<br/>[localStorage API]"| store
    web -->|"Opens a support call with<br/>[tel: link]"| dialer
    web -->|"Opens a prefilled email with<br/>[mailto: link]"| mail

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class customer,reviewer c4person
    class web,store c4container
    class dialer,mail c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element               | Type                   | Technology                                                   | Responsibility                                                                                          |
| --------------------- | ---------------------- | ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| Web App               | Container              | Next.js 16 App Router, React 19, TypeScript, Tailwind CSS v4 | Serves the order list and each known order page, and runs the tracking logic and screens in the browser |
| Browser Local Storage | Container (data store) | Web Storage API (`localStorage`)                             | Keeps the customer's reports, cancellation requests and alert settings for each order, on this device   |
| Customer              | Person                 | Phone browser                                                | Uses the web app                                                                                        |
| Reviewer              | Person                 | Browser                                                      | Uses the demo switcher                                                                                  |
| Phone Dialer          | External System        | Device `tel:` handler                                        | Places a call                                                                                           |
| Mail App              | External System        | Device `mailto:` handler                                     | Sends an email                                                                                          |

## Relationships

| From     | To                    | Description                       | Protocol / technology                              |
| -------- | --------------------- | --------------------------------- | -------------------------------------------------- |
| Customer | Web App               | Tracks orders and files reports   | HTTPS                                              |
| Reviewer | Web App               | Forces demo states                | HTTPS, `simulate` parameter                        |
| Web App  | Browser Local Storage | Reads and writes customer actions | `localStorage` API, key prefix `haatbox:v1:order:` |
| Web App  | Phone Dialer          | Opens a support call              | `tel:` link                                        |
| Web App  | Mail App              | Opens a prefilled email           | `mailto:` link                                     |

The web app has no server-side data store and no backend API. Order data comes from a mock repository that is built into the bundle (see [ADR-0004](../04-adr/0004-data-access-behind-order-repository-with-mock.md)).

**Evidence:** `src/app/orders/[id]/page.tsx`, `src/features/order-tracking/data/client-state-store.ts`, `src/features/order-tracking/data/mock-order-repository.ts`, `src/lib/storage.ts`, `src/features/order-tracking/domain/support.ts`
