---
title: Promote and demote when a declared branch has no local copy
status: open
milestone: Trust
priority: P1
area: promote
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-promote-refuses-the-base-and-repairs-a-broken-declaration.md
---

## Problem

In a fresh clone, `hitch promote` fails because an already promoted branch exists only on origin. A promoted branch that has since been deleted cannot be demoted. Reproduced on 2026-12-24 (docs/research/2026-12-24-first-hour-walkthrough.md, item 4; `src/operations/declaration.rs:476-489`).

## Acceptance criteria

- [ ] In a fresh clone, promote, demote and `rebuild --dry-run` work when every declared branch is on origin.
- [ ] A branch that exists nowhere can be demoted.
- [ ] While another declared branch is missing everywhere, a promote names it and the demote that removes it.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/features/promote-demote.md.

## Log

- 2026-12-24: filed.
