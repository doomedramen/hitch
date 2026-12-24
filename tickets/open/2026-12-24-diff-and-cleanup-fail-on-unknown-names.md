---
title: Make diff and cleanup fail on names they cannot find
status: open
milestone: Trust
priority: P2
area: inspection
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
---

## Problem

`hitch diff` on a branch that exists only on origin prints a warning and exits 0. `hitch cleanup --env <typo>` does nothing and exits 0 (`src/commands/diff.rs:69-87`, `src/operations/cleanup.rs:573-582`).

## Acceptance criteria

- [ ] `diff` compares a branch that exists only on origin.
- [ ] `diff` exits 1 for a name that exists nowhere, and `cleanup --env` for an unknown environment.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/features/inspection.md, docs/features/housekeeping.md; docs/goals.md, "Must never happen" 2.

## Log

- 2026-12-24: filed.
