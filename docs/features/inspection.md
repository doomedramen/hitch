# Inspection: status, why, log, tree, diff

These commands answer "what is in my environments, why, and what happened" without changing branches. *Desired* is what an environment declares (base plus promoted branches). *Actual* is what its last build contained, as recorded at build time. None of them takes the repository lock. `--json` output for `status`, `why` and `log` is described in [json-output.md](json-output.md).

## Commands and flags

| Command | Arguments and flags | Default |
| --- | --- | --- |
| `hitch status` | `--environments [NAME]`: per-environment, per-branch view. `--verbose` | feature x environment matrix |
| `hitch why <branch\|environment> [environment]` | INFERRED: `--verbose` | branch in every environment |
| `hitch log` | `--env <name>`, `--branch <name>`. INFERRED: `-n/--limit <n>`, `--verbose` (adds the settings commit) | limit 20 entries |
| `hitch tree` | INFERRED: `--verbose` | all environments |
| `hitch diff <env>` | INFERRED: `--branch <name>` (one promoted branch), `--stat` (file statistics) | commits each branch is ahead of base |

## Behaviour

### status
1. Shows a matrix with one row per promoted branch and one column per environment, then one line per environment: composition (`dev = main + a`), health, last rebuild time.
2. INFERRED: Cells are `— not desired`, `● included`, `⛔ held`, `= in base`, `↻ needs rebuild` (declared after the last build), `? actual unknown` (no build record), `! missing` (no local or cached origin ref).
3. INFERRED: Health words are `up to date`, `holding back N branch(es)`, `needs rebuild`, `never built`, `not known, no build record`, `branch missing`. A lock shows as 🔒 on the line.
4. INFERRED: Then "Suggested actions" (`hitch rebuild <env>` for environments that need a rebuild, are never built, or whose branch is missing), "Quick commands", and, if `hitch setup` has run here, a warning naming unprotected branches.
5. `--environments` shows the older view. INFERRED: per environment it shows lock holder, numbered branches with glyphs, rebuilt and released times, branches already in the base with the `hitch demote` command, and the status block. "Held in the last build" is a recorded fact; "would be held on the next rebuild" is a prediction.
6. INFERRED: If `COLUMNS` is set and the matrix is wider, a short summary pointing at `--environments` replaces it. With `COLUMNS` unset or 0 the full matrix prints.
7. INFERRED: `status` does not contact the remote. Staleness compares recorded commit ids with current refs, not timestamps.
8. `status` says when an environment is [not on the remote yet](../decisions/2026-12-24-ask-once-before-pushing.md).
9. `status` shows [commits on an environment branch that Hitch did not put there](../decisions/2026-12-24-stray-commits-stop-a-rebuild.md), with their authors.
10. `status` answers within one second for 5 environments of 20 branches each (a target in [goals](../goals.md), not yet measured).

### why
1. `why <branch>`, `why <branch> <env>` and `why <env>` are the only forms. Output shows Desired, Actual, membership, what Hitch did and the command that would fix it.
2. INFERRED: It also reports a lock that would refuse the next operation.

### log
1. Lists Hitch's own events (created, removed, base changed, promoted, demoted, rebuilt, released, locked, unlocked, approval requested/voted/granted/rejected/applied/cancelled), newest first. It is not a git log.
2. INFERRED: It reads only the local settings branch and never fetches. The lock and unlock that a command takes around itself are hidden; manual `lock`/`unlock` show.
3. INFERRED: Only the newest rebuild of an environment can report holds. Older ones are shown as unrecorded, not as clean.
4. A release names its target branch.
5. A lock left behind by an interrupted operation shows, and so does the unlock that clears it.
6. An approval is one line.

### tree
INFERRED:
0. A base loop in the settings is reported as an error, never a crash or a silent omission.
1. Prints each base branch with the environments built on it, each as `[env] <composition>` with `[LOCKED]` if locked.
2. Promoted branches are listed below, sorted by name. A branch that would be held on the next rebuild gets `⛔` and `(conflicts with X — held on rebuild)`. An environment used as another's base nests.

### diff
INFERRED:
1. Prints, per promoted branch in declaration order, `git log --oneline base..branch` and a commit count.
2. `--stat` prints `git diff --stat base...branch`.
3. A branch with only a cached `origin/<name>` ref is compared through that ref.

## States and errors

