---
title: Make doctor, guard, pr and push report failures
status: open
milestone: Trust
priority: P2
area: github
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-setup-never-switches-protection-off.md
---

## Problem

`hitch doctor` exits 0 when checks fail, and says "All checks passed" when the declaration cannot be read. `hitch guard <unknown>` passes. `hitch pr` and `hitch push` push even with `--no-push` (`src/commands/doctor.rs:235-245`, `guard.rs:72-80`, `pr.rs:36-45`, `push.rs:18-34`).

## Acceptance criteria

- [ ] `doctor` checks that the declaration can be read, and exits 1 when any check fails.
- [ ] `guard` fails for an unknown environment and works in a hook while another Hitch command runs.
- [ ] `pr --no-push` pushes nothing. `push --no-push` is refused. `pr` stops when its push fails.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/features/github.md, docs/features/housekeeping.md.

## Log

- 2026-12-24: filed.
