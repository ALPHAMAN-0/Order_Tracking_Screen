# Documentation index

This folder holds the engineering documentation for the Order Tracking Screen. The product overview, run commands and live demo links are in the repository [README](../README.md). The short codemap is in [ARCHITECTURE.md](../ARCHITECTURE.md).

Last reviewed: 2026-12-05 (reconstructed from the code, see the Backfilled note in each ADR).

## What is in this folder

| Folder or file                                                             | What it holds                                                                                                                                      |
| -------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| [architecture/](architecture/README.md)                                    | arc42 architecture documentation, one file per section (12 sections). Start here.                                                                  |
| [adr/](adr/README.md)                                                      | Architecture Decision Records: why the system is built the way it is. Index table and blank template included.                                     |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix: each requirement linked to its design, code and tests.                                                           |
| [components/](components/)                                                 | Short per-component notes written before this folder existed. Kept as they are. Each note lists the path, role and collaborators of one component. |
| [screenshots/](screenshots/)                                               | PNG screenshots of the screen at 360 px and 430 px, used by the README.                                                                            |

### Component notes (existing)

These notes were already in the repository. They are linked here and not copied into the arc42 sections.

- [AppRoutes](components/AppRoutes.md)
- [OrdersScreen](components/OrdersScreen.md)
- [TrackingScreen](components/TrackingScreen.md)
- [DemoSwitcher](components/DemoSwitcher.md)
- [TrackingHooks](components/TrackingHooks.md)
- [SheetsAndFlows](components/SheetsAndFlows.md)
- [UIPrimitives](components/UIPrimitives.md)
- [OrderRepository](components/OrderRepository.md)
- [MockFixtures](components/MockFixtures.md)
- [ClientStateStore](components/ClientStateStore.md)
- [TrackingDomain](components/TrackingDomain.md)

Note: these files use Obsidian style `[[wiki links]]`. GitHub does not render those links, so they appear as plain text there.

## Docs as code

These rules apply to every change in this repository.

1. **Docs live in the repository.** They sit next to the code they describe. They are plain Markdown.
2. **Diagrams are Mermaid.** They are written inline in the Markdown, so GitHub renders them.
3. **Same pull request.** A change to behaviour, structure, configuration or deployment updates the matching doc in the same pull request as the code.
4. **New decisions get a new ADR.** Use [adr/template.md](adr/template.md) and the next free number. Never rewrite an accepted ADR. To change a decision, write a new ADR that supersedes it, and set the old one's status to `superseded by ADR-NNNN`.
5. **Requirements are traced.** Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md), with its design, implementation and test paths.
6. **Facts only.** Document what the code, configuration and README show. Mark inferences as `(inferred)`.
7. **No secrets.** Name environment variables, but never write their values.
