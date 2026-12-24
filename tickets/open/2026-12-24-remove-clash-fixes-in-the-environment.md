---
title: Remove peer clash fixes and saved resolutions
status: open
milestone: Trust
priority: P1
area: conflicts
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-resolve-keeps-commits-made-meanwhile.md
---

## Problem

Clashes between branches are now fixed in the branches. The code still fixes them in the environment, where the fix does not last.

## Acceptance criteria

- [ ] The peer mode of `hitch resolve` is gone. For a peer clash it changes nothing and prints the remedies from the decision.
- [ ] `--record`, `--share`, `hitch resolutions`, `--replay-resolutions`, `hitch doctor --max-resolution-age-days` and signed resolutions are gone from code, help, README, SKILL.md and AGENTS.md.
- [ ] A `hitch.json` that holds `require_signed_resolutions` still loads.
- [ ] Existing `refs/hitch/resolutions/*` are left alone, and a peer session left open by an older version can still be aborted.
- [ ] JSON loses `resolution_keys` and the replayed branches; `schema_version` goes up and `docs/features/json-output.md` matches.
- [ ] `CHANGELOG.md` lists the break.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-clashes-are-fixed-in-the-branches.md; docs/features/conflicts.md.

Write the remedy text once, in the shared renderer. 2026-12-24-clash-advice-that-works.md then uses it everywhere.

## Log

- 2026-12-24: filed.
