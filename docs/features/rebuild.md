# Rebuild

`hitch rebuild <env>` regenerates an environment branch from its declaration: the base, then each promoted branch in order, each squash-merged. Nothing is checked out; composition happens in the object database. A branch that conflicts is held out (or, by policy, halts the build).

## Commands and flags

| Flag | Meaning | Default |
|---|---|---|
| `--dry-run` | show the plan and stop | off |
| `--on-conflict <eject\|halt>` | override the environment's policy for this run | the environment's `on_conflict` (eject) |
| `--discard-stray-commits` | rebuild without commits Hitch did not put on the branch | off |
| `--pr-comments` | comment held or re-included status on each branch's open PR | off |
| `--force` | rebuild even if the environment is locked | off |

Global flags apply: `--verbose`, `--no-push`, `--yes`, `--json` (see [json-output.md](json-output.md)).

## Behaviour

1. INFERRED: when run directly, requires a clean working tree, an existing environment, and no lock (unless `--force`).
2. INFERRED: the environment is locked for the run (not with `--force`), and a second rebuild of the same environment is refused while one is running.
3. INFERRED: hitch fetches, fast-forwards local branches that are strictly behind origin, and creates local branches that exist only on origin.
4. It checks the environment branch, locally and on origin, for [commits Hitch did not put there](../decisions/2026-12-24-stray-commits-stop-a-rebuild.md). If it finds any, it stops, changes nothing, names each commit and author, and prints the three steps under "Rules and limits". `--discard-stray-commits` rebuilds without them.
5. It composes the branches and shows a plan: composition, current, proposed, what will and will not change, and warnings for held branches.
6. The plan includes the push, and Hitch [asks once](../decisions/2026-12-24-ask-once-before-pushing.md), before anything changes. `--yes` answers. No means nothing changes. `--no-push` builds without pushing.
7. INFERRED: the environment branch moves atomically and only if it has not moved since the plan. The replaced tip is saved under `refs/hitch/prev/<env>/<time>` and `refs/hitch/backup/<env>/<time>`.
8. INFERRED: clean checkouts standing on the environment branch are reset to the new tip; dirty ones are warned about and left alone.
9. INFERRED: unless `--no-push`, it force-pushes with lease, using the deploy key if `hitch setup` was run.
10. INFERRED: `rebuilt_at` is stamped in `hitch.json` and a receipt is printed.

### Holds

A held branch stays declared, is left out of this build, and is tried again on the next one. The plan and receipt name it and what it really clashes with: the base, or another branch (never one that is only out of date). The fix is made [in the branches](../decisions/2026-12-24-clashes-are-fixed-in-the-branches.md), with the same remedies as a [refused promote](promote-demote.md). `hitch status`, `hitch conflicts` and `hitch resolve` follow up (see [conflicts.md](conflicts.md)). There is no replay of saved resolutions.

Under `halt`, the first conflict stops the build: exit 1, nothing published, with a report and the remedies.

### `--dry-run`

INFERRED: composes with the same code as a real run, but does not fetch or sync, lock, anchor or write. It therefore describes current local branches, which can be older than what a real run would build. A locked environment or dirty tree is still refused. It reports stray commits it can see. `--pr-comments` is ignored.

### `--pr-comments`

INFERRED: after a real build, hitch upserts one marked comment on each held branch's open PR, and flips an existing one to "Re-included" when the branch heals. It never adds a healed comment to a PR it has not commented on. Missing `gh`, no GitHub remote or an API error never fails the rebuild.

## Exit codes

| Code | Meaning |
|---|---|
| 0 | success |
| 1 | failure, including a refused plan, a halt, stray commits or a failed push |
| 2 | succeeded but held a branch, or `--dry-run` would hold |

INFERRED: declining the plan question exits 0 and changes nothing.

## Build records

INFERRED: the whole section.

`refs/hitch/state/<env>` holds one record of the last build: base and branch commits wanted, branches included, held, and the result commit. It is written in the same ref transaction as the branch move. `hitch status` and `why` compare it with live branches to decide whether a rebuild is needed; timestamps are not used. Without a record the actual contents are reported as unknown. `hitch release` writes no record.

## States and errors

INFERRED: the whole section.

