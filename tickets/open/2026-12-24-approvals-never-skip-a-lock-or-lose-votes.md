---
title: Approvals respect locks and the people involved
status: open
milestone: Trust
priority: P1
area: approvals
created: 2026-12-24
raised-by: agent
owner: unassigned
branch:
rejections: 0
---

## Problem

`hitch approvals approve` changes a manually locked environment. Anyone can refresh a request and wipe its votes. An approved request whose branch moved is stuck: it can be neither applied, refreshed, rejected nor cancelled (`src/commands/approvals/approve.rs:227`, `refresh.rs:24-83`, `src/utils/authorization.rs:70-103`).

## Acceptance criteria

- [ ] A vote on a request for a locked environment is recorded. Applying or refreshing it is refused until the lock is gone.
- [ ] Only the requester or a listed approver may apply or refresh. The refusal names who can.
- [ ] An approved request whose branch moved can be refreshed, rejected or cancelled.
- [ ] `refresh` accepts the short id that `list` prints.
- [ ] `approvals cleanup` keeps approved requests that were not applied, unless `--include-pending` is given.
- [ ] The next step printed for a stale plan is a command that exists.
- [ ] Each point above has a test that fails without the change, where it can be tested.
- [ ] The matching lines under "Differs from the code today" are removed, and AGENTS.md matches the code.

## Notes

docs/decisions/2026-12-24-only-people-involved-act-on-a-request.md; docs/features/approvals.md.

## Log

- 2026-12-24: filed.
