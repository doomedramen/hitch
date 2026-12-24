# A repository without a remote works without errors

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | agent |
| Ticket | none (spec interview) |
| Status | to review |

## Decision

When there is no `origin`, Hitch pushes nothing, fails nothing, and the plan says that there is no remote.

## Why

An easy start ranks third, and nothing was asked for that failed.

## Alternatives considered

Fail unless `--no-push` is given.

## Consequences

`docs/features/environments.md` states it.
