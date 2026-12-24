---
title: Make a partly failed release tell the truth
status: open
milestone: Trust
priority: P1
area: release
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-fail-on-a-failed-push.md
---

## Problem

When the push of the target fails, a release still removes the branches from environments and exits 0. The tag is created before the target is published, so a failed publish leaves it behind (`src/operations/release.rs:1083,1158,1186-1200`, `src/commands/release.rs:117`).

## Acceptance criteria

- [ ] Branches leave environments only once the target is published and pushed, or when no push was asked for.
- [ ] No tag is left behind when publishing the target fails.
- [ ] A failed push or dependent rebuild exits 1, and the receipt says what is still to do.
- [ ] With `--squash`, released branches leave the environments too.
- [ ] The recovery tests cover an interruption around the push.
- [ ] Running the same release again after a failed push finishes it, without a second merge or tag. The receipt names that command.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/features/release.md; docs/goals.md, "Must never happen" 2.

## Log

- 2026-12-24: filed.
