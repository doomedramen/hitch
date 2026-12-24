---
title: Keep GitHub protection on when setup runs again
status: open
milestone: Trust
priority: P1
area: github
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
---

## Problem

Running `hitch setup` again first switches an active ruleset off. Declining the question that follows leaves the branches unprotected. A failed listing counts as "no rulesets", and a key missing on GitHub gives a ruleset nobody can get past (`src/commands/setup.rs:70-77,96,126,146-183`).

## Acceptance criteria

- [ ] An active ruleset stays active whatever the user answers.
- [ ] A failed listing stops the command.
- [ ] A local key that is not on GitHub is registered, or the command stops and says why.
- [ ] The printed activation hint is a command that exists.
- [ ] Tests use a stand-in for `gh`; no real repository is touched.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/features/github.md.

## Log

- 2026-12-24: filed.
