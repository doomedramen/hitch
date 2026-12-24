# Promoting an environment into another adds what is missing

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

`hitch promote <environment> <environment>` adds the branches the target does not have yet and
names those already there. It removes nothing. If any new branch clashes, none is added.

## Why

The human's choice in the spec interview. The command failed as soon as the two environments
shared a branch.

## Alternatives considered

- Fail when any branch is already there, as before.

## Consequences

When every branch is already there, Hitch says that there is nothing to do. New branches are
checked against each other as well as against the target.
