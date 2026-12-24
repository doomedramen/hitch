# Approvals

An environment can require that promotions and demotions be approved by named people before they apply. Hitch then files a request, collects approvals, and applies the change when the threshold is met. It is a coordination and audit aid, not a security control: identity is `git config user.email`, and anyone who can push `hitch-metadata` can edit the state (SECURITY.md). `--json` is honoured only by `approvals approve`: see [json-output.md](json-output.md).

## Commands and flags

| Command | Arguments and flags | Default |
| --- | --- | --- |
| `hitch set <env>` | `--requires-approval <true\|false>`, `--min-approvals <n>`. INFERRED: `--add-approver <email>`, `--remove-approver <email>`, `--set-approvers <email>` (repeatable), `--dry-run` | off, min 1, no approvers |
| `hitch approvals list` | INFERRED: `--all`, `--environment <env>`, `--status <pending\|approved\|applied\|rejected\|cancelled>`, `--format <table\|json>` | pending only, table |
| `hitch approvals status <id>` | | |
| `hitch approvals approve <id>` | INFERRED: `--comment <text>` | |
| `hitch approvals reject <id> <reason>` | INFERRED: reason required, 10 to 1000 characters | |
| `hitch approvals cancel <id>` | | asks to confirm |
| `hitch approvals refresh <id>` | | |
| `hitch approvals cleanup` | INFERRED: `--older-than <days>`, `--include-pending`, `--dry-run` | 90 days |

## Behaviour

INFERRED unless README.md states it.

1. Turn it on: add approvers and require approval in one `set`, for example `hitch set prod --add-approver a@x.com --add-approver b@x.com --requires-approval true --min-approvals 2`.
2. `hitch promote` or `hitch demote` into that environment plans "Needs approval". Hitch [asks once](../decisions/2026-12-24-ask-once-before-pushing.md). On confirm it files one pending request per branch and changes nothing else. Promoting an environment name files a request for each of its branches, all or none.
3. A request stores the base commit, the commit of the requested branch and of each promoted branch, whether composing them would hold anything, and the threshold at that moment. Later changes to `--min-approvals` do not change it.
4. An approver runs `approvals approve <id>`. The ID may be a unique prefix.
5. Below the threshold, the vote is recorded and one summary is printed.
6. At the threshold, Hitch shows a plan, including the push, [asks once](../decisions/2026-12-24-ask-once-before-pushing.md), edits the declaration, rebuilds the environment, then marks the request applied. A locked environment, a [clash](../decisions/2026-12-24-promote-refuses-a-clash-with-working-advice.md) or a [stray commit](../decisions/2026-12-24-stray-commits-stop-a-rebuild.md) stops the apply with nothing changed, and the request stays Approved.
7. `reject` closes a pending request with a reason. `cancel` lets the requester withdraw it.
8. If any snapshot branch moved, approval is refused, for a Pending or an Approved request. `refresh` takes a new snapshot, clears all approvals, returns the request to Pending and resets the request date.
9. `list` shows a table with approvals `n/m` and `⚠️DRIFTED` on stale pending or approved requests. `status` shows approvers, a progress bar, the snapshot, whether it is current, and every action open to you. `m` is the threshold stored with the request.
10. `cleanup` shows what it would delete by status, warns it cannot be undone, asks, then deletes. Age is measured from the request date. Without `--include-pending`, only Applied, Rejected and Cancelled requests are deleted.
11. Every `<id>` argument accepts a unique prefix.

## Who may do what

INFERRED:

| Action | Allowed | Request state required |
| --- | --- | --- |
| approve | listed approver, not the requester, not already voted | Pending |
| reject | listed approver (the requester too, with a warning) | Pending, or Approved and not applied |
| cancel | the requester only | Pending, or Approved and not applied |
| refresh | the requester or a listed approver | Pending, or Approved and not applied |
| apply an already Approved request (`approve` again) | the requester or a listed approver | Approved |

## States and errors

INFERRED (whole section):

- Request states: Pending, Approved (threshold met, not yet applied), Applied, Rejected, Cancelled.
- No matching requests: "No approval requests found matching the criteria."
- Unknown ID: not found. Ambiguous prefix: use more characters.
- A second request for the same branch and environment while one is pending is refused, pointing at `hitch approvals status <id>`.
- Too few eligible approvers (the requester never counts): the promote is refused with `hitch set <env> --add-approver <email>`.
- `set` that would leave approval on with no approvers, a threshold of 0 or above the approver count, or a bad email, is refused in the plan.
- `set` while a request is pending warns that the request is measured against the new settings.
- Approving an applied, rejected or cancelled request fails with that state.
- Stale snapshot: "... has changed since approval was requested. A new approval request is required."
- Declining the final confirmation leaves the request Approved; run `approve` again. An interrupted apply is resumed the same way.
- `--json` without `--yes` is refused before the vote is recorded.
- `approve`, `reject`, `cancel` and `refresh` leave uncommitted changes alone ([decision](../decisions/2026-12-24-no-automatic-stash.md)).
- On a locked environment, a vote, `reject` and `cancel` are recorded. Applying and `refresh` are refused until the lock is gone.
- A rebuild that holds another branch after approval is reported in the receipt; the declaration change stays.
- A push or rebuild that fails after the declaration is saved [makes the command fail](../decisions/2026-12-24-ask-once-before-pushing.md); the receipt names what is owed.

