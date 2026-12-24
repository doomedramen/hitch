---
title: Show an environment that is not on the remote yet
status: open
milestone: Trust
priority: P1
area: inspection
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-fail-on-a-failed-push.md
---

## Problem

`hitch status` says "up to date" while origin is stale, and a repository without an `origin` repeats push warnings on every command (`src/core/state.rs:312-337`).

## Acceptance criteria

- [ ] `hitch status` names an environment whose local build is not on origin, offline, in text and JSON. A local branch that is only older than a teammate's build is not flagged.
- [ ] Without an `origin`, nothing is pushed, nothing fails, and the plan says once that there is no remote.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-ask-once-before-pushing.md, docs/decisions/2026-12-24-no-remote-is-not-a-failure.md; docs/features/inspection.md.

## Log

- 2026-12-24: filed.
