---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

The repository already makes structural choices that are not obvious from the code alone: the pure domain layer, the single clock rule and the lint boundary rules. The rules live in `ARCHITECTURE.md`, `CLAUDE.md` and `eslint.config.mjs`, but nothing recorded why they were chosen or what else was considered. Later changes could undo them without anyone noticing. How should decisions be recorded so that the reasons stay next to the code and are easy to review?

## Decision Drivers

- The reasons must sit next to the code so reviewers can judge a change against them.
- Records must be plain text that diffs and reviews like code.
- Each record needs a status and a date, so a changed decision is visible.

## Considered Options

- MADR (Markdown Architectural Decision Records) in `docs/04-adr/` (chosen)
- Nygard-style ADRs
- A wiki page outside the repository
- No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed in the same commit (or pull request) as the code, and has a known structure that records the options and trade-offs, not only the result.

### Consequences

- Good, because every significant decision has a dated, reviewable record.
- Good, because new contributors can read why the design is the way it is.
- Bad, because each significant change needs a short extra document.

### Confirmation

Changes that alter the architecture include a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record, and the checker in the documentation workflow fails when a record is missing from the index.

## Pros and Cons of the Options

### Nygard-style ADRs

- Good, because the format is short (context, decision, consequences).
- Bad, because it has no standard place for the options that were considered (inferred).

### A wiki page outside the repository

- Good, because it is easy to edit without a commit (inferred).
- Bad, because it drifts from the code and is not reviewed with the code change (inferred).

### No written records

- Good, because nothing needs to be written.
- Bad, because the reasons for the layer rules and the clock rule are lost (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `ARCHITECTURE.md`, `CLAUDE.md`, `eslint.config.mjs`, and the commit that first adds `docs/adr/` (2026-12-05). This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The earlier rules in `ARCHITECTURE.md` date from 2026-09-23. The original reasoning was not recorded; points marked (inferred) are reconstructed. MADR: https://adr.github.io/madr/
