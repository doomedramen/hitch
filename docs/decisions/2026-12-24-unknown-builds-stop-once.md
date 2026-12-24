# Hitch stops once when it cannot tell which commits are its own

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | agent |
| Ticket | none (spec interview) |
| Status | to review |

## Decision

When an environment has no build record, as after a build by an older Hitch, a rebuild lists the commits that are in neither the base nor a promoted branch, and stops. `--discard-stray-commits` goes ahead.

## Why

Safe comes first in `docs/goals.md`, and the human decided that stray commits stop a rebuild.

## Alternatives considered

Rebuild and say that the check was not possible.

## Consequences

`docs/features/rebuild.md` states it.
