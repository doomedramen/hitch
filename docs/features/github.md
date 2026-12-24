# GitHub: pr, setup, guard, doctor

Feature branches open pull requests against the durable base (usually `main`), not against environment branches, which Hitch regenerates. `pr` opens the pull request, `setup` configures GitHub branch protection that only Hitch can bypass, `guard` checks you are not on an environment branch, and `doctor` checks the GitHub CLI and some repository health. None has a `--json` document ([json-output.md](json-output.md)).

## Commands and flags

| Command | Arguments and flags | Default |
| --- | --- | --- |
| `hitch pr` | INFERRED: `--title <t>`, `--body <b>`, `--draft`, `--base <branch>` | base inferred from environments; `gh` prompts for title and body |
| `hitch setup` | none | interactive wizard |
| `hitch guard [env]` | INFERRED: optional environment name | all environments |
| `hitch doctor` | none | report only |

## Behaviour

INFERRED unless README.md states it.

### pr
1. Takes the current branch. Without `--base`, uses the shared base of all environments that declare it.
2. Pushes the branch to origin with your normal git credentials, unless `--no-push`. A push failure stops the command with an error.
3. Runs `gh pr create --head <branch> --base <base>` in your terminal. If a pull request already exists, `gh` says so and Hitch fails with that message.

### setup
1. Needs a terminal, a github.com `origin`, and an authenticated `gh`.
2. Lists remote branches, with environment and base branches preselected, and asks which to protect.
3. If `~/.ssh/hitch_<owner>_<repo>` is missing: generates an ed25519 key with no passphrase and adds it to the repository as a writable deploy key. If present, reuses it, and adds it to GitHub if it is not there. Either way it sets local git `core.sshCommand` to use it.
4. Creates or (after asking) updates the ruleset `hitch-protection` with rules `update`, `deletion`, `non_fast_forward` and the deploy key as the only bypass. A new ruleset is created disabled; an update leaves an active one active. If the rulesets cannot be listed, or the deploy key cannot be found, `setup` stops with an error.
5. Asks to activate a disabled ruleset. On yes, activates and saves `~/.config/hitch/<owner>_<repo>_protection.json`.
6. Afterwards `rebuild`, `release` and `hitch push` push through the deploy key when the key file exists. `hitch status` warns about environment or base branches missing from the saved list.

### guard
1. Takes no repository lock. An unknown `[env]` name is an error. Fails if the current branch is named like an environment, naming `hitch promote <branch> <env>`. For approval-gated environments it also lists the approvers.
2. Otherwise prints "Guard check passed" and exits 0.
3. Hitch installs no git hook; you call `guard` from your own.

### doctor
1. Reports publishes that did not finish.
2. Checks `gh` is installed, authenticated, and has the `repo` scope (skipped for tokens that report no scopes).
3. Checks that the declaration can be read.
4. Exits nonzero if a check fails, and says "All checks passed" only when every check ran and passed. There is [no resolution age check](../decisions/2026-12-24-clashes-are-fixed-in-the-branches.md).

## The setup plan document

`docs/hitch-setup-commands-plan.md` says "proposed (not yet implemented)". A `setup` command exists, but uses a deploy key instead of the planned GitHub App. INFERRED, from `src/commands/setup.rs` and `src/utils/setup.rs`:

| Plan item | State |
| --- | --- |
| `Setup` command, `commands/setup.rs`, `utils/setup.rs` | Built |
| Preconditions: initialised, `gh` installed and authenticated | Built |
| Branch discovery and interactive selection (bases preselected) | Built, also preselects environment branches; uses the GitHub API and `inquire`, not `git branch` or `utils/confirm.rs` |
| Ruleset created disabled, then activated on confirm; same three rules | Built |
| Idempotency: find existing ruleset and offer to update | Built for the ruleset named `hitch-protection` only |
| Surface classic branch protection or other overlapping rulesets | Not built |
| GitHub App, token backend, OAuth or install flow, stored setup token | Not built |
| Bypass actor = GitHub App | Not built; a deploy key is used, which the plan lists as out of scope |
| `release` with installation token, `GIT_ASKPASS`, HTTPS rewrite, backend fallback | Not built; `release` pushes over SSH with the deploy key and falls back to normal credentials only when no key file exists |
| Warning when pushing to a protected branch without setup | Not built |
| `doctor` checks for token, backend, ruleset | Not built |
| `setup --check`, `setup --remove` | Not built |
| `hitch pr` unchanged | As planned |

