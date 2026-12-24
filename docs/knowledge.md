# Knowledge

Everything known about what Hitch is and is not. Detail lives in
[`features/`](features/); the explanations here stay short. The first version was filled
from `README.md`, `CHANGELOG.md`, `SECURITY.md` and the older plans.

## In scope

### Environments as desired state
An environment is a base plus an ordered list of branches, declared in `hitch.json` on
the `hitch-metadata` branch. The environment branch is regenerated from it, so removing a
feature never means undoing a merge.

### Releasing features to a durable branch
`hitch release` merges the promoted feature branches into a durable branch such as
`main`. It is optional: Hitch can be used only to build integration environments.

### Explaining every change
Every change shows a plan, applies it, and prints a receipt. Hitch says when it does not
know something, and never guesses.

### GitHub pull request workflow
Pull requests target the durable base branch. Hitch can open them and set up the branch
protection the workflow needs.

### Desktop app, in a later milestone
The desktop app gets its own milestone once the CLI start is smooth. Until then it only has
to keep building ([decision](decisions/2026-12-24-desktop-is-a-later-milestone.md)).

### One spelling for JSON values
Commands that change something spell values in PascalCase and read-only ones in snake_case.
They get one spelling before the contracts freeze
([decision](decisions/2026-12-24-contracts-may-break-until-the-freeze.md)).

### Honest history
`hitch log` names the target of a release, shows a stuck lock and the unlock that clears
it, and prints an approval as one line. Today the first two are missing and the third takes
three lines.

### Accurate conflict predictions
A release plan predicts dependent environments against the release's result, not the
current target. A peer that is only out of date is never blamed for another's clash.

### Existing branches are never taken over
`hitch add dev` refuses when a `dev` branch already exists, and says so. The team decides what
to do with its branch
([decision](decisions/2026-12-24-add-refuses-an-existing-branch.md)).

### A clash is fixed in the branches
`hitch promote` refuses a branch that clashes with one already in the environment. It names
the files and the other branch, and gives two remedies that work
([decision](decisions/2026-12-24-promote-refuses-a-clash-with-working-advice.md)).

The same rule holds when branches start to clash later. The rebuild holds the branch, and the
team fixes it in the branches. Saved resolutions and their replay are removed
([decision](decisions/2026-12-24-clashes-are-fixed-in-the-branches.md)).

### Stray commits on an environment branch are never dropped silently
If someone committed directly on `dev`, Hitch stops before rebuilding it, names the commits and
says how to keep them. A flag rebuilds without them
([decision](decisions/2026-12-24-stray-commits-stop-a-rebuild.md)).

### One question, before anything changes
The plan includes the push, and Hitch asks once. A failed push is a failure, and `hitch status`
shows an environment that is not on the remote yet
([decision](decisions/2026-12-24-ask-once-before-pushing.md)).

### Installing without Rust
Homebrew, and the installer and downloads of each GitHub release for macOS and Linux
([decision](decisions/2026-12-24-no-cargo-install.md)).

### Supported systems
macOS and Linux, with Git 2.38 or newer. Hitch says so at once on an older Git. Only
the latest Hitch version gets fixes
([decision](decisions/2026-12-24-supported-systems-and-versions.md)).

### Contracts freeze at 3.0
Until then, flags, exit codes and JSON fields may change. From 3.0, scripts keep working
([decision](decisions/2026-12-24-contracts-freeze-at-3-0.md)).

### Known defects
The code survey of 2026-12-24 found where the code falls short. Each file of
[`features/`](features/) lists them under "Differs from the code today". Four were reproduced:

- `hitch resolve --continue` on a base conflict drops any commit made on the feature branch
  while the resolution was open.
- `hitch set dev --base dev` is accepted, and `hitch tree` then crashes.
- `hitch branch <name> <from> --to <env>` changes a locked environment. The flag is removed
  ([decision](decisions/2026-12-24-remove-branch-to.md)).
- A promoted branch that has since been deleted cannot be demoted.

A walkthrough as a new user found more, including lost commits on an existing `dev`
([finding](research/2026-12-24-first-hour-walkthrough.md)).

## Out of scope

### Windows
Not supported for now. Releases and CI drop it
([decision](decisions/2026-12-24-supported-systems-and-versions.md)).

### Replacing Git
Feature branches, commits, merges, rebases and pull requests stay ordinary Git.

### CI/CD
Hitch produces branches. The team's existing CI/CD decides what happens when they change.

### Making conflicts disappear
Hitch detects conflicts, says which branches cause them, and helps resolve them.

### Enforcing approvals as a security control
Approvals are a coordination and audit aid. Identity comes from local Git config, so real
enforcement belongs to server-side branch protection (`SECURITY.md`).

## Features

- [Environments](features/environments.md): create, configure, lock and remove them.
- [Promote and demote](features/promote-demote.md): change what an environment contains.
- [Rebuild](features/rebuild.md): regenerate an environment, holding conflicting branches.
- [Release](features/release.md): merge an environment's features into a durable branch.
- [Conflicts](features/conflicts.md): see them, and update a branch that clashes with the base.
- [Inspection](features/inspection.md): status, why, log, tree and diff.
- [Approvals](features/approvals.md): require sign-off before a promotion.
- [GitHub](features/github.md): pull requests, setup, guard and doctor.
- [Housekeeping](features/housekeeping.md): cleanup, push, completion, global flags.
- [JSON output](features/json-output.md): the contract for scripts.
- [Desktop](features/desktop.md): the Tauri and React GUI.

## Functionality

### The user's working tree is never touched
Composition happens in Git's object database, never in the user's checkout.

### Hold by default, halt by choice
A conflicting branch is held out of the build and stays declared. An environment can be
set to halt instead. A release is always all-or-nothing.

### Interrupted publishes recover
A publish that dies part way is repaired or reported by the next command that changes
something.

## Ideas

Taken from the older plans. None is committed to.

- **Plan and receipt for `resolve` and `push`.** They are the two that lack it.
- **A public GitHub App with a token backend**, so that nobody can click Merge around
  Hitch ([plan](hitch-setup-commands-plan.md)).
- **Feature groups** (`group:`, `depends_on:`), held together when one conflicts.
- **Halt by default for approval-gated environments.**
- **Notify the owner of a held branch**, by last commit author or by who promoted it.

## Rejected

### Publishing on crates.io, 2026-12-24
The name `hitch` is taken, and the first audience rarely has Rust installed.

### Fixing a refused promote in the environment, 2026-12-24
Tested: the fix disappears when someone else promotes, and a release ignores it.

### Replacing or adopting an existing environment branch, 2026-12-24
Flags for either were considered. The human preferred a plain refusal.

### Building a separate version control system ("Strata"), 2026-08-28
Its core already ships in jj, and the rest needs whole-team buy-in. Its sections on
resolutions, attestations and risks stay useful as background
([spec](derived-vcs-spec.md)).

### Shared resolutions, 2026-12-24
Built in earlier versions, first considered with git-rerere and then keyed on the exact
conflict. Removed because a fix must live in a branch to last.