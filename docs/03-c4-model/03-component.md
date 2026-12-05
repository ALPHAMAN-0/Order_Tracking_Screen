# C4 Level 3: Component, inside the Web App

This diagram zooms into the Web App container. The rules that keep the layers apart are in `ARCHITECTURE.md`: the domain is pure TypeScript (R1), only `src/lib/clock.ts` reads the time (R2), and the UI uses view models and hooks only (R3). It is for developers.

```mermaid
flowchart TB
    customer(["<b>Customer</b><br/>[Person]"])
    store[("<b>Browser Local Storage</b><br/>[Container: Web Storage API]")]
    subgraph webBoundary ["Web App [Container: Next.js 16, React 19]"]
        routes["<b>Route Files</b><br/>[Component: Next.js App Router]<br/>Thin routes: static params, metadata, real 404"]
        ui["<b>Tracking UI</b><br/>[Component: React]<br/>Screen sections, sheets, states and the order list"]
        hooks["<b>Tracking Hooks</b><br/>[Component: React hooks]<br/>Compose data, clock and customer state into a view model"]
        domain["<b>Tracking Domain</b><br/>[Component: pure TypeScript]<br/>Status rules, Dhaka time, formatters, flows, view model"]
        data["<b>Data Layer</b><br/>[Component: TypeScript]<br/>OrderRepository, mock fixtures, scenarios, client state store, simulation parser"]
        prims["<b>Design System Primitives</b><br/>[Component: React]<br/>Bottom sheet, button, switch, toast, skeleton, status pill"]
        lib["<b>Shared Lib</b><br/>[Component: TypeScript]<br/>The single clock, failure-safe storage, generic hooks"]
        demo["<b>Demo Switcher</b><br/>[Component: React]<br/>Reviewer-only panel to jump between scenarios"]
    end

    customer -->|"Uses the screens<br/>[HTTPS]"| routes
    routes -->|"Renders the order page and the list using"| ui
    routes -->|"Reads scenario IDs for static params from"| data
    ui -->|"Calls screen hooks"| hooks
    ui -->|"Uses"| prims
    hooks -->|"Loads orders and saves actions through"| data
    hooks -->|"Derives the view model with"| domain
    hooks -->|"Reads the clock and storage through"| lib
    data -->|"Resolves fixtures with time helpers from"| domain
    data -->|"Reads the clock and storage through"| lib
    demo -->|"Lists scenarios and resets customer state using"| data
    demo -->|"Uses the bottom sheet and buttons from"| prims
    data -->|"Reads and writes customer actions using<br/>[localStorage API]"| store

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class customer c4person
    class store c4container
    class routes,ui,hooks,domain,data,prims,lib,demo c4component
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element                  | Type      | Technology         | Responsibility                                                                                                                    | Source path                          |
| ------------------------ | --------- | ------------------ | --------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------ |
| Route Files              | Component | Next.js App Router | Thin routes: static params from scenarios, metadata, real 404 for unknown IDs, layout                                             | `src/app`                            |
| Tracking UI              | Component | React              | Screen sections, sheets, loading, error and empty states, the order list. Reads view models only.                                 | `src/features/order-tracking/ui`     |
| Tracking Hooks           | Component | React hooks        | `useTrackingScreen` and `useOrdersList` are the UI's only entry points                                                            | `src/features/order-tracking/hooks`  |
| Tracking Domain          | Component | Pure TypeScript    | `deriveTrackingView`, status precedence, delay tiers, Dhaka time, formatters, flows, support scripts                              | `src/features/order-tracking/domain` |
| Data Layer               | Component | TypeScript         | `OrderRepository` interface, the mock repository, now-relative fixtures, scenario registry, client state store, simulation parser | `src/features/order-tracking/data`   |
| Design System Primitives | Component | React              | Bottom sheet (native dialog), button, switch, radio cards, toast, skeleton, status pill, tones                                    | `src/components/ui`                  |
| Shared Lib               | Component | TypeScript         | The single clock (`clock.ts`), failure-safe localStorage wrapper, `useNow`, generic hooks                                         | `src/lib`                            |
| Demo Switcher            | Component | React              | Reviewer-only panel that forces states and resets customer data                                                                   | `src/features/demo`                  |

## Relationships

| From           | To                       | Description                               | Protocol / technology                             |
| -------------- | ------------------------ | ----------------------------------------- | ------------------------------------------------- |
| Route Files    | Tracking UI              | Renders the order page and the list       | React components                                  |
| Route Files    | Data Layer               | Reads scenario IDs for static params      | TypeScript import                                 |
| Tracking UI    | Tracking Hooks           | Calls the screen hooks                    | React hooks                                       |
| Tracking UI    | Design System Primitives | Uses bottom sheets, buttons and states    | React components                                  |
| Tracking Hooks | Data Layer               | Loads orders and saves customer actions   | `OrderRepository` through React context           |
| Tracking Hooks | Tracking Domain          | Derives the view model                    | `deriveTrackingView({ order, now, clientState })` |
| Tracking Hooks | Shared Lib               | Reads the clock and storage               | `useNow`, storage subscription                    |
| Data Layer     | Tracking Domain          | Resolves fixtures with time helpers       | TypeScript import                                 |
| Data Layer     | Shared Lib               | Uses the clock and the storage wrapper    | TypeScript import                                 |
| Demo Switcher  | Data Layer               | Lists scenarios and resets customer state | TypeScript import                                 |
| Demo Switcher  | Design System Primitives | Uses the bottom sheet and buttons         | React components                                  |
| Data Layer     | Browser Local Storage    | Reads and writes customer actions         | `localStorage` API                                |

Tracking UI has no arrow to Tracking Domain or Data Layer: rule R3 allows only view-model types and hooks.

## Component notes

No component diagram is written for Browser Local Storage: it is a data store with no internal structure. The older per-component notes are in [docs/components](../components/). They were written before this folder existed and are kept as they are.

**Evidence:** `src/app`, `src/features/order-tracking/ui`, `src/features/order-tracking/hooks`, `src/features/order-tracking/domain`, `src/features/order-tracking/data`, `src/components/ui`, `src/lib`, `src/features/demo`, `eslint.config.mjs`
