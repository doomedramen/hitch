# Release

`hitch release <env> [target]` merges the branches promoted to an environment into a durable branch, usually `main`. It merges the feature branches themselves, not the generated environment branch. It tags the result, removes integrated branches from declarations and rebuilds environments that depend on the target. A release is all or nothing: one conflict and nothing is written.

## Commands and flags

| Argument or flag | Meaning | Default |
|---|---|---|
| `[target]` | branch to merge into | the environment's base |
| `--squash` | one squash commit per branch | merge commits that keep ancestry |
| `--no-prune` | leave declarations as they are | prune |
| `--no-rebuild-dependents` | do not rebuild dependent environments | rebuild |
| `--force` | override the lock | off |
| `--skip-approval` | release without the approval the environment requires | off |
| `--dry-run` | show the plan and stop | off |

Global flags apply: `--verbose`, `--no-push`, `--yes`, `--json` (see [json-output.md](json-output.md)). `--force` does not answer the confirmation; `--yes` does.

## Behaviour

INFERRED: the whole section, except ancestry and `--squash` notes from README.

1. Requires a clean working tree, an existing environment and target, no lock (unless `--force`) and no approval requirement (unless `--skip-approval`).
2. Locks the environment (not with `--force`).
3. Fetches and syncs the target and promoted branches (not in `--dry-run`).
4. Merges each branch in declaration order onto the target. Default mode always creates a two-parent commit, so GitHub can mark the feature PR merged. `--squash` creates one-parent commits and skips a branch that adds nothing; GitHub does not see it as merged.
5. Shows the plan: target move, tag, prunes, dependent rebuilds, push. It [asks once](../decisions/2026-12-24-ask-once-before-pushing.md), even with `--no-push`, unless `--yes`. No changes nothing.
6. Creates the annotated tag `hitch-release-<env>-to-<target>-<UTC time>` (`/` in the target becomes `-`; a suffix is added if the name is taken). A release that does not publish leaves no tag.
7. Moves the target branch atomically, resyncs clean checkouts on it, and pushes it (a plain push, with the deploy key if set up).
8. Pushes the tag only if the branch push landed.
9. Stamps `released_at`, applies prunes, then rebuilds dependents. If the target push failed, nothing is pruned or pushed to the settings branch.

A clash is [fixed in the branches](../decisions/2026-12-24-clashes-are-fixed-in-the-branches.md); release never uses a saved resolution.

### Pruning

INFERRED: the whole subsection.

A released branch is removed from an environment's declaration (including the released one) when the branch is contained in that environment's base. For environments based on the target, the composed release result is what counts, also after `--squash`. A branch is kept, with a note in the plan, when it is not contained yet, the base or branch is missing, or the environment is locked by someone else.

### Dependent rebuilds

INFERRED: the whole subsection.

Candidates are environments based on the target, environments pruned by this release, and environments built on either. They rebuild parents first, then by name. The plan predicts each against the release's result, not the current target. It leaves out an environment that is locked (other than the released one), would hold a branch, or has [commits Hitch did not put there](../decisions/2026-12-24-stray-commits-stop-a-rebuild.md), and says why. An environment whose base environment did not rebuild is skipped. The released environment is rebuilt even though release holds its lock.

## States and errors

INFERRED: the whole section.

| Case | Result | Next command |
|---|---|---|
| No promoted branches | "nothing to release", exit 0 | none |
| Unknown environment or target | error | none printed |
| Locked | refused | `--force` |
| Environment requires approval | refused: per-promote approval does not cover releases | `--skip-approval` |
| Clash with the target | error naming branch and files; nothing written | `git checkout <b> && git rebase <target>`, then release again |
| Clash between two promoted branches | error naming both and the files; nothing written | the [two choices](promote-demote.md) of a refused promote, then release again |
| Declined | nothing written, temporary ref removed, exit 0 | none |
| No terminal, no `--yes` | exit 1, nothing written | add `--yes` |
| Inputs moved after planning | refused as stale | re-run |

