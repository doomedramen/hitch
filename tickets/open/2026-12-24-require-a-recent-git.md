---
title: Name the Git version Hitch needs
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

Hitch composes with `git merge-tree --write-tree`, which needs Git 2.38. Nothing checks this, so older systems such as Ubuntu 22.04 get a confusing error.

## Acceptance criteria

- [ ] Every command that needs a repository stops at once on an older Git and names both versions.
- [ ] Help and shell completion work with any Git.
- [ ] Vendor suffixes such as `(Apple Git-157)` are understood; a version that cannot be read does not block.
- [ ] README.md states the requirement.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-supported-systems-and-versions.md.

## Log

- 2026-12-24: filed.