- Empty environment: the environment branch becomes the base commit.
- Unknown environment: `Environment '<env>' does not exist`.
- Locked: `Environment '<env>' is locked by <holder>. Use --force to override.`
- Base missing: `Base branch '<b>' does not exist`. A declared branch missing everywhere: `does not exist locally after synchronization`.
- Inputs or the environment branch moved after planning: refused as stale; re-run.
- Stray commits: refused, names them; `--discard-stray-commits` rebuilds without them.
- No terminal and no `--yes` when a question is due: exit 1, nothing published.
- `--json` without `--yes`: exit 1, nothing published.

**Partial success.** If the branch is published locally but the push fails, [the command fails](../decisions/2026-12-24-ask-once-before-pushing.md), the receipt says origin is behind (`hitch push <env> -f`) and `status` says so until it is pushed. After a failed push the next mutating hitch command repeats the reminder. An interrupted publish is finished or reported by the next mutating command; an edited checkout is never reset.

## Rules and limits

INFERRED: the whole section.

- `--force` takes no environment lock and leaves an existing lock in place.
- A diverged local branch is used as it is.
- Repository hooks and fsmonitor config are not executed. A configured custom merge driver does run during composition.
- A plan lands the commit it showed; it does not recompose.
- When an environment has no build record, a rebuild stops once and lists the commits that are in neither the base nor a promoted branch. `--discard-stray-commits` goes ahead ([decision](../decisions/2026-12-24-unknown-builds-stop-once.md)).
- Build records travel to `origin` with the environment branch, so a teammate's Hitch knows which commits Hitch made ([decision](../decisions/2026-12-24-build-records-are-shared.md)).
- The stray-commit message prints three steps that work: copy the commit to a feature branch, rebuild with `--discard-stray-commits`, promote the feature branch ([decision](../decisions/2026-12-24-stray-commit-steps.md)).

## Acceptance

Tests are in `tests/integration/`.

- [ ] Basic and repeated rebuild: `test_hitch_rebuild_basic`, `test_hitch_rebuild_multiple_times`
- [ ] Empty environment builds: `test_hitch_rebuild_empty_environment`
- [ ] Conflicts are held by default: `test_hitch_rebuild_ejects_conflicting_branch_by_default`
- [ ] `--on-conflict halt` is all or nothing: `test_hitch_rebuild_on_conflict_halt_flag_restores_all_or_nothing`
- [ ] Dry run agrees with the real build: `test_dry_run_and_real_build_agree_on_held_branches`
- [ ] Exit 0 clean, 2 held: `a_clean_rebuild_reports_applied_and_exits_zero`, `a_held_rebuild_reports_applied_with_holds_and_still_exits_two`
- [ ] Declined and `--json` without `--yes`: `a_declined_rebuild_exits_zero_and_writes_nothing`, `a_json_rebuild_without_yes_fails_loudly_and_leaves_nothing`
- [ ] Lock and `--force`: `test_hitch_rebuild_locked_environment`, `test_hitch_rebuild_locked_environment_force`
- [ ] Build record matches the branch; dry run writes none: `test_rebuild_writes_a_build_record_matching_the_published_branch`, `test_dry_run_does_not_write_a_build_record`
- [ ] Old tip archived: `test_rebuild_archives_previous_tip_under_prev_ref`
- [ ] Checkouts follow: `test_hitch_rebuild_resyncs_linked_worktree_on_environment_branch`
- [ ] Failed push is owed: `a_failed_push_is_reported_as_owed_rather_than_as_fully_synced`
- [ ] Interrupted publish converges: `test_publish_converges_after_abort_at_each_step`
- [ ] A stray commit, local or on origin, stops the rebuild and names commit and author (no test yet)
- [ ] `--discard-stray-commits` rebuilds without them (no test yet)
- [ ] Following the advice to move the work to a feature branch keeps it (no test yet)
- [ ] One question, naming the push, before the local branch moves; no changes nothing (no test yet)
- [ ] A failed push exits 1 and `status` shows it (no test yet)
- [ ] `--replay-resolutions` is gone (no test yet)
- INFERRED: no integration test found for `--pr-comments`.

## Differs from the code today

- Build records stay on the machine that made them (`src/utils/build_record.rs`).
- No stray-commit check and no `--discard-stray-commits`; a commit made directly on the branch is dropped (`src/utils/prelude.rs:1678-1740`; [walkthrough](../research/2026-12-24-first-hour-walkthrough.md) items 2 and 12).
- A failed push still exits 0 (or 2) (`src/utils/prelude.rs:1643`, `src/commands/rebuild.rs:189`).
- A second force-push question follows the plan question, after the local branch has moved (`src/utils/prelude.rs:1698`).
- `--replay-resolutions` still exists (`src/utils/prelude.rs:1888-1900`).
