# Build records are shared through origin

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | agent |
| Ticket | none (gap audit) |
| Status | to review |

## Decision

The record of what a build contained is pushed to `origin` together with the environment branch, and read from there when it is newer than the local one.

## Why

The human decided that stray commits stop a rebuild. Without a shared record, a teammate's Hitch would take Hitch's own commits for stray ones and stop every time.

## Alternatives considered

- Mark Hitch's commits in their message and trust the mark. It is easily copied, and it misses a commit someone amended.

## Consequences

`docs/features/rebuild.md` states it. A failed push of the record is a failed push.
