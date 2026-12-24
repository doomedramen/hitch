# `hitch status --diff` is removed

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

The `--diff` flag of `hitch status` is removed. `hitch log` shows what changed.

## Why

The human's choice in the spec interview. The flag fails in a normal checkout, and `hitch log`
already covers it.

## Alternatives considered

- Fix it to compare with the previous declaration.

## Consequences

A breaking change, listed in `CHANGELOG.md`. The `hitch diff` command is not affected.
