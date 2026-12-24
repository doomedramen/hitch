# Housekeeping: cleanup, push, branch, completion, global flags

Small commands that keep a repository tidy and the flags every command shares.

## Commands and flags

| Command | Arguments and flags | Default |
| --- | --- | --- |
| `hitch cleanup` | INFERRED: `--apply`, `--env <env>` (archive refs only), `--yes` | preview, deletes nothing |
| `hitch push <branch>` | INFERRED: `-f/--force` (with lease) | plain push to origin |
| `hitch branch <name> <from>` | none | |
| `hitch completion <shell>` | INFERRED: `bash`, `zsh`, `fish`, `powershell`, `elvish` | script on stdout |

### Global flags

| Flag | Effect | Default |
| --- | --- | --- |
| `--yes`, `-y`, `HITCH_YES=1` | INFERRED: answer yes to prompts; the plan and receipt still print | off |
| `--no-push` | README: run without pushing. Help says "never touch the remote"; no command does with it on | pushes |
| `--json` | one document on stdout, diagnostics on stderr; see [json-output.md](json-output.md) | off |
| `--verbose` | INFERRED: step-by-step logs | off |
| `--help`, `--version` | INFERRED: standard. `hitch` with no arguments prints help and exits 0 | |

## Behaviour

INFERRED unless README.md states it.

### cleanup
1. Candidates are local branches that are not promoted anywhere, not a base, not named like an environment, not `hitch-metadata`, not `hitch-tmp-*` and not the current branch.
2. A candidate checked out in another worktree is kept and its path named. One git would refuse to delete (not merged into its upstream or `HEAD`) is kept, with the `git branch -D` you can run yourself.
3. An unknown `--env` name is an error. It also prunes old archive refs (`backup/`, `prev/`), keeping the newest 10 per environment in each. Build records are never pruned.
4. Without `--apply` it prints the plan. With `--apply` it asks, then deletes and prints a receipt.

### push
0. With `--no-push` it refuses and pushes nothing.
1. If `hitch setup` has run here (deploy key file exists), pushes with that key; otherwise pushes to origin normally.
2. `--force` leases against the last origin commit this repository saw.

### branch
1. Needs a clean tree.
2. It promotes nothing; [the `--to` flag is removed](../decisions/2026-12-24-remove-branch-to.md).
3. Runs `git checkout -b <name> <from>`, leaving you on the new branch.

### completion
Generated from the real command tree. Needs no git repository. Example: `hitch completion zsh > ~/.zsh/completions/_hitch`.

### Prompts, locks and exit codes
1. INFERRED: A prompt with no terminal fails and says to pass `--yes` or set `HITCH_YES=1`.
2. Under `--json` without `--yes`, every command that changes something fails and writes nothing.
3. INFERRED: Mutating commands take a repository-wide lock and first finish any interrupted publish. `status`, `tree`, `why`, `log`, `diff`, `doctor`, `setup`, `conflicts`, `guard`, `approvals list/status` do not.
4. Exit 0 success, 1 failure, 2 for a `rebuild` (or its dry run) that holds a branch. A command that finished only in part, such as [one whose push failed](../decisions/2026-12-24-ask-once-before-pushing.md), fails.
5. A command that changes an environment shows its plan, including the push, and [asks once](../decisions/2026-12-24-ask-once-before-pushing.md).
6. Under `--json`, a command with no JSON document leaves stdout empty.
7. Output is plain words; an error outside a repository shows no library internals.

### Supported systems and installing

- macOS and Linux, with Git 2.38 or newer. On an older Git, Hitch [stops at once and names the version it needs](../decisions/2026-12-24-supported-systems-and-versions.md). Windows is not supported.
- Install with Homebrew, or with the installer or downloads of a GitHub release. [There is no `cargo install`](../decisions/2026-12-24-no-cargo-install.md).
- Flags, exit codes and JSON fields [may change until 3.0](../decisions/2026-12-24-contracts-freeze-at-3-0.md); `CHANGELOG.md` lists each break.

## States and errors

INFERRED (whole section):

