# Supported systems, Git versions and Hitch versions

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

1. macOS and Linux are supported. A failure on either blocks a milestone. Windows is not
   supported for now: releases stop shipping a Windows build, and CI stops testing on it.
2. Git 2.38 or newer is required. On an older Git, Hitch stops at once and names the version
   it needs.
3. Only the latest Hitch version gets fixes.

## Why

The human's choice in the spec interview. Composition uses `git merge-tree --write-tree`,
which first appeared in Git 2.38.

## Alternatives considered

- Windows fully supported. Chosen at first, then dropped by the human in the same interview.
- Windows as best effort, so that a problem only on Windows does not hold up a milestone.

## Consequences

`README.md` states the systems and the Git version, and `SECURITY.md` names the latest
version. `dist-workspace.toml` and `.github/workflows/ci.yml` drop Windows, and `CHANGELOG.md`
says so. Ubuntu 22.04 users need a newer Git than the one it ships.
