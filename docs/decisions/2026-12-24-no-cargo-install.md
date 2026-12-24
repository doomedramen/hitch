# Hitch is not installed through crates.io

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

The `cargo install hitch` line is removed from every document. The install paths are Homebrew
and the installers and downloads of the GitHub release, for macOS and Linux.

## Why

The human's choice in the spec interview. The crate name `hitch` belongs to someone else, so
the line installs their tool.

## Alternatives considered

- Also publish under a free name such as `git-hitch`. It needs an account and one more step
  in every release.

## Consequences

`README.md`, `SKILL.md` and `DEVELOPMENT.md` change.
