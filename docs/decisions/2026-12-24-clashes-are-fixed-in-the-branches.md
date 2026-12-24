# Clashes between branches are always fixed in the branches

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

When two branches already in an environment start to clash, Hitch gives the same advice as
for a refused promote: fix it in the branches. Fixing a clash inside the environment branch is
removed, and with it saved resolutions and their replay. `hitch resolve` keeps one job:
helping a developer update a branch that clashes with the base.

## Why

The human's choice in the spec interview. A fix made only in the environment does not last
([finding](../research/2026-12-24-reliability-of-resolving-in-the-environment.md)).

## Alternatives considered

- Keep it and make it dependable: replay on every rebuild, check that no input moved, show
  the difference before publishing. More work, and a release would still ignore the fix.

## Consequences

- Removed: the peer mode of `hitch resolve`, `--record`, `--share`, `hitch resolutions`,
  `hitch rebuild --replay-resolutions`, the resolution age check in `hitch doctor`, and
  `require_signed_resolutions`.
- A `hitch.json` that still holds `require_signed_resolutions` must keep loading.
- Holding a branch that starts to clash stays as it is: the rebuild leaves it out and says so.
- The change is breaking and is listed in `CHANGELOG.md`.
