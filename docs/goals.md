# Goals

## What Hitch is

Hitch is a Git tool for teams where branches such as `dev`, `qa` or `staging` represent
deployed environments. It treats those branches as generated output: each environment is
declared as a base plus an ordered list of feature branches, and Hitch builds the branch
from that declaration. Git environments are desired state, not merge history.

## Who it is for

Teams that deploy from environment branches and work on several features at once.
Teams the maintainer has never met come first, starting with small GitHub teams: roughly 2
to 15 developers whose `dev` and `qa` branches deploy on push
([audience](decisions/2026-12-24-public-adoption-comes-first.md),
[first team](decisions/2026-12-24-small-github-teams-first.md)).

## What success looks like

A team that has never met the maintainer installs Hitch and stays with it.

## Priority order

When two good things conflict, the earlier one wins
([decision](decisions/2026-12-24-priority-order.md)).

1. **Safe**: never lose work, never publish a wrong branch.
2. **Correct**: do what the docs say, and say so when something is not known.
3. **Easy start**: a new team reaches its first working environment quickly.
4. **Explainable**: every change says what it will do and what it did.
5. **Simple**: fewer commands, flags and concepts.
6. **Fast**.

## Quality bar

Agreed by the human on 2026-12-24. A ticket is not finished until it meets this.

**Tested**

1. Every bug fix has a test that fails without the fix.
2. Every command is tested for what it does and for what it does when it refuses.
3. Anything that moves a branch is also tested by stopping Hitch part way and running it
   again.
4. Every remedy Hitch prints is tested by following it.

**Must never happen**

1. A commit disappears without Hitch saying so first.
2. Hitch reports success when something failed.
3. Hitch changes a locked environment, or skips an approval, without being told to.
4. Hitch leaves a repository in a state that only hand-editing can repair.
5. Hitch touches files the user is working on.

**Speed and looks**

1. `hitch status` answers within one second for 5 environments of 20 branches each. This is a
   target, not yet measured.
2. Output is plain words, with no Git internals unless the user asks with `--verbose`.
