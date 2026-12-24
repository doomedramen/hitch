# The stray-commit message prints three steps

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | agent |
| Ticket | none (gap audit) |
| Status | to review |

## Decision

The message prints: copy the commit to a feature branch, run `hitch rebuild <env> --discard-stray-commits`, then promote the feature branch.

## Why

The human decided that the message explains how to keep the work, by moving it to a feature branch and promoting that. Promote makes the same check, so the middle step is needed for the advice to work.

## Alternatives considered

- Treat a commit as kept when the promoted branch holds the same change. It would mean guessing whether two commits are the same.

## Consequences

`docs/features/rebuild.md` states it. A test follows the three steps.
