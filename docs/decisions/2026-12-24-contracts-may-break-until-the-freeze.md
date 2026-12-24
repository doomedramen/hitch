# Contracts may break until a freeze version the human chooses

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

Flags, exit codes, `hitch.json` and JSON fields may change while few people depend on
them. Known warts are fixed now. The contracts freeze at a version the human chooses.

## Why

The human's choice in the spec interview.

## Alternatives considered

- Stable within a major version from now on.
- Deprecate with a warning, then remove.

## Consequences

Every break is listed in `CHANGELOG.md`. An existing `hitch.json` must still load, because
losing a team's declaration would break the first priority. JSON values get one spelling
before the freeze.
