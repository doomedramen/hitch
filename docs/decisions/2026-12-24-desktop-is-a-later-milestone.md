# The desktop app waits for a later milestone and must keep building

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

The desktop app gets no new work now. Core changes must not break its build. It gets its
own milestone once the CLI start is smooth.

## Why

The human's choice in the spec interview.

## Alternatives considered

- Keep it building with no milestone planned.
- Make it a full part of the product now.
- Drop it.

## Consequences

A ticket that changes the core API runs `just desktop-check`. `ROADMAP.md` carries a
desktop milestone after the CLI ones.
