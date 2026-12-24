---
title: Treat a failed push as a failure
status: open
milestone: Trust
priority: P1
area: rebuild
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-ask-once.md
---

## Problem

When a push fails, the command exits 0 and origin is stale (docs/research/2026-12-24-first-hour-walkthrough.md, item 9; `src/utils/prelude.rs:1643`).

## Acceptance criteria

- [ ] A failed push exits 1, also when branches were held. The receipt says what was applied, what was not, and the command that finishes it. A test runs that command.
- [ ] A failed rebuild after a promote or demote exits 1 too.
- [ ] When settings cannot be pushed at the start of a command, it stops before changing anything else.
- [ ] `docs/features/json-output.md` and `CHANGELOG.md` list the new exit code.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-ask-once-before-pushing.md; docs/features/rebuild.md, docs/features/json-output.md.

## Log

- 2026-12-24: filed.
