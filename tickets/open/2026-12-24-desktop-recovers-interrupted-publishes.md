---
title: Recover interrupted publishes in the desktop app
status: open
milestone: Trust
priority: P2
area: desktop
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-release-force-does-not-skip-approval.md
---

## Problem

The desktop app's operations skip the recovery that the command line runs before every change, so an interrupted publish stays half done (`crates/hitch-desktop/src-tauri/src/main.rs:106`).

## Acceptance criteria

- [ ] The app runs the same recovery before each operation that changes something, and shows what was recovered.
- [ ] `just desktop-check` passes. No other desktop work is part of this ticket.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/features/desktop.md; docs/decisions/2026-12-24-desktop-is-a-later-milestone.md.

## Log

- 2026-12-24: filed.
