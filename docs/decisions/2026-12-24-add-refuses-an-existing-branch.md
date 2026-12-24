# `hitch add` refuses when the branch already exists

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

When a branch with the environment's name already exists, locally or on origin, `hitch add`
stops, says that the branch already exists, and changes nothing. There is no flag to replace
or adopt it. The team decides what to do with its branch.

## Why

The human's choice in the spec interview. Today the next promote overwrites the branch and
its own commits vanish from origin without a warning.

## Alternatives considered

- A flag that replaces the branch and keeps a backup. Chosen at first, then dropped by the
  human in the same interview as unnecessary.
- A flag that adopts the branch, with Hitch proposing which merged feature branches to
  declare.
- Creating environments only under new names.

## Consequences

`docs/features/environments.md` describes the refusal.
