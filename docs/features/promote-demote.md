# Promote and demote

`hitch promote` adds a branch to an environment's declaration; `hitch demote` removes it. Both then rebuild the environment branch from the new declaration (see [rebuild.md](rebuild.md)). The declaration, not the history of the environment branch, says what is deployed.

## Commands and flags

| Command | Flags | Default |
|---|---|---|
| `hitch promote <branch> <env>` | `--no-rebuild` | rebuild after the edit |
| | `--dry-run` | off |
| `hitch demote <branch> <env>` | `--no-rebuild`, `--dry-run` | same |

INFERRED: `<branch>` may also be the name of an environment, meaning "every branch declared in that environment" (`hitch promote qa staging`).

Global flags apply: `--verbose`, `--no-push`, `--yes`, `--json` (see [json-output.md](json-output.md)).

## Behaviour

1. INFERRED: the environment must exist and must not be locked. This also applies to `--dry-run`.

   Only the branches being added need to exist. A branch that exists only on origin is used from there. A branch that has been deleted can still be demoted. An environment's own name and its base cannot be promoted.
2. Uncommitted changes are left exactly as they are ([decision](../decisions/2026-12-24-no-automatic-stash.md)). `--dry-run` locks nothing and writes nothing.
3. INFERRED: the environment is locked for the run, and hitch builds a plan. The plan includes the push, and Hitch [asks once](../decisions/2026-12-24-ask-once-before-pushing.md), before anything changes. `--yes` answers. No means nothing changes. `--no-push` builds without pushing.

   Before replacing the environment branch, Hitch checks it, locally and on origin, for [commits Hitch did not put there](../decisions/2026-12-24-stray-commits-stop-a-rebuild.md). If it finds any, it changes nothing, names each commit and author, and says to move the work to a feature branch and promote that, or to run `hitch rebuild <env> --discard-stray-commits`.
4. Promote appends the branch to the end of the list; demote removes it and keeps the order of the rest (`dev = main + A + B + C`, demote B, gives `main + A + C`).
5. INFERRED: the declaration is committed to `hitch-metadata`.
6. By default the environment is rebuilt. INFERRED: the rebuild uses the environment's `on_conflict` policy, asks nothing more, and updates the build record.
7. INFERRED: a receipt lists the declaration change, the rebuild (with any held branches) and anything still owed.

### A clash is refused

A promote whose branch would be held is [refused and declares nothing](../decisions/2026-12-24-promote-refuses-a-clash-with-working-advice.md). The refusal names the files and the other branch: the base, or a promoted branch that really clashes (never one that is only out of date).

- Against the base: update the branch with the base, then promote.
- Against a peer, two choices:
  1. Change the new branch so that it no longer clashes.
  2. Merge the peer into the new branch, fix the clash there, demote the peer, and promote the new branch. The two then ship together, and the message says so.

Hitch never advises rebasing onto a peer, and never [fixes the clash inside the environment](../decisions/2026-12-24-clashes-are-fixed-in-the-branches.md).

- Only the new branch is judged. A branch already held does not block an unrelated promote.
- The first branch into an empty environment is checked against the base.
- When promoting a whole environment, the new branches are also checked against each other.

### `--no-rebuild`

Stages several changes before one `hitch rebuild <env>`. INFERRED: the declaration changes, the environment branch does not, and the plan and receipt say it needs a rebuild.

### Approval gate

INFERRED: the whole subsection.

In an environment with `requires_approval`, promote and demote do not change the declaration.

1. The plan says confirming will file an approval request. It asks once unless `--yes`.
2. One request is created per branch, recording the base and branch commits. The receipt's outcome is "approval requested"; next step: `hitch approvals list`, then `hitch approvals approve <id>`.
3. A requester cannot approve their own request. If eligible approvers (excluding the requester) are fewer than `min_approvals`, the promote or demote is refused up front.
4. When the threshold is met, `approvals approve` shows the plan, applies the change and rebuilds. It refuses on a locked environment. It refuses if the base or a recorded branch has moved, and a new request is needed.
5. A second request for the same branch and environment is refused while one is pending. A batch of requests is all or nothing.

A conflict refusal outranks the gate: no request is filed for a promote that would be refused.

## States and errors

INFERRED: the whole section.

| Case | Result | Next command |
|---|---|---|
| Unknown environment | `Environment '<env>' does not exist` | none printed |
| Environment locked | refused, names the holder | `hitch unlock <env>` |
| Branch exists nowhere | `Branch '<b>' does not exist` | none printed |
| Stray commits on the environment branch | refused, names commits and authors | move the work to a feature branch, or `hitch rebuild <env> --discard-stray-commits` |
| Branch is the environment or its base | refused | none |
| Branch already promoted | error, exit 1 | none printed |
| Demoting a branch that is not promoted | "None of the branches from ... are promoted" | none printed |
| Source environment empty | "Nothing to promote/demote" | none printed |
| Environment into or from itself | error | none printed |
| Would be held | refused | the remedies above |
| Too few eligible approvers | refused | `hitch set <env> --add-approver <email>` |
| Plan is stale at apply time | refused, lists what moved | re-run |
| `--json` without `--yes` | exit 1, nothing written | add `--yes` |

`--dry-run` of a refused promote prints the plan with the refusal and exits 0.

