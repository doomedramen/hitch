# The contracts freeze at version 3.0

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

Milestones run in this order: Trust, First hour, Clear history and 3.0, Desktop. Flags, exit
codes, `hitch.json` and JSON fields freeze at 3.0, at the end of the third.

## Why

The human's choice in the spec interview. The first two milestones both change commands, so an
earlier freeze would lock in things already known to change.

## Alternatives considered

None were put forward.

## Consequences

Releases before 3.0 may break scripts, and `CHANGELOG.md` lists each break.
