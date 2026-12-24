# Conflicts and resolve

These commands show which promoted branches would be held on rebuild and guide the fix. A clash is [always fixed in the branches](../decisions/2026-12-24-clashes-are-fixed-in-the-branches.md), never inside the environment branch. `hitch resolve` has one job: helping a developer update a branch that clashes with the base.

## Commands and flags

| Command | Flags | Default |
|---|---|---|
| `hitch conflicts <env>` | none | |
| `hitch resolve <env>` | `--branch <b>` | the only branch that clashes with the base |
| | `--continue`, `--abort`, `--path` | start a session |
| | `--tool` (run `git mergetool`) | plain conflict markers |

INFERRED: `conflicts` and `resolve` have no `--json` output (see [json-output.md](json-output.md)).

There is no `hitch resolutions` command, no `--record` or `--share`, no `hitch rebuild --replay-resolutions` and no resolution age check in `hitch doctor` ([decision](../decisions/2026-12-24-clashes-are-fixed-in-the-branches.md)). A `hitch.json` that still holds `require_signed_resolutions` keeps loading.

## Behaviour

### conflicts

INFERRED unless a link is given.

1. Fetches the base and promoted branches. It moves no local branch.
2. Predicts the composition and lists each held branch, its partner, the files and the remedy (see [Remedies](#remedies)).
3. Says whether the next rebuild would leave them out (`eject`) or refuse (`halt`).
4. Publishes nothing and takes no lock. It exits 0 whether or not there are conflicts.

The partner named is a branch that really clashes. A branch that is only out of date is not blamed for another's clash.

### Remedies

For a clash with the base: update the branch with the base (`git checkout <b> && git rebase <base>`, or `hitch resolve`).

For a clash with another promoted branch, two choices ([decision](../decisions/2026-12-24-promote-refuses-a-clash-with-working-advice.md), [same rule later](../decisions/2026-12-24-clashes-are-fixed-in-the-branches.md)):

1. Change the branch so that it no longer clashes.
2. Merge the peer into the branch, fix the clash there, and demote the peer. The two then ship together, and the message says so.

### resolve

INFERRED unless a link is given. The session is a worktree beside the repository, `.hitch-resolve-<repo>-<env>-<branch>`. Your own checkout is not used.

1. Hitch rebases the branch onto the base in a detached session worktree.
2. If the rebase is clean, it lands at once. Otherwise: fix the files there, `git add`, `git rebase --continue`, then `hitch resolve <env> --branch <b> --continue`.
3. Landing moves the feature branch only if it has not moved since the session started. If it has, Hitch stops, moves nothing and names the new commits.
4. Landing resyncs clean checkouts on the branch and includes the force-push with lease in the [one question](../decisions/2026-12-24-ask-once-before-pushing.md). `--yes` answers it and `--no-push` skips the push.

The conflict is then gone for good; run `hitch rebuild <env>`. `--abort` removes the session and keeps the hold.

For a branch that clashes with a peer, `resolve` starts no session: it names the files and the peer and prints the two remedies above.

## States and errors

INFERRED unless a link is given.

| Case | Result | Next command |
|---|---|---|
| No promoted branches (`conflicts`) | "nothing to check" | none |
| No conflicts | success message | none |
| `resolve` with nothing held | "No branches are currently held" | none |
| Held branch clashes with a peer | no session | the two remedies |
| Several clash with the base, no `--branch` | error listing them | add `--branch` |
| Named branch does not conflict | "nothing to resolve" | `hitch rebuild <env>` |
| Session already exists | error with path | `--continue` or `--abort` |
| `--continue`/`--path` without session | error | `hitch resolve <env> --branch <b>` |
| `--abort` without session | message, exit 0 | none |
| Rebase still in progress | error | `git rebase --continue` in the worktree |
| Branch moved during the session | refused; session kept | bring the new commits into the session, or `--abort` and start again |
| Base branch missing | error | `git fetch origin <base>` |

A failed push [makes the command fail](../decisions/2026-12-24-ask-once-before-pushing.md). The local branch stays updated: `hitch push <branch> -f`.

## Acceptance

Tests are in `tests/integration/`.

- [ ] Clean and held reports: `test_conflicts_reports_clean_environment`, `test_conflicts_reports_held_branch_and_policy`
- [ ] Moved base is detected: `test_conflicts_detects_branch_conflicting_with_moved_base`
- [ ] A base clash behind a clean peer is resolved against the base: `test_resolve_base_collision_after_a_clean_peer_starts_mode_a`
- [ ] `resolve` leaves your checkout alone: `test_resolve_mode_a_rebases_without_touching_the_users_checkout`
- [ ] Ambiguity and empty cases: `test_resolve_requires_branch_when_ambiguous`, `test_resolve_with_nothing_held_says_nothing_to_resolve`
- [ ] Interrupted `resolve` converges: `test_resolve_converges_after_abort_at_each_step`
- [ ] A peer clash starts no session and prints two remedies (no test yet)
- [ ] Each printed remedy, followed, clears the clash (no test yet)
- [ ] A commit added to the branch during a session is never lost (no test yet)
- [ ] An out-of-date peer is not named as the partner (no test yet)
- [ ] `conflicts` moves no local branch (no test yet)
- [ ] `resolutions`, `--record`, `--share` and `--replay-resolutions` are gone (no test yet)
- [ ] A `hitch.json` with `require_signed_resolutions` still loads (no test yet)
- [ ] A failed push exits nonzero (no test yet)

## Differs from the code today

- A clash with a peer starts a session that publishes a fix straight to the environment branch (`src/commands/resolve.rs:65-161`, `505-640`).
- `resolutions`, `--record`, `--share`, replay, the doctor age check and signed resolutions still exist (`src/commands/resolve.rs:41-55`, `src/commands/resolutions.rs`, `src/utils/resolutions.rs`).
- `--continue` lands against the branch's current tip, so commits added while the rebase was paused are dropped and force-pushed (`src/commands/resolve.rs:414`, `src/utils/prelude.rs:1473`).
- `conflicts` fast-forwards and creates local branches (`src/commands/conflicts.rs:45-47`).
- The partner can be the last-composed branch even when it is only out of date (`src/utils/prelude.rs:774`).
