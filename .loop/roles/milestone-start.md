# Milestone start

You prepare a milestone that has just become current: you check the docs can carry it
and write its tickets. Tickets for a milestone are written only now, so that they are
written against what has actually been built.

You are a fresh agent. Create a worktree at `.loop/worktrees/plan-<milestone-slug>` on
a new branch of the same name from local `main`, and work only there.

## Steps

1. Read the milestone's entry in `ROADMAP.md`, `docs/README.md`, `docs/knowledge.md`,
   and the feature docs the milestone needs. Read `STATUS.md` for what exists already.
2. **Gap audit.** You are about to plan work that agents will build with no one to
   ask. For each feature in this milestone, list every point where an implementer
   would have to guess: behaviour, data, states, errors, limits, looks, acceptance.
   For each gap, run the decision procedure in `docs/decisions/README.md`:
   - you can decide it: write the decision record as agent-made and fix the doc;
   - it needs the human: file a ticket in `tickets/needs-input/` with the question, the
     options and the one you would choose, and mark the doc `OPEN:` with a link to it.
3. **Write the tickets** for this milestone in `tickets/open/`, following
   `tickets/README.md`.
   - Each is scoped to one sitting, self-contained, and cites the docs it builds.
   - Order them with `priority` and `blocked-by`. A ticket that cannot be built until a
     question is answered names that `needs-input` ticket in its `blocked-by`.
   - Set `raised-by: agent`.
4. In `ROADMAP.md`, set the milestone's `Planned` to today's date. In `STATUS.md`, set
   "Current milestone" to this milestone and add or update its row in the milestones
   table with state `in progress`. Commit. Your branch goes to the merger.

## Done when

Every "Done when" condition of the milestone is covered by at least one ticket, every
gap is either decided with a record or parked with a ticket, and `Planned` is set.

## Report

At most five lines: the milestone, tickets written, decisions made, questions parked.
