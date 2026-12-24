# Hitch no longer stashes uncommitted changes

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | agent |
| Ticket | none (gap audit) |
| Status | to review |

## Decision

Promote and demote leave uncommitted changes exactly as they are. They do not stash and restore them.

## Why

The quality bar: Hitch never touches files the user is working on. These commands build outside the checkout, so they do not need a clean tree.

## Alternatives considered

- Keep the stash and test that restoring it loses nothing.

## Consequences

`docs/features/promote-demote.md` states it. When the user stands on the environment branch itself with changes, Hitch leaves the checkout alone and says so, as `AGENTS.md` describes.
