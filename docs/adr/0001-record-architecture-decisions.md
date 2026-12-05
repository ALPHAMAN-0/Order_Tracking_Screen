# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the date above is the date this record was created.

## Context

The repository already makes structural choices that are not obvious from the code alone, such as the pure domain layer, the clock rule and the lint boundary rules. These rules live in ARCHITECTURE.md, CLAUDE.md and eslint.config.mjs. Nothing records why they were chosen or what was considered. Later changes could undo them without anyone noticing.

## Decision

We record each significant architecture decision as a numbered ADR in `docs/adr/`, in the Nygard format described in [template.md](template.md). Accepted ADRs are never rewritten. A changed decision gets a new ADR that supersedes the old one.

## Alternatives Considered

### Alternative 1: Keep the rules only in ARCHITECTURE.md

- **Pros**: One file to maintain. Already exists.
- **Cons**: It lists rules but not the reasons or the alternatives. It has no status or history.
- **Why not**: The rules need the reasons next to them so reviewers can judge a change. (inferred)

### Alternative 2: Use a wiki outside the repository

- **Pros**: Easy to edit without a pull request.
- **Cons**: Drifts from the code. Not reviewed with the code change.
- **Why not**: The project rule is that docs change in the same pull request as the code. (inferred)

## Consequences

### Positive

- Decisions have a reason, a status and a date.
- Reviewers can point to an ADR when a change would break a decision.

### Negative

- Every significant decision needs a short written record.

### Risks

- ADRs can become stale if they are not updated when code changes. The docs-as-code rules in [docs/README.md](../README.md) address this.
