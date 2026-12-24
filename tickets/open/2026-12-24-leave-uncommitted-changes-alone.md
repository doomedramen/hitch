---
title: Stop stashing uncommitted changes
status: open
milestone: Trust
priority: P2
area: promote
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-find-every-clash-before-promoting.md
---

## Problem

Promote and demote stash the user's uncommitted changes and restore them afterwards. An interruption between the two hides the user's work (`src/commands/promote.rs:121`, `src/commands/demote.rs:88`).

## Acceptance criteria

- [ ] Promote and demote run with a dirty tree and leave staged, unstaged and untracked files exactly as they were.
- [ ] Standing on the environment branch itself with changes, the checkout is left alone and Hitch says so.
- [ ] No other command stashes.
- [ ] The rebuild that follows a promote, demote or approval also runs with a dirty tree. `rebuild` and `release` called directly keep asking for a clean tree.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-no-automatic-stash.md; AGENTS.md on resyncing checkouts.

## Log

- 2026-12-24: filed.
