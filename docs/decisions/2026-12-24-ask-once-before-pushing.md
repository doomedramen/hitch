# Hitch asks once, before anything changes

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

A command that changes an environment shows its plan, including the push, and asks one plain
question. Yes does everything, no changes nothing. `--yes` skips the question. A push that
fails makes the command fail, and `hitch status` says the environment is not on the remote yet.

## Why

The human's choice in the spec interview. The stray-commit check now covers what the old
overwrite warning was for.

## Alternatives considered

- No question for promote, demote and rebuild, only for release. Quicker, but a mistyped
  environment goes live at once.

## Consequences

The separate push question goes away. `--no-push` still builds without pushing. The failure
exit code after a partly finished command is a breaking change and is listed in
`CHANGELOG.md`.