**Failure after partial success** ([the command fails](../decisions/2026-12-24-ask-once-before-pushing.md) and the receipt lists what is owed):

- Branch push failed: run the same `hitch release` again. It finishes the release without a second merge or tag.
- Tag push failed: `git push origin <tag>`.
- Dependent rebuild failed: `hitch rebuild <env>`. The release itself stands.

## Rules and limits

- A release is always all or nothing; Hitch does not partially merge into the target.
- INFERRED: `on_conflict` does not apply to the release merge.
- INFERRED: the environment branch is not the source.
- INFERRED: release writes no build record for the target.
- INFERRED: exit codes are 0 and 1.
- Every printed remedy works when followed.
- `--force` overrides a lock only. Skipping approval needs `--skip-approval` ([decision](../decisions/2026-12-24-force-does-not-skip-approval.md)).

## Acceptance

Tests are in `tests/integration/`.

- [ ] Basic release with tag: `test_hitch_release_basic`
- [ ] Default target is the base: `test_hitch_release_with_default_target_branch`, `test_hitch_release_custom_base_branch`
- [ ] Ancestry kept for stacked branches: `test_hitch_release_preserves_ancestry_for_stacked_branches`
- [ ] Conflict writes nothing: `test_hitch_release_is_atomic_when_a_later_branch_conflicts`, `a_conflicting_release_writes_nothing_at_all`
- [ ] Prunes other environments, not locked ones: `test_hitch_release_prunes_promoted_branches_in_other_envs`, `test_hitch_release_does_not_prune_from_locked_environments`
- [ ] Dependents in order; would-hold skipped: `test_hitch_release_rebuilds_dependent_environments_in_order`, `test_hitch_release_skips_a_dependent_environment_that_would_hold_a_branch`
- [ ] Lock and `--force`: `test_hitch_release_locked_environment`, `test_hitch_release_locked_environment_force`
- [ ] No `--yes` refuses: `test_hitch_release_without_yes_refuses_to_prompt`, `a_refused_json_release_leaves_no_anchor_and_no_tag`
- [ ] Preview changes nothing: `a_release_preview_leaves_the_target_the_tag_space_and_the_anchor_untouched`
- [ ] Dirty target checkout is not clobbered: `test_hitch_release_warns_instead_of_clobbering_dirty_target_checkout`
- [ ] Owed rebuild and owed push: `a_release_that_owes_a_dependent_rebuild_still_releases`, `a_release_whose_push_is_denied_is_owed_a_plain_fast_forward` (exit code 1: no test yet)
- [ ] Interrupted release converges: `test_release_converges_after_abort_at_each_step`
- [ ] A failed push or dependent rebuild exits nonzero (no test yet)
- [ ] A failed target push prunes nothing and leaves no tag for an unpublished release (no test yet)
- [ ] `--squash` prunes released branches (no test yet)
- [ ] The plan predicts dependents against the release's result (no test yet)
- [ ] A dependent with stray commits is left out and named (no test yet)
- [ ] A peer clash prints the two choices, and each works (no test yet)

## Differs from the code today

- A clash between two promoted branches advises rebasing onto the target, which changes nothing (`src/operations/release.rs:950-955`; [walkthrough](../research/2026-12-24-first-hour-walkthrough.md) item 7).
- With `--squash`, pruning tests commit ancestry, so released branches stay declared (`src/operations/release.rs:557-561,701-706`).
- Prunes and `released_at` are applied and pushed even when the target push failed (`src/operations/release.rs:1186-1200`).
- The tag is created before the target is published, so a failed publish leaves it (`src/operations/release.rs:1083`).
- A release whose push or dependent rebuild failed exits 0 (`src/operations/release.rs:1158,1174,1396`, `src/commands/release.rs:117`).
- `--force` also skips the approval requirement (`src/commands/release.rs`, `validate_preconditions`).
- Dependents are predicted against the current target (`src/operations/release.rs:735,828`).
- A dependent's stray commits are not checked (`src/utils/prelude.rs:1678-1740`).
