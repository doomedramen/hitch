---
title: Find every clash before promoting, and blame the right branch
status: open
milestone: Trust
priority: P1
area: promote
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-clash-advice-that-works.md
---

## Problem

The first branch promoted into an empty environment is not checked for clashes, and branches promoted together are not checked against each other. A peer that is only out of date can be blamed (`src/operations/declaration.rs:504-512`, `src/utils/prelude.rs:774`).

## Acceptance criteria

- [ ] The first branch promoted into an environment is checked against the base.
- [ ] Branches promoted together are checked against each other, and none is added when any clashes.
- [ ] A peer that is only out of date with the base is not blamed.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/features/promote-demote.md, docs/features/conflicts.md. "Accurate conflict predictions" in docs/knowledge.md lists the last point under milestone 3; it is done here because the advice depends on it.

## Log

- 2026-12-24: filed.
