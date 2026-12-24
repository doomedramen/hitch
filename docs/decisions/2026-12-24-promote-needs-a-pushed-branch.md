# `hitch promote` refuses a branch that is not on the remote

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

When the repository has an `origin` and the branch is not on it, `hitch promote` refuses,
changes nothing, and prints `git push -u origin <branch>`.

## Why

The human's choice in the spec interview. Teammates cannot rebuild an environment that
contains a branch only one person has.

## Alternatives considered

- Hitch pushes the branch as part of the plan. Quicker, but someone who does not read the plan
  could publish unfinished work.

## Consequences

Without an `origin`, or with `--no-push`, a local branch can be promoted, because nothing is
shared.