- `cleanup` with nothing to do: "Nothing to clean up." (`--json` still emits a document).
- `cleanup` preview with only kept branches does not suggest `--apply`.
- `cleanup` delete that fails: the receipt of what did apply prints, then exit 1 with each cause and the retry command. Nothing retries by itself.
- `cleanup --apply` whose plan went stale is refused; rerun it.
- `push`: git errors pass through. A forced push is rejected if origin moved since last seen.
- `branch`: an existing name or unknown `<from>` fails in git.
- Outside a git repository every command except `completion` (and help) fails.

## Rules and limits

INFERRED (whole section):

- `cleanup` never forces a delete and never deletes remote branches.
- `cleanup --env` does not narrow which branches are protected or deleted.
- `cleanup` considers every local branch, including ones Hitch never knew about.
- `COLUMNS` controls the `status` matrix width. Colour is off under `--json`.
- `cleanup` deletes only branches that were once promoted, are in no environment now, and are fully merged ([decision](../decisions/2026-12-24-cleanup-deletes-only-once-promoted-branches.md)).

## Acceptance

Tests are in `tests/integration/` unless a path is given.

| Check | Test |
| --- | --- |
| Preview lists candidates, deletes nothing | `cleanup_tests::test_cleanup_dry_run_lists_candidates` |
| Promoted branches are spared | `cleanup_tests::test_cleanup_skips_promoted_branches` |
| Unmerged branch is kept | `cleanup_tests::a_cleanup_plan_keeps_an_unmerged_branch_instead_of_promising_to_delete_it` |
| Worktree branch is kept | `cleanup_tests::a_branch_checked_out_in_a_linked_worktree_is_kept_and_named_correctly` |
| Failed delete exits 1 after the receipt | `cleanup_tests::a_delete_that_fails_at_apply_time_is_reported_after_the_receipt_and_exits_one` |
| Archive refs pruned, build record kept | `cleanup_tests::test_cleanup_prunes_old_archive_refs_per_env_per_namespace`, `test_cleanup_does_not_prune_the_build_record_ref` |
| Push new branch; forced push with lease | `push_tests::test_hitch_push_plain_pushes_new_branch_to_remote`, `test_hitch_push_force_succeeds_against_existing_remote_branch`, `..._rejects_when_remote_moved_since_last_observed` |
| Branch creation; missing environment | `branch_tests::test_hitch_branch_basic`, `test_hitch_branch_missing_env` |
| `branch --to` does not exist | (no test yet) |
| `push --no-push` pushes nothing | (no test yet) |
| `cleanup --env <unknown>` is an error | (no test yet) |
| `--json` leaves stdout empty on unsupported commands | (no test yet) |
| An older Git is refused with the version needed | (no test yet) |
| Outside a repository the error is plain words | (no test yet) |
| Completion for all shells and subcommands | `src/commands/completion.rs`: `test_completion_generates_for_all_shells`, `..._covers_all_subcommands` |
| `HITCH_YES` acts like `--yes` | `json_support_tests::hitch_yes_env_var_confirms_like_the_flag` |
| `--json` command list matches the code | `json_support_tests::the_documented_json_command_list_is_the_real_one` |

## Differs from the code today

- `cleanup` also deletes merged branches that were never promoted (`src/operations/cleanup.rs`).
- `push` ignores `--no-push` (`src/commands/push.rs:18-34`, against `src/cli.rs:22-24`).
- `branch --to` still exists, and edits a locked or approval-gated environment with no check (`src/commands/branch.rs:26-45`).
- `cleanup --env <typo>` is not checked; the archive sweep covers nothing (`src/operations/cleanup.rs:573-582`).
- `cleanup` declares a local `--yes` whose value is never read (`src/commands/cleanup.rs:31`).
- The `--json` help says only commands that need confirmation fail (`src/cli.rs:59`, `src/core/render.rs:2037`).
- `tree`, `diff` and `approvals list` print to stdout under `--json` (`src/commands/diff.rs:58`, `src/commands/tree.rs:82`).
- No Git version check exists (nothing in `src/` mentions 2.38).
- README still offers `cargo install hitch`, which installs another author's tool (`README.md:206`).
- Outside a repository the error shows library internals ([walkthrough](../research/2026-12-24-first-hour-walkthrough.md) item 14; `src/main.rs:38-40`).
