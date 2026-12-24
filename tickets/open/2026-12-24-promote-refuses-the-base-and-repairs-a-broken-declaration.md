---
title: Refuse promoting the base, and recover a declaration that has it
status: open
milestone: Trust
priority: P1
area: promote
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
---

## Problem

`hitch promote main dev` writes a declaration that Hitch then refuses to read. Every later command fails and `dev` stays locked, so only hand-editing `hitch-metadata` helps (docs/research/2026-12-24-first-hour-walkthrough.md, item 3). The planner checks only the environment (`src/operations/declaration.rs:368`; validation in `src/types.rs:503`).

## Acceptance criteria

- [ ] Promoting an environment's base, an environment branch as a feature, or `hitch-metadata` is refused before anything is written.
- [ ] A repository already broken this way can be repaired with `hitch demote <base> <env>`, and the error shown by other commands says so.
- [ ] No refusal leaves the environment locked.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/features/promote-demote.md; docs/goals.md, "Must never happen" 4. Promoting one environment into another stays allowed.

## Log

- 2026-12-24: filed.
