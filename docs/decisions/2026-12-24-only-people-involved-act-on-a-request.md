# Only the requester or an approver may apply or refresh an approval request

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

Applying or refreshing an approval request is refused for anyone who is neither its requester
nor a listed approver. The refusal names who can do it.

## Why

The human's choice in the spec interview. It prevents accidents such as someone else wiping
the votes.

## Alternatives considered

- Anyone on the team, as before.

## Consequences

This stays a coordination aid. Identity comes from local Git settings, so enforcement still
belongs to the Git host.
