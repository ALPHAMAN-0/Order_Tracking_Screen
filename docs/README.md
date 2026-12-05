# Order Tracking Screen: documentation

The Order Tracking Screen is a mobile-width Next.js page that shows a customer the status of an order, its delivery estimate and the next actions. It has no backend: a mock repository stands in for the order API, and customer actions are kept on the device. The main technologies are Next.js 16, React 19, TypeScript and Tailwind CSS v4.

## The five pillars

| #   | Pillar       | What it answers                                              | Start here                                   |
| --- | ------------ | ------------------------------------------------------------ | -------------------------------------------- |
| 1   | Docs as Code | How these docs are written, reviewed and kept current        | [01-docs-as-code](01-docs-as-code/README.md) |
| 2   | arc42        | The whole architecture, in 12 standard sections              | [02-arc42](02-arc42/README.md)               |
| 3   | C4 model     | Architecture diagrams: context, containers, components, code | [03-c4-model](03-c4-model/README.md)         |
| 4   | ADR (MADR)   | Why each significant technical decision was made             | [04-adr](04-adr/README.md)                   |
| 5   | RTM          | Requirement, design, code and test, and the gaps             | [05-rtm](05-rtm/README.md)                   |

## Where to start

| You are                  | Read                                                                                                                                                           |
| ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| New to the project       | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md)                                                                              |
| Reviewing or testing     | [Traceability matrix](05-rtm/README.md)                                                                                                                        |
| Running or deploying it  | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md)                                                                                                     |

## Other documentation

These files were written by the project and are not part of the five pillars. They are kept as they are.

- [components/](components/): eleven short per-component notes, written before this folder existed. Each one lists the path, role and collaborators of one component. The notes use Obsidian-style `[[wiki links]]`, which GitHub does not render.
- [screenshots/](screenshots/): PNG screenshots of the screen at 360 px and 430 px, used by the repository README.
- [README.md](../README.md): the product overview, the situations the screen handles, and the commands to run it.
- [ARCHITECTURE.md](../ARCHITECTURE.md): a short codemap, the rules R1 to R10, and where new code goes.
- [AI_PROMPT_HISTORY.md](../AI_PROMPT_HISTORY.md): the original task brief and the history of the prompts used to build the project.
- [CLAUDE.md](../CLAUDE.md) and [AGENTS.md](../AGENTS.md): notes for AI coding agents that work in the repository.

## Status

| Generated  | Commit    | Scope                                                                      |
| ---------- | --------- | -------------------------------------------------------------------------- |
| 2026-12-06 | `83180fa` | Whole repository. Migrated from the 2026-12-05 layout to the five pillars. |
