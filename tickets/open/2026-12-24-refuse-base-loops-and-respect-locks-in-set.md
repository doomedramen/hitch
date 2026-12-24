---
title: Refuse base loops, and respect locks in set
status: open
milestone: Trust
priority: P1
area: environments
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-add-refuses-an-existing-branch.md
---

## Problem

`hitch set dev --base dev` is accepted, and `hitch tree` then crashes with a stack overflow. Reproduced on 2026-12-24 (`src/commands/set.rs:63-65`, `src/commands/tree.rs:57-70`). `hitch set` also changes a locked environment.

## Acceptance criteria

- [ ] A base that is the environment itself, or that leads back to it through others, is refused by `set` and `add`.
- [ ] `hitch tree` on a declaration that already has a loop names the loop and the command that repairs it, and does not crash.
- [ ] `hitch set` refuses a locked environment, names the holder, and accepts `--force`.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-set-respects-a-lock.md; docs/features/environments.md.

## Log

- 2026-12-24: filed.
