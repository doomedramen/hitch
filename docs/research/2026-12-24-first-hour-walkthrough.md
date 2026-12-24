# A new team's first hour

- **Track**: Being a new user
- **Question**: where does a developer in a small GitHub team get stuck in the first hour
  with Hitch 2.0.1?
- **How**: the README workflow followed literally with a debug build, in throwaway
  repositories with a local bare origin: a fresh repository, one that already had long-lived
  `dev` and `qa` branches, and a teammate's clone. Items marked (checked) were reproduced a
  second time. Not covered: real GitHub, `hitch setup`, `hitch pr`, approvals, installing.

A first environment takes three commands: `init`, `add`, `promote`.

## Blocks the newcomer

1. (checked) `cargo install hitch`, the README's first install line, installs an unrelated
   crate by another author. The Homebrew formula and the GitHub release (macOS, Linux,
   Windows) are correct, but the README does not mention the release downloads.
2. (checked) In a repository that already has `dev`, `hitch add dev --base main` then
   `hitch promote f1 dev` replaces `origin/dev`. Commits that were only on `dev` are gone from
   origin. The plan says "Current dev = main" and never names them. The old tip survives only
   in local `refs/hitch/prev` and `refs/hitch/backup`.
3. `hitch promote main dev` writes a declaration that Hitch then refuses to read. Every later
   command fails, and `dev` stays locked. Only editing `hitch-metadata` by hand recovers.
4. In a fresh clone, `hitch promote` fails because an already promoted branch has no local
   copy, although `origin` has it.
5. A promote refused for a conflict with a peer advises rebasing onto that peer. Doing so
   gives the same refusal, and the rebased branch now carries the peer's commits.
6. After `hitch resolve --continue` on a peer conflict, `status` and `why` still say the
   branch is held.
7. `hitch release` refused for a peer conflict advises rebasing onto `main`, which changes
   nothing.

## Confuses the newcomer

8. `hitch resolve` does not say that `git add` is needed. It mentions `--record` only after
   the choice has passed.
9. A declined or impossible push exits 0, and `status` says "up to date" while origin is
   stale.
10. Every promote asks to overwrite the remote branch, even when it creates it. `rebuild`
    asks twice.
11. A branch that was never pushed can be promoted. Teammates then see it as missing.
12. A commit made directly on `dev` is not noticed by `status`, and the next rebuild drops it.
13. `hitch add` defaults to base `main` in a repository whose default branch is `master`.
    `status` calls a new environment "branch missing". Without an origin, every command
    repeats push warnings.

## Cosmetic

14. Outside a repository the error shows library internals. `hitch doctor` says "All checks
    passed" while the declaration cannot be read.

## What it means

Items 1 to 7 are trust defects. The rest shape the first-hour milestone.
