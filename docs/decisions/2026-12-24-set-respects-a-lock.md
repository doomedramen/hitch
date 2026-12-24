# `hitch set` refuses a locked environment

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | agent |
| Ticket | none (spec interview) |
| Status | to review |

## Decision

`hitch set` refuses when the environment is locked, unless `--force` is given.

## Why

The quality bar: Hitch never changes a locked environment without being told to.

## Alternatives considered

Allow it with a note, as today.

## Consequences

`docs/features/environments.md` states it.
