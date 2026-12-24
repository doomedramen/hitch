# A commit Hitch did not put on an environment branch stops the rebuild

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

Before Hitch replaces an environment branch, it checks the branch, locally and on origin, for
commits that Hitch did not put there. If it finds any, it stops, changes nothing, names each
commit and its author, and explains how to keep the work: move it to a feature branch and
promote that. A flag rebuilds without the commits. `hitch status` shows them too.

## Why

The human's choice in the spec interview. It follows the first priority: never lose work.

## Alternatives considered

- Warn, rebuild anyway, and say how to get the commits back. Nobody is blocked, but the work
  still disappears from the live environment.

## Consequences

Promote, demote, rebuild and a release's dependent rebuilds all make this check. One stray
commit blocks changes to that environment until someone deals with it.
