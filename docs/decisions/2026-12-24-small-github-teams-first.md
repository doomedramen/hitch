# Small GitHub teams are the first audience

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

The first teams to win are small GitHub teams: roughly 2 to 15 developers with
environment branches such as `dev` and `qa` that deploy on push.

## Why

The human's choice in the spec interview. It fits what Hitch already does.

## Alternatives considered

- Larger teams with protected environments. They need enforced approvals and audit
  trails.
- Teams on any Git host. The pull request and protection features would need a second
  implementation.

## Consequences

The first hour of use on a GitHub repository matters most.
