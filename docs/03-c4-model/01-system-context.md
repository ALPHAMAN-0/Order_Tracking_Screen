# C4 Level 1: System context, Order Tracking Screen

This diagram shows the Order Tracking Screen as one box, the people who use it and the external systems it touches. It is for everyone.

```mermaid
flowchart TB
    customer(["<b>Customer</b><br/>[Person]<br/>Tracks an order and asks for help"])
    reviewer(["<b>Reviewer</b><br/>[Person]<br/>Jumps between demo scenarios"])
    shop["<b>Order Tracking Screen</b><br/>[Software System]<br/>Shows order status, delays and next actions"]
    dialer["<b>Phone Dialer</b><br/>[External System]<br/>The device phone app"]
    mail["<b>Mail App</b><br/>[External System]<br/>The device mail app"]
    fonts["<b>Google Fonts</b><br/>[External System]<br/>Font files, fetched at build time"]

    customer -->|"Views order status and files reports using<br/>[HTTPS]"| shop
    reviewer -->|"Forces loading, error and empty states using<br/>[HTTPS, simulate parameter]"| shop
    shop -->|"Opens a support call with<br/>[tel: link]"| dialer
    shop -->|"Opens a prefilled support email with<br/>[mailto: link]"| mail
    shop -->|"Downloads the Inter font using<br/>[HTTPS, at build time] (inferred)"| fonts

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class customer,reviewer c4person
    class shop c4system
    class dialer,mail,fonts c4external
```

## Elements

| Element               | Type            | Technology                       | Responsibility                                                                          |
| --------------------- | --------------- | -------------------------------- | --------------------------------------------------------------------------------------- |
| Customer              | Person          | Browser on a phone               | Tracks an order, files a missing-parcel report, requests a cancellation, sets alerts    |
| Reviewer              | Person          | Browser                          | Uses the demo switcher to see each scenario (a demo-only role)                          |
| Order Tracking Screen | Software System | Next.js 16, React 19             | Shows the order status, the delivery estimate, the next actions and the support options |
| Phone Dialer          | External System | Device `tel:` handler            | Places the call to the store's support line                                             |
| Mail App              | External System | Device `mailto:` handler         | Opens an email with the order and the issue filled in                                   |
| Google Fonts          | External System | `next/font/google` at build time | Supplies the Inter font files during the build (inferred)                               |

## Relationships

| From                  | To                    | Description                            | Protocol / technology       |
| --------------------- | --------------------- | -------------------------------------- | --------------------------- |
| Customer              | Order Tracking Screen | Views order status and files reports   | HTTPS                       |
| Reviewer              | Order Tracking Screen | Forces loading, error and empty states | HTTPS, `simulate` parameter |
| Order Tracking Screen | Phone Dialer          | Opens a support call                   | `tel:` link                 |
| Order Tracking Screen | Mail App              | Opens a prefilled support email        | `mailto:` link              |
| Order Tracking Screen | Google Fonts          | Downloads the Inter font at build time | HTTPS (inferred)            |

The carrier and the store's support team are fictional and have no connection to the system. The store, the carrier and the support contact exist only as mock data and as link targets (see [arc42 section 3](../02-arc42/03-context-and-scope.md)).

**Evidence:** `src/app/layout.tsx`, `src/features/order-tracking/domain/support.ts`, `src/features/order-tracking/domain/constants.ts`, `src/features/demo/DemoSwitcher.tsx`, `src/features/order-tracking/data/simulation.ts`
