# `hitch release --force` overrides a lock, not an approval

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | agent |
| Ticket | none (spec interview) |
| Status | to review |

## Decision

`--force` overrides only the lock. Skipping approval needs its own flag, `--skip-approval`.

## Why

The quality bar: Hitch never skips an approval without being told to.

## Alternatives considered

One flag for both, with the plan saying that approval is skipped.

## Consequences

`docs/features/release.md` states it. It is a breaking change.
