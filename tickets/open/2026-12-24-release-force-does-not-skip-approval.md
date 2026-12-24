---
title: Separate skipping approval from overriding a lock in release
status: open
milestone: Trust
priority: P1
area: release
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-release-reports-what-happened.md
---

## Problem

`hitch release --force`, typed to get past a lock, also skips the approval requirement. The desktop app always passes it (`src/commands/release.rs`, `validate_preconditions`; `crates/hitch-desktop/src-tauri/src/main.rs:202`).

## Acceptance criteria

- [ ] `--force` overrides only the lock. `--skip-approval` is needed for the approval requirement, and the plan says when it is used.
- [ ] The desktop app overrides neither, and `just desktop-check` passes.
- [ ] `CHANGELOG.md` lists the break.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-force-does-not-skip-approval.md; docs/features/release.md, docs/features/desktop.md.

## Log

- 2026-12-24: filed.