## Rules and limits

- INFERRED: Approval gates `promote` and `demote` only. `rebuild` is not gated.
- `hitch release` on a gated environment is refused without `--skip-approval`; with it, the release is not approval-checked ([decision](../decisions/2026-12-24-force-does-not-skip-approval.md)).
- INFERRED: A request made with `promote --no-rebuild` is still rebuilt when applied.
- Only the requester or a listed approver may apply or refresh a request. The refusal names who can ([decision](../decisions/2026-12-24-only-people-involved-act-on-a-request.md)).

## Acceptance

Tests are in `tests/integration/`; names are in `approval_workflow_tests` unless another file is given.

| Check | Test |
| --- | --- |
| A gated promote does not apply | `test_promote_with_approval_does_not_apply_until_approved` |
| Unauthorised approval is refused | `test_approval_authorization` |
| Several approvals are needed | `test_multi_approval_workflow` |
| Threshold applies the change and rebuilds | `test_automatic_application_on_threshold` |
| A plan is shown before applying | `an_approved_promotion_shows_a_plan_before_it_applies` |
| Rejection | `test_approval_request_rejection` |
| Demotion is gated too | `test_demote_with_approval_workflow` |
| Moved branches block approval | `test_snapshot_staleness_detection` |
| List flags drift; refresh takes a new snapshot | `test_approval_list_shows_drift_indicator`, `test_approval_refresh_clears_old_snapshot` |
| Batch requests are all or none | `test_batch_approval_requests_are_atomic_on_failure` |
| `--json` without `--yes` records nothing | `a_json_approve_without_yes_refuses_before_recording_anything` |
| Approve asks once, and the plan names the push | (no test yet) |
| Approve into a locked environment is refused and changes nothing | (no test yet) |
| A stray commit or a new clash stops the apply; the request stays Approved | (no test yet) |
| A failed push or rebuild after approval exits nonzero | (no test yet) |
| A drifted Approved request can be refreshed, rejected or cancelled | (no test yet) |
| `refresh` accepts an ID prefix and respects the lock | (no test yet) |
| `cleanup` without `--include-pending` keeps Approved requests | (no test yet) |
| `list` and `status` print the request's stored threshold | (no test yet) |
| `list --format json` prints only JSON; global `--json` leaves stdout empty on `list` and `status` | (no test yet) |
| Every printed remedy is a real command | (no test yet) |
| Cleanup, pending, dry run | `test_cleanup_command_basic`, `..._with_pending`, `..._dry_run` |
| Settings flags | `set_tests::test_hitch_set_requires_approval`, `..._min_approvals`, `..._add_approvers`, `an_invalid_approval_combination_is_refused_in_a_plan` |

## Differs from the code today

- An Approved request whose snapshot drifted is stuck: apply refuses it, and reject, cancel and refresh accept only Pending (`src/commands/approvals/refresh.rs:30`, `src/utils/authorization.rs:70,98`).
- `approve` applies into a manually locked environment (`src/commands/approvals/approve.rs:227`, `src/utils/prelude.rs:520-530`).
- Anyone can refresh a request, or apply one that has its votes (`src/commands/approvals/refresh.rs:26-83`, `src/utils/authorization.rs:96-103`).
- `refresh` ignores the environment lock (`src/commands/approvals/refresh.rs:24-76`).
- `refresh` reads by ID prefix but updates by exact ID, so a prefix fails at the end (`src/commands/approvals/refresh.rs:28,67`).
- `cleanup` without `--include-pending` deletes Approved requests, against its own help (`src/commands/approvals/cleanup.rs:96-99`).
- `list`, `status` and the "already approved" error print the live `min_approvals`, not the stored one (`src/commands/approvals/list.rs:166`, `src/utils/authorization.rs:55`).
- `list --format json` prints "Exported N ..." after the JSON, and prose when empty (`src/commands/approvals/list.rs:57-58,236`).
- `list` and `status` write to stdout under global `--json` (`src/commands/approvals/status.rs:71`, `list.rs:170`).
- `status` shows the request date as "Cancelled at" (`src/commands/approvals/status.rs:272`).
- `status` offers the reject command only after someone has approved (`src/commands/approvals/status.rs:220`).
- The stale-plan remedy is `hitch approve <id>`, which is not a command (`src/operations/model.rs:125`).
- README's example `hitch set production --requires-approval true` is refused without approvers; it needs `--add-approver` (`README.md:676`, `src/types.rs:142-147`).
