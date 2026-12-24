---
title: Let someone clear another person's stale lock
status: open
milestone: Trust
priority: P1
area: environments
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-refuse-base-loops-and-respect-locks-in-set.md
---

## Problem

`hitch unlock` refuses a lock held by someone else and has no way past it, so a lock left by a person who is away needs hand-editing (`src/operations/metadata.rs:270-283`).

## Acceptance criteria

- [ ] `hitch unlock <env> --force` clears a lock held by someone else. The plan names the holder and since when.
- [ ] Without `--force` the refusal names the holder and that command.
- [ ] `hitch log` shows who cleared a manual lock.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/features/environments.md; docs/goals.md, "Must never happen" 4.

## Log

- 2026-12-24: filed.