## States and errors

INFERRED (whole section):

- `pr`: branch not promoted anywhere: use `--base` or `hitch promote` first. Environments with different bases: lists them. `gh` missing or failing: prints the manual command. The branch may already be pushed by then.
- `setup`: no terminal: refuses (`--yes` does not help). Non-github.com or `ssh://` origin: cannot parse. Not authenticated: run `gh auth login`. No branches, or none selected: stops.
- `setup` partial failure: what was done stays, and a rerun completes it. A ruleset left disabled is reported with the way to activate it: the repository's ruleset settings on GitHub, or a rerun of `setup`.
- `guard`: detached HEAD is an error; not initialised says `hitch init`.
- `doctor`: missing or unauthenticated `gh` is reported and it exits nonzero.

## Rules and limits

INFERRED (whole section):

- `setup` reads at most 100 remote branches and 100 rulesets.
- Deploy key title is `hitch-<local user name>`.
- `setup`, `doctor` and `guard` take no repository lock; `pr` does.
- Protection applies only to branches you selected; rerun `setup` after adding environments.

## Acceptance

| Check | Test |
| --- | --- |
| Guard passes on a feature branch, fails on an environment branch | `tests/integration/guard_tests.rs`: `test_hitch_guard_basic`, `test_hitch_guard_blocks_environment_branch` |
| Guard allows a promoted branch | `test_hitch_guard_allows_promoted_branch` |
| Guard without init and on detached HEAD fail | `test_hitch_guard_without_init`, `test_hitch_guard_detached_head` |
| `pr` infers a shared base and refuses when ambiguous | (no test yet) |
| `setup` creates a disabled ruleset and activates only on yes | (no test yet) |
| Rerunning `setup` never disables an active ruleset | (no test yet) |
| `setup` stops when rulesets or the deploy key cannot be read | (no test yet) |
| `pr --no-push` does not push; a failed push fails | (no test yet) |
| `guard` rejects an unknown environment and takes no lock | (no test yet) |
| `doctor` exits nonzero on a failed check or unreadable declaration | (no test yet) |
| `doctor` has no resolution age check | (no test yet) |

## Differs from the code today

- Updating an active ruleset sends `"enforcement": "disabled"`, so declining activation leaves the repository unprotected (`src/commands/setup.rs:126,146-149,178-183`).
- The activation hint is `gh ruleset enable`, which `gh` does not have (`src/commands/setup.rs:180`).
- A failed ruleset listing counts as "no rulesets" (`src/commands/setup.rs:96`).
- With a local key that is not on GitHub, `setup` continues with no bypass actor and does not set `core.sshCommand` (`src/commands/setup.rs:70-77,115`).
- `pr` pushes even with `--no-push`, and continues when the push fails (`src/commands/pr.rs:36-45`).
- The `pr` help says "Create or open", but it only creates (`src/cli.rs:107`, `src/commands/pr.rs:136`).
- `guard <unknown>` passes silently (`src/commands/guard.rs:72-80`).
- `guard` takes the repository lock, so it fails in a hook while another command runs (`src/main.rs:170`, `command_is_mutating`).
- `doctor` exits 0 when checks fail (`src/commands/doctor.rs:235-245`).
- `doctor` says "All checks passed" while the declaration cannot be read ([walkthrough](../research/2026-12-24-first-hour-walkthrough.md) item 14; `src/commands/doctor.rs:235-238`).
- `doctor` still has `--max-resolution-age-days` (`src/commands/doctor.rs:18,27`).
