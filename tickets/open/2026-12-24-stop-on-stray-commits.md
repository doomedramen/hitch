---
title: Stop a rebuild that would drop commits Hitch did not make
status: open
milestone: Trust
priority: P1
area: rebuild
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-share-build-records-through-origin.md
---

## Problem

A commit made directly on an environment branch is not noticed by `hitch status`, and the next rebuild drops it (docs/research/2026-12-24-first-hour-walkthrough.md, item 12; `src/utils/prelude.rs:1678-1740`).

## Acceptance criteria

- [ ] `rebuild`, `promote`, `demote`, `approvals approve` and a release's dependent rebuilds check the branch, locally and on origin, and stop before changing anything. They name each commit and its author.
- [ ] The message prints the three steps of the decision, and a test follows them until the work is in the environment again.
- [ ] `hitch rebuild <env> --discard-stray-commits` rebuilds without the commits.
- [ ] Without a build record, Hitch stops once and lists the commits in neither the base nor a promoted branch.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-stray-commits-stop-a-rebuild.md, docs/decisions/2026-12-24-stray-commit-steps.md, docs/decisions/2026-12-24-unknown-builds-stop-once.md; docs/features/rebuild.md.

## Log

- 2026-12-24: filed.