**After partial success.** If the declaration is saved and the rebuild or a push fails (for example `on_conflict: halt`, or a publish error), [the command fails](../decisions/2026-12-24-ask-once-before-pushing.md). The declaration stays, and the receipt marks what is owed: `hitch rebuild <env>` or the push.

**Rollback.** If writing the declaration itself fails, hitch restores the earlier `hitch.json` and returns the error. Refusals and declined prompts roll nothing back and leave the environment unlocked.

**Holds.** A rebuild that holds another branch still exits 0 here (unlike `hitch rebuild`); the receipt lists the hold.

## Rules and limits

INFERRED: the whole section.

- Promotion order is build order.
- Exit codes are 0 and 1 only.
- Every printed remedy works when followed.
- Promote and demote do not fetch or fast-forward feature branches first; the nested rebuild does.
- A refused promote makes two `hitch-metadata` commits (lock, unlock).
- With an `origin`, a branch that is not on it is refused, with `git push -u origin <branch>` as the remedy ([decision](../decisions/2026-12-24-promote-needs-a-pushed-branch.md)).
- Promoting an environment adds the branches the target lacks, names those already there, and removes nothing. If any new branch clashes, none is added ([decision](../decisions/2026-12-24-promoting-an-environment-adds-what-is-missing.md)).

## Acceptance

Tests are in `tests/integration/`.

- [ ] Basic promote and demote: `test_hitch_promote_basic`, `test_hitch_demote_basic`
- [ ] A clash refuses and writes nothing: `test_promote_blocked_by_sibling_conflict`, `a_conflicting_sibling_refuses_the_promote_and_writes_nothing`
- [ ] A held sibling does not block: `test_promote_unrelated_branch_beside_an_already_held_one`
- [ ] The refusal names the base when a clean peer sits between: `a_promote_refusal_names_the_base_when_a_clean_peer_sits_between`
- [ ] A refusal leaves no lock and no edit: `a_refused_promote_leaves_the_environment_unlocked`, `a_refused_demote_says_why_once_writes_nothing_and_leaves_no_lock`
- [ ] `--no-rebuild`: `test_promote_no_rebuild_skips_rebuild`, `test_demote_no_rebuild_skips_rebuild`, `test_batch_promote_then_rebuild`
- [ ] Failed rebuild keeps the declaration: `test_promote_whose_rebuild_fails_keeps_the_declaration`, `test_demote_whose_rebuild_fails_keeps_the_declaration` (they assert exit 0 today)
- [ ] Nested holds reach the receipt: `test_a_hold_inside_a_nested_rebuild_reaches_the_receipt`
- [ ] A dirty tree is left untouched, staged and unstaged parts included (no test yet)
- [ ] Gate applies nothing until approved: `test_promote_with_approval_does_not_apply_until_approved`, `a_gated_promote_asks_and_writes_no_declaration_and_no_branch`
- [ ] Demote goes through the gate: `test_demote_with_approval_workflow`
- [ ] Threshold applies the change: `test_automatic_application_on_threshold`, `test_multi_approval_workflow`
- [ ] No eligible approver refuses: `a_promote_with_no_eligible_approver_is_refused_by_the_plan`
- [ ] The refusal names files and branch and prints both remedies, and each works when followed (no test yet)
- [ ] The first branch, and a whole-environment promote, are clash-checked (no test yet)
- [ ] One question, naming the push; no changes nothing (no test yet)
- [ ] A failed push or rebuild exits nonzero (no test yet)
- [ ] A stray commit, local or on origin, stops promote and demote (no test yet)
- [ ] An origin-only branch can be promoted; a deleted one can be demoted (no test yet)
- [ ] Promoting the base or the environment's own name is refused and leaves no lock (no test yet)

## Differs from the code today

- Promoting an environment fails when one of its branches is already in the target (`src/operations/declaration.rs:442`).
- A branch that was never pushed can be promoted ([walkthrough](../research/2026-12-24-first-hour-walkthrough.md) item 11).
- Every declared branch needs a local ref, so a deleted branch cannot be demoted and an origin-only one blocks all changes (`src/operations/declaration.rs:476-489`; [walkthrough](../research/2026-12-24-first-hour-walkthrough.md) item 4).
- Promoting the base is accepted and writes a declaration Hitch then refuses to read (`src/operations/declaration.rs:368` checks only the environment; `src/types.rs:503`).
- The first branch into an empty environment is not clash-checked (`src/operations/declaration.rs:504`).
- A whole-environment promote does not check the new branches against each other (`src/operations/declaration.rs:506-512`).
- The refusal advises rebasing onto the peer (`src/core/render.rs:550-562`).
- Uncommitted changes are stashed and restored around the run (`src/commands/promote.rs:121`, `src/commands/demote.rs:88`).
- No stray-commit check (`src/utils/prelude.rs:1678-1740`).
- The nested rebuild asks its own force-push question, and a failed or unaskable push still exits 0 with the environment shown as rebuilt (`src/utils/prelude.rs:1698`, `1643`).
- A failed nested rebuild exits 0 (`tests/integration/promote_demote_tests.rs`, `test_promote_whose_rebuild_fails_keeps_the_declaration`; `src/operations/declaration.rs:961`).
