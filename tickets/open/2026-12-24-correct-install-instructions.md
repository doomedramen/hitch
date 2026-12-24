---
title: Replace the install line that installs someone else's tool
status: open
milestone: Trust
priority: P1
area: docs
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
---

## Problem

`cargo install hitch` installs an unrelated crate by another author. README.md:206, SKILL.md:224 and DEVELOPMENT.md:359 all offer it.

## Acceptance criteria

- [ ] No document offers `cargo install hitch`.
- [ ] README.md and SKILL.md show Homebrew, and the shell installer and downloads of the GitHub release.
- [ ] `SECURITY.md` says that only the latest version gets fixes.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-no-cargo-install.md, docs/decisions/2026-12-24-supported-systems-and-versions.md.

## Log

- 2026-12-24: filed.
