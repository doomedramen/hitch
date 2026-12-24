# Hitch Desktop

The desktop app [waits for a later milestone](../decisions/2026-12-24-desktop-is-a-later-milestone.md): it gets no new work now, and core changes must not break its build. It still must not do what the CLI refuses.

`crates/hitch-desktop` is a Tauri and React app for browsing Hitch repositories and running a few operations without a terminal. It calls the same Rust library as the CLI. Everything below is INFERRED from `crates/hitch-desktop/src` and `src-tauri/src` (version 0.0.13). Build with `just desktop-build`; check with `just desktop-check`.

## Screens

- **Title bar and About**: app name and version.
- **Repository list**: add a folder, filter, pick from "Recent" (6) and owner groups. The list is saved in `hitch-desktop.json`.
- **Sidebar**: filter box, then Environments (name, promoted count or lock icon), Promoted branches, and other Branches (local and origin; bases are marked "base"). Environment branches, `hitch-metadata` and `hitch/*` are not listed as branches.
- **Overview tab, environment**: base, lock holder and time, declared branches (first 25), rebuild state in words, approval policy, rebuilt and released times, and cards for pending approvals. The header shows Locked and "Requires N approvals".
- **Overview tab, branch**: environments it is promoted to, compare base, ahead/behind, diff stat (first 8 lines), last commit.
- **Timeline tab**: up to 50 git commits and Hitch events (from up to 80 log entries), newest first.
- **Approvals dialog**: Pending, Approved and All filters; progress, approvers, comments, rejection reason, drift warning, snapshot base and conflict flag; footer shows the acting git email.
- **Operation dialog**: live output lines, then Done or the error.

## Actions

| Action | Where | What it runs |
| --- | --- | --- |
| Add, remove, relocate repository | list and "Repository not found" dialog | local list only; nothing in the repository |
| Promote | toolbar on a non-environment branch, then pick an environment | `promote` with rebuild; no plan preview |
| Rebuild | toolbar on an environment, after a confirm dialog | `rebuild` without `--force` |
| Release | toolbar on an environment, after a confirm dialog | `release` without `force`, to the base branch |
| Approve, Reject, Cancel, Refresh snapshot | approvals dialog; Approve also on the overview card | the matching `approvals` command |
| Apply now | approvals dialog, Approved requests | `approve` again |

## Behaviour

1. Opening a repository checks the path, then loads environments, branches and approvals. A moved folder offers Locate or Remove; a different repository identity (origin URL, else root commit) asks before accepting.
2. Selecting an item loads its details.
3. An operation takes the repository lock, streams output, and reloads the sidebar and approvals.
4. The app answers yes to every CLI prompt, so pushes happen without a second question. There is no `--no-push` setting.
6. An operation first finishes or reports an interrupted publish, as the CLI does.
5. There is no automatic refresh: the view updates on opening a repository and after an operation; the approvals dialog has its own Refresh.

## States and errors

- Empty: "No repositories yet", "No workspace loaded", "Select a branch or environment to see details", "No timeline entries", "No pending requests".
- Not a git repository: add fails with the reason.
- A repository without Hitch set up shows a load error; the app cannot run `init`.
- Operation refusals are the CLI's own messages, shown in the operation dialog.
- A rebuild that holds a branch is reported as success with a warning line.
- With no git email, approval actions are hidden.
- Approve is disabled, in the dialog and on the overview card, while a request has drifted.
- A [clash](../decisions/2026-12-24-promote-refuses-a-clash-with-working-advice.md), a [stray commit](../decisions/2026-12-24-stray-commits-stop-a-rebuild.md) or a [failed push](../decisions/2026-12-24-ask-once-before-pushing.md) shows as a failed operation with the CLI's message.
- An environment that was never built opens its overview.

## Core features exposed and missing

| Exposed | Missing |
| --- | --- |
| environments, branches, lock and approval display, rebuild state | demote |
| promote, rebuild, release | init, add, remove, set |
| approvals: list, approve, reject, cancel, refresh, apply | lock, unlock, approvals cleanup |
| activity events (inside Timeline) | status matrix, per-branch held/predicted state, `why`, `tree`, `log` filters, full `diff` |
| | conflicts, resolve, `--on-conflict` |
| | dry run or plan preview, `--force` rebuild, release target or squash |
| | cleanup, push, branch, pr, setup, guard, doctor, fetch |

## Rules and limits

- Requires a system `git`; the backend uses the CLI's git layer.
- Approval button states are hints; the library re-checks permissions.
- macOS gets a translucent sidebar; the window minimum is 512 x 560.

## Acceptance

| Check | Test |
| --- | --- |
| Rebuild wording names what moved | `src-tauri/src/views.rs`: `rebuild_phrase_names_what_moved` |
| Frontend and backend compile | `just desktop-check` (build gate, not a behaviour test) |
| Core changes keep the app building | `just desktop-check` |
| An environment that was never built opens its details | (no test yet) |
| Release from the app respects a lock and an approval requirement | (no test yet) |
| A drifted request cannot be approved from the card | (no test yet) |
| An operation recovers an interrupted publish first | (no test yet) |
| Each approval button matches what the CLI would allow | none found |

## Differs from the code today

- Release passes `force: true`, overriding a locked environment and the approval-gated release refusal (`crates/hitch-desktop/src-tauri/src/main.rs:202`).
- Environment details fail for an environment whose branch exists nowhere (`crates/hitch-desktop/src-tauri/src/views.rs:151`).
- The overview card's Approve button is not disabled for a drifted request (`crates/hitch-desktop/src/ui/App.tsx:432`).
- The app's operations do not run interrupted-publish recovery (`crates/hitch-desktop/src-tauri/src/main.rs:106`).
