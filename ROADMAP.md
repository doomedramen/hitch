# Roadmap

What the project sets out to achieve, in the order it is built. The human owns this
file: the milestones are theirs, at whatever size suits them. Every ticket names one
milestone, and work is taken from the earliest milestone that is not signed off.

A milestone is also the human's review gate (L13). When its tickets are done, the loop
builds a review pack in `milestones/` and waits for a sign-off before it starts the
next one.

`Planned` is the date the milestone's tickets were written. They are written when the
milestone becomes current, not before. `Signed off` is the date the human approved the
milestone, or `unattended <date>` when the loop runs without the pause.

## Milestones

### 1. Trust

- **Goal**: Hitch never loses a commit, crashes, skips a lock or an approval, or reports
  success when something failed.
- **Done when**: everything below is built, each with a test that fails without it.
  - The four defects named in `docs/knowledge.md` under "Known defects", and items 1 to 7 and
    9 of the [first-hour finding](docs/research/2026-12-24-first-hour-walkthrough.md).
  - `hitch add` refuses an existing branch, a stray commit stops a rebuild, and a refused
    promote prints remedies that work.
  - Hitch asks once, and a failed push is a failure.
  - Fixing clashes in the environment, and saved resolutions, are removed.
  - Hitch names the Git version it needs, and Windows is gone from releases and CI.
  - Every other gap in `docs/features/` that breaks one of the five "Must never happen" rules
    in `docs/goals.md`. The remaining gaps wait for the next milestones.
- **Shown by**: terminal output of each defect, before and after.
- **Planned**: 2026-12-24
- **Signed off**: not yet

### 2. First hour

- **Goal**: a small GitHub team goes from installing Hitch to a working `dev` by following the
  README, including a teammate's fresh clone.
- **Done when**: the new-user walkthrough finishes on a real GitHub test repository with no
  blocking or confusing step.
- **Shown by**: the whole walkthrough, on that repository.
- **Planned**: not yet
- **Signed off**: not yet

### 3. Clear history and 3.0

- **Goal**: `hitch log` tells the whole story, release previews are accurate, and scripts can
  rely on Hitch.
- **Done when**: "Honest history", "Accurate conflict predictions" and "One spelling for JSON
  values" in `docs/knowledge.md` are built, and flags, exit codes and JSON fields freeze at
  version 3.0.
- **Shown by**: `hitch log` and a release preview on a sample repository, and the list of what
  is frozen.
- **Planned**: not yet
- **Signed off**: not yet

### 4. Desktop

- **Goal**: the desktop app is worth using beside the command line. Details are settled when
  this milestone becomes current.
- **Done when**: to be settled with the human.
- **Shown by**: to be settled with the human.
- **Planned**: not yet
- **Signed off**: not yet
