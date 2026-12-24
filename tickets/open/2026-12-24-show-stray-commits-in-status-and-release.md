---
title: Show stray commits in status, and leave them out of a release
status: open
milestone: Trust
priority: P1
area: rebuild
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-stop-on-stray-commits.md
---

## Problem

The check for stray commits stops a rebuild, but `hitch status` still says "up to date", and a release would stop half way through its dependent rebuilds.

## Acceptance criteria

- [ ] `hitch status` names stray commits, offline, in text and JSON.
- [ ] A release plan leaves out an environment that has stray commits, says so, and names the command to run.
- [ ] `docs/features/json-output.md` describes the new fields.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-stray-commits-stop-a-rebuild.md; docs/features/inspection.md, docs/features/release.md.

## Log

- 2026-12-24: filed.
