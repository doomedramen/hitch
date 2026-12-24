# `hitch branch --to` is removed

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (gap audit) |
| Status | accepted |

## Decision

`hitch branch` only creates and checks out a branch. The `--to` flag, which also added it to
environments, is removed.

## Why

The human's choice in the spec interview. A new branch holds no work and is not on the remote,
so promote would refuse it.

## Alternatives considered

- Keep the flag, push the new branch, and apply promote's lock and approval checks.

## Consequences

A breaking change, listed in `CHANGELOG.md`. The next step is `hitch promote` after a push.
