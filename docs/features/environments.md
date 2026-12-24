# Environments: init, add, set, remove, lock, unlock

An environment is a named branch (`dev`, `qa`, ...) declared as a base branch plus an ordered list of promoted feature branches. The declaration is stored in `hitch.json` on the `hitch-metadata` branch. These commands create, change, freeze and delete that declaration. None of them builds or deletes an environment branch.

## Commands and flags

INFERRED: the whole table, except where README shows the command.

| Command | Flags and arguments | Default |
|---|---|---|
| `hitch init` | `--environments a,b,c` | no environments; each created one has base `main` |
| `hitch add <env>` | `--base <branch>`, `--dry-run`, `--yes` | base `main` |
| `hitch set <env>` | `--base <branch>` | unchanged |
| | `--force`: change a locked environment | off |
| | `--requires-approval <true\|false>` | unchanged (new environment: false) |
| | `--min-approvals <n>` | unchanged (new environment: 1) |
| | `--add-approver <email>`, `--remove-approver <email>` (repeatable) | none |
| | `--set-approvers <email>` (repeatable, replaces the list) | none |
| | `--on-conflict <eject\|halt>` | unchanged (new environment: eject) |
| | `--dry-run`, `--yes` | |
| `hitch remove <env>` | `--force`, `--dry-run` | |
| `hitch lock <env>` | none | |
| `hitch unlock <env>` | `--force` (release another user's lock) | off |

Global flags apply: `--verbose`, `--no-push`, `--yes`/`-y` (or `HITCH_YES=1`), `--json` (see [json-output.md](json-output.md)). `init` has no `--json` output.

## Behaviour

INFERRED: the whole section.

### init
1. Requires a Git repository with a clean working tree.
2. Refuses if `hitch-metadata` exists locally or on origin (it fetches first).
3. With `--environments`, refuses a name that is invalid or already a branch, as `add` does, and changes nothing.
4. Creates `hitch-metadata` with `hitch.json` and a `.gitignore`, without checking anything out. The current branch and working tree are not touched.
5. Pushes `hitch-metadata` unless `--no-push`. A failed push [is a failure](../decisions/2026-12-24-ask-once-before-pushing.md).

### add, set, remove
1. Require a clean working tree.
2. Show a plan (what changes), ask if needed, apply, print a receipt. `--dry-run` stops after the plan.
3. Each applied change is one commit on `hitch-metadata`, pushed unless `--no-push`. A failed push [makes the command fail](../decisions/2026-12-24-ask-once-before-pushing.md).

- `add` creates an empty, unlocked environment. The base must exist locally or on origin. Without `--base` it is the repository's default branch.
- When a branch with the environment's name already exists, locally or on origin, `add` [stops, says so and changes nothing](../decisions/2026-12-24-add-refuses-an-existing-branch.md). No flag replaces or adopts it.
- A new environment shows as `never built`.
- `set` refuses a base that is the environment itself or that would make environments build on each other in a loop.
- `set` shows the resolved change, not the flags. A new base that is also a promoted branch is removed from the promoted list. Changing the base does not rebuild. With no setting flags it warns "No changes specified" and exits 0.
- `set` asks for confirmation only when something changes and it will push.
- `remove` asks for confirmation when the environment still has promoted branches, unless `--force`. It removes the declaration only; the environment branch stays.

### lock, unlock
- No clean-tree requirement and no confirmation.
- `lock` records your Git `user.email` as holder, with the time.
- `unlock` releases a lock only if your email matches the holder. `unlock --force` releases anyone's lock and names the previous holder.
- A manual lock makes `promote`, `demote`, `rebuild` (without `--force`) and `release` (without `--force`) refuse.
- Commands that take the lock for their own run release it when they finish.

## States and errors

INFERRED: the whole section.

| Case | Result | Suggested next command |
|---|---|---|
| Hitch not initialised | error | `hitch init` |
| `init` when already initialised | error, exit 1 | none |
| Branch named like the new environment exists (`add`) | refused, says the branch exists | none; the team decides |
| `add` existing environment, same base | refused in the plan, exit 1 | none (nothing to do) |
| `add` existing environment, other base | refused, exit 1 | `hitch set <env> --base <base>` |
| Base branch does not exist (`add`, `set`) | error | none printed |
| `set`/`remove` unknown environment | `Environment '<env>' does not exist` | none printed |
| `set --min-approvals 0` | error | none printed |
| Approver without `@` and `.` | error | none printed |
| `set` result requires approval with no approvers, or threshold above approver count | refused in the plan | `hitch set <env> --add-approver <email>` |
| `remove` a locked environment | refused | `hitch unlock <env>`, or re-run with `--force` |
| `lock` when already locked | refused | `hitch unlock <env>` |
| `unlock` when not locked | refused, exit 1 | none (nothing to do) |
| `unlock` someone else's lock | refused | ask <holder>, or `hitch unlock <env> --force` |
| `--json` without `--yes`, on any command that changes something | exit 1, nothing written | re-run with `--yes` |

`set` on a locked environment is refused and names who holds the lock; `--force` goes ahead. The plan also notes a pending approval request that will be measured against the new settings.

After partial success: if the metadata push fails, the change is committed locally only, Hitch says how to push it (`git push origin hitch-metadata`, after `git pull --rebase` if origin moved), and the command [fails](../decisions/2026-12-24-ask-once-before-pushing.md).

A lock left by a crashed operation stays set until its holder runs `hitch unlock <env>`.

## Rules and limits

INFERRED: the whole section.

- Names given to `add`, `set`, `remove`, `lock`, `unlock`: 1 to 100 characters, no whitespace or control characters, no leading `-`, none of `.. @{ : [ ] \ ^ ~ ? *`, not `@`, no leading, trailing or doubled `/`, no path component starting with `.` or ending in `.lock`.
- `hitch-metadata` is reserved as an environment name.
- An environment cannot promote its own name or its base.
- `--yes` works on every command that asks.
- A `hitch.json` with a newer major schema version is read but never rewritten.
- A `hitch.json` that holds `require_signed_resolutions` [still loads](../decisions/2026-12-24-clashes-are-fixed-in-the-branches.md); the setting does nothing.
- Without an `origin`, nothing is pushed and nothing fails. The plan says that there is no remote ([decision](../decisions/2026-12-24-no-remote-is-not-a-failure.md)).
- `set` refuses a locked environment unless `--force` is given ([decision](../decisions/2026-12-24-set-respects-a-lock.md)).

## Acceptance

Tests are in `tests/integration/`.

- [ ] `init` creates the settings branch, with optional environments: `test_hitch_init_basic`, `test_hitch_init_with_environments`
- [ ] Second `init` refuses: `test_hitch_init_already_initialized`
- [ ] `add` with default and explicit base: `test_hitch_add_basic`, `test_hitch_add_with_source_branch`
- [ ] Bad name, missing base, duplicate are refused: `test_hitch_add_invalid_names`, `test_hitch_add_nonexistent_source_branch`, `adding_an_environment_that_exists_is_refused_in_a_plan`
- [ ] `--dry-run` writes nothing: `a_dry_run_previews_an_add_and_writes_nothing`, `a_dry_run_previews_a_set_and_writes_nothing`, `a_dry_run_of_a_remove_says_it_changed_nothing`
- [ ] `set` shows the resolved edit and its side effects: `a_set_shows_the_resolved_edit_and_its_collateral_not_the_flags`
- [ ] A no-op `set` makes no commit: `a_set_that_resolves_to_nothing_spends_no_metadata_commit`
- [ ] Invalid approval settings are refused: `an_invalid_approval_combination_is_refused_in_a_plan`
- [ ] `remove` with branches asks, `--force` answers: `a_remove_with_promoted_branches_asks_and_force_answers`
- [ ] Locked environment needs `--force` to remove: `test_hitch_remove_locked_environment_requires_force`, `test_hitch_remove_locked_environment_force`
- [ ] Double lock and double unlock are refused: `test_hitch_lock_already_locked`, `test_hitch_unlock_already_unlocked`
- [ ] A stranger cannot unlock: `an_unlock_by_a_stranger_writes_nothing`
- [ ] Exit codes: `lock_and_unlock_exit_zero_for_a_change_and_one_for_a_no_op`, `add_and_remove_exit_zero_for_a_change_and_one_for_a_refusal`, `set_exits_one_for_a_refusal_and_for_json_without_yes`
- [ ] `add` refuses a name that is already a local or origin branch, and changes nothing (no test yet)
- [ ] `init --environments` refuses invalid names and existing branches (no test yet)
- [ ] `add` without `--base` uses the default branch (no test yet)
- [ ] A new environment is `never built` (no test yet)
- [ ] `set` refuses a base loop (no test yet)
- [ ] `unlock --force` releases another user's lock (no test yet)
- [ ] A failed metadata push exits nonzero (no test yet)
- [ ] `--yes` after `add`, `set` and `cleanup` answers the question (no test yet)
- [ ] An old `hitch.json` with `require_signed_resolutions` loads (no test yet)

## Differs from the code today

- `add` accepts a name that is already a branch (`src/operations/metadata.rs:546-575`).
- `init --environments` skips name validation (`src/commands/init.rs:56-60`).
- The default base is always `main` (`src/operations/metadata.rs:514`, `src/commands/init.rs:57`).
- A new environment shows as `branch missing` (`src/core/state.rs:571`).
- `set` only checks that the base exists, so `set dev --base dev` is accepted (`src/commands/set.rs:63-65`).
- `set` changes a locked environment and only adds a note (`src/operations/metadata.rs`).
- `unlock` has no override (`src/operations/metadata.rs:270-283`).
- A failed metadata push is a warning and success (`src/commands/init.rs:71-74`).
- `add` and `set` declare a local `--yes` that they never read (`src/commands/add.rs:24`, `src/commands/set.rs:50`).
- The `--json` help says only commands that need confirmation fail; the gate refuses every one without `--yes` (`src/cli.rs:59`, `src/core/render.rs:2037`).
