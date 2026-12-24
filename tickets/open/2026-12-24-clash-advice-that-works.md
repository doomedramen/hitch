---
title: Print remedies for a clash that work when followed
status: open
milestone: Trust
priority: P1
area: promote
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
blocked-by: 2026-12-24-remove-clash-fixes-in-the-environment.md, 2026-12-24-promote-and-demote-without-local-copies.md
---

## Problem

A promote refused for a clash with a peer advises a rebase that leads to the same refusal and carries the peer's commits along. A refused release advises rebasing onto the target, which changes nothing (docs/research/2026-12-24-first-hour-walkthrough.md, items 5 and 7; `src/core/render.rs:550-562`, `src/operations/release.rs:950-955`).

## Acceptance criteria

- [ ] The refusal names the clashing files and every branch involved, and prints the two remedies of the decision, including that the branches then ship together.
- [ ] `rebuild`, `conflicts`, `why`, `status` and `release` give the same advice for a peer clash.
- [ ] A test follows each remedy until the promote, and then the release, succeeds.
- [ ] When branches promoted together clash with each other, the advice is to merge one into the other and promote the merged one.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-promote-refuses-a-clash-with-working-advice.md; docs/research/2026-12-24-reliability-of-resolving-in-the-environment.md.

The shared remedy text is written in 2026-12-24-remove-clash-fixes-in-the-environment.md.

## Log

- 2026-12-24: filed.
