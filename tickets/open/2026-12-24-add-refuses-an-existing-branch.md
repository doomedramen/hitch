---
title: Refuse to add an environment whose branch already exists
status: open
milestone: Trust
priority: P1
area: environments
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
---

## Problem

`hitch add dev` accepts an existing `dev`, and the next promote replaces `origin/dev`. Commits only on `dev` vanish from origin. Reproduced on 2026-12-24 (docs/research/2026-12-24-first-hour-walkthrough.md, item 2). `hitch init --environments` has the same gap and also skips name validation (`src/operations/metadata.rs:546-575`, `src/commands/init.rs:56-60`).

## Acceptance criteria

- [ ] `hitch add` and `hitch init --environments` refuse when the branch exists locally or on origin, say that it already exists, and write nothing.
- [ ] When origin cannot be reached, the command fails and changes nothing; with `--no-push` it uses the last known state of origin and says so.
- [ ] `init --environments` applies the same name rules as `add`.
- [ ] There is no flag to replace or adopt the branch.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-add-refuses-an-existing-branch.md; docs/features/environments.md.

## Log

- 2026-12-24: filed.
