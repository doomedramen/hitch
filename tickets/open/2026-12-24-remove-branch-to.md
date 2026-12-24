---
title: Remove the --to flag of hitch branch
status: open
milestone: Trust
priority: P2
area: housekeeping
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
---

## Problem

`hitch branch <name> <from> --to <env>` changes a locked or approval-gated environment without
any check, and does so after it has already created the branch. Reproduced on 2026-12-24
(`src/commands/branch.rs:26-45`). The flag is no longer wanted.

## Acceptance criteria

- [ ] `--to` is gone from the code, the help, the completions, README.md, SKILL.md and
      AGENTS.md.
- [ ] `hitch branch <name> <from>` still creates and checks out the branch, and then names
      `git push -u origin <name>` and `hitch promote <name> <env>` as the next steps.
- [ ] `CHANGELOG.md` lists the break.
- [ ] The matching lines under "Differs from the code today" are removed.

## Notes

docs/decisions/2026-12-24-remove-branch-to.md; docs/features/housekeeping.md.

## Log

- 2026-12-24: filed.
