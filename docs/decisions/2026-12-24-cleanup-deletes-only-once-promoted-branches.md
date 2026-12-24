# `hitch cleanup` deletes only branches that were once promoted

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

`hitch cleanup` lists and deletes a local branch only when it was once promoted, is no longer
in any environment, and is fully merged. It leaves every other branch alone.

## Why

The human's choice in the spec interview.

## Alternatives considered

- Every merged branch that is in no environment, as before.

## Consequences

"Once promoted" is read from the history of `hitch-metadata`. A merged branch that was never
promoted is deleted by hand.