INFERRED (whole section):
- Not initialised: `log` says `hitch init`. Others fail when they read the settings.
- No environments: `status` and `tree` say "No environments configured" and suggest `hitch add <environment>`.
- Nothing promoted: the matrix becomes one line, "Nothing is promoted yet. Promote a branch with: hitch promote <branch> <env>".
- Unknown environment: `status --environments X` and `why b X` list the configured names. `log --env X` errors only if X is neither configured nor in history. `diff X` says it does not exist.
- `why` on a name that is both an environment and a promoted branch refuses and shows both ways to ask (`why <name> <env>`, `status --environments <name>`).
- `why` on a name that is neither an environment, a declared branch, a local branch nor a cached origin branch errors, with or without an environment argument.
- `log` with nothing to show: "No activity yet." Unreadable history entries are counted in a footer and the exit code stays 0. A cut-off list says to use `--limit`.
- `diff` on an environment with no branches says there is nothing to diff. `--branch` not promoted there is an error. A git failure for one branch is a warning; the exit code stays 0.
- No build record is a normal state: "Actual unknown", exit 0. It happens for environments built by older Hitch, and clears on the next `hitch rebuild`.

## Rules and limits

- These commands do not check out, build or move branches.
- INFERRED: A branch with only a cached `origin/<name>` ref counts as present in `status`; one never fetched counts as missing.
- INFERRED: The hold prediction runs the same composition a rebuild runs, using local refs then cached origin refs.
- INFERRED: `tree` and `diff` have no `--json` document.

## Acceptance

Tests are in `tests/integration/`.

| Check | Test |
| --- | --- |
| Status without init / with no environments | `status_tests::test_hitch_status_without_init`, `..._empty_configuration` |
| Base branch moving is reported | `status_tests::test_hitch_status_detects_base_branch_changes` |
| Rebased or backdated commits still mean needs rebuild | `state_model_tests::test_a_rebased_feature_is_needs_rebuild_even_though_its_commits_are_newer`, `test_a_backdated_commit_still_counts_as_needs_rebuild` |
| No build record renders and exits 0 | `state_model_tests::test_hitch_status_renders_legacy_unknown_and_still_exits_zero` |
| Held-last-build and would-be-held are worded differently | `state_model_tests::test_status_distinguishes_a_held_branch_from_one_that_would_be_held` |
| `--environments NAME` shows one environment | `status_tests::test_hitch_status_environments_scopes_to_one_name` |
| `status --json` is one document | `status_tests::test_hitch_status_json_is_a_document_not_prose` |
| `why` ambiguity names both readings | `why_tests::test_why_a_name_that_is_both_an_environment_and_a_branch_names_both_readings` |
| `why` agrees with the matrix | `why_tests::test_why_agrees_with_the_status_matrix_about_every_branch` |
| `why` and `log` ignore the repo lock | `why_tests::test_why_does_not_take_the_repository_lock`, `log_tests::hitch_log_does_not_take_the_repo_lock` |
| `log` hides operation locks, keeps manual ones | `log_tests::a_promote_is_not_bracketed_by_lock_events`, `a_manual_lock_and_unlock_are_events` |
| `log` of a removed environment works | `log_tests::hitch_log_of_a_removed_environment_is_still_valid` |
| Tree shows nesting and held glyph | `tree_tests::test_hitch_tree_nested_environments`, `test_hitch_tree_shows_held_branch_glyph` |
| Diff modes and errors | `diff_tests::test_diff_stat_mode`, `test_diff_empty_env`, `test_diff_unknown_branch_fails` |
| `status` shows an environment not on the remote | (no test yet) |
| `status` shows stray commits | (no test yet) |
| `status` meets the one-second target | (no test yet) |
| `log` names a release target, shows a stuck lock and its unlock, prints an approval as one line | (no test yet) |
| `tree` reports a base loop | (no test yet) |
| `why <typo> <env>` errors; an origin-only branch is explained | (no test yet) |
| `diff` works for an origin-only branch | (no test yet) |
| `tree` and `diff` leave stdout empty under `--json` | (no test yet) |

## Differs from the code today

- `status` has no "not on the remote" state (`src/core/state.rs:312-337`).
- `status` does not look for stray commits (`src/core/state.rs:312-337`).
- `status --diff` still exists; its removal is [decided](../decisions/2026-12-24-remove-status-diff.md). It reads `hitch.json` from the current directory and compares it with the settings tip (`src/commands/status.rs:820,837`).
- `log` does not record a release's target (`src/core/activity.rs:44,237`).
- `log` hides a stuck operation lock and the unlock that clears it (`src/core/activity.rs:176`).
- `log` takes three lines for one approval (`src/core/activity.rs:295-325`).
- `tree` recurses with no visited set, so a base that is itself crashes it, and a rootless loop is left out (`src/commands/tree.rs:57-70,218-222`).
- `why <name> <env>` does not check that the name is a branch (`src/commands/why.rs:105-108`).
- `why <branch>` rejects an unpromoted branch that exists only on origin (`src/commands/why.rs:146-161`).
- `diff` passes bare names to git, so an origin-only branch gives a warning and exit 0 (`src/commands/diff.rs:69-87`).
- `tree` and `diff` print to stdout under `--json` (`src/commands/tree.rs:82`, `src/commands/diff.rs:58`).
