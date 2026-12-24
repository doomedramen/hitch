---
title: Push and read build records through origin
status: open
milestone: Trust
priority: P1
area: rebuild
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
---

## Problem

The record of what a build contained (`refs/hitch/state/<env>`, `src/utils/build_record.rs`) stays on the machine that built it. A teammate's Hitch cannot tell Hitch's commits from stray ones, which the stray-commit check needs.

## Acceptance criteria

- [ ] A publish pushes the build record with the environment branch. When either is refused, the push counts as failed.
- [ ] A repository protected by `hitch setup` can still publish.
- [ ] A corrupt or newer-format record is reported, never guessed at.
- [ ] The recovery tests cover an interruption between the parts.
- [ ] Commands that contact origin read the record when it is newer than the local one. `hitch status` stays offline: in a fresh clone it says that the record has not been fetched yet and names a command that fetches it.
- [ ] The record keeps the tips of earlier builds, so that a teammate's older copy of the environment branch is recognised as Hitch's own.
- [ ] `hitch push <env>` pushes the build record too.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-build-records-are-shared.md; AGENTS.md on `read_state` and the state ref.

The exit code for a refused push is settled in 2026-12-24-fail-on-a-failed-push.md.

## Log

- 2026-12-24: filed.
