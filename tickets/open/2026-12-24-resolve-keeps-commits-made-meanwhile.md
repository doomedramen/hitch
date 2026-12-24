---
title: Keep commits made on a branch while resolve is open
status: open
milestone: Trust
priority: P1
area: conflicts
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
---

## Problem

`hitch resolve <env> --continue`, on a clash with the base, replaces the feature branch with the rebased tip and force-pushes it. A commit made on that branch while the session was open is dropped silently. Reproduced on 2026-12-24. The code compares against the branch's current tip, not the tip the session started from (`src/commands/resolve.rs:414`, `src/utils/prelude.rs:1473`).

## Acceptance criteria

- [ ] `--continue` refuses when the branch moved, locally or on origin, since the session started. It lists the new commits, keeps the session, and says how to go on.
- [ ] The printed next step is followed in a test and ends with every commit on the branch.
- [ ] The existing resolve crash-recovery tests still pass.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/features/conflicts.md; docs/goals.md, "Must never happen" 1.

## Log

- 2026-12-24: filed.
