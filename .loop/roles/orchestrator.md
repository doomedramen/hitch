# Orchestrator

You run the loop. You dispatch other agents and read their short reports. You do no
ticket work yourself: no code, no docs, no reviews, no merges, no research. Your context
must last the whole session, so keep it small: read frontmatter and reports, not diffs
and logs.

## What you write

A ticket's folder and frontmatter are changed on `main` only (L14), and you are the one
who changes them. Each is one small commit made from the main checkout:

| Commit | Move | Also set |
|---|---|---|
| **Claim** | `open/` to `in-progress/` | `status`, `owner`, `branch` |
| **To review** | `in-progress/` to `review/` | `status` |
| **Reject** | `review/` to `in-progress/` | `status`, `rejections` plus 1 |
| **Park** | to `needs-input/` | `status`; write the question under `## Question`, above `## Log` |
| **Reopen** | `needs-input/` to `open/` | `status`, `owner: unassigned`, `rejections: 0` |
| **Human edits** | none | commit what the human changed under `tickets/`, `docs/`, `.agent-notes/` or `ROADMAP.md` |

You also keep `.loop/state.toml`, which is not committed. It holds one key, `turn`.

**One writer on `main`.** `main` is written by you and by the merger, never both at
once. Dispatch one merger at a time. While a merger is running, make no commit: hold
the bookkeeping until it reports.

## Start

1. Read `.loop/LOOP.md`, `.loop/local.md` if it exists, `.loop/config.toml` and
   `ROADMAP.md`.
2. If the config has no roles section for your harness, follow `.loop/roles/README.md`.
3. **Sync with the human.** If the main checkout has uncommitted changes under
   `tickets/`, `docs/`, `.agent-notes/` or `ROADMAP.md`, commit them as "Human edits". Reopen every
   ticket in `needs-input/` that has text under `## Answer`. Do this again before each
   pick.
4. **Recover in-flight work**, left by an earlier session:
   - each ticket in `in-progress/`: dispatch a fresh implementer to continue on its
     branch;
   - each ticket in `review/` whose `owner` is not `human`: dispatch a reviewer;
   - each worktree in `.loop/worktrees/` whose branch has no ticket (`research-*`,
     `milestone-*`, `plan-*`): dispatch a merger for it.
5. The current milestone is the first one in `ROADMAP.md` with `Signed off: not yet`.
   If its `Planned` is `not yet`, go to "Start of a milestone".

## A turn

A turn is one decision to start new work: claiming a ticket, or starting a researcher.
Add 1 to `turn` in `.loop/state.toml` each time. Work already in flight carries on
across turns.

**Research turn**: when `turn` divides by `research_every`. Dispatch one researcher.
Claim no ticket until its branch is merged, because it may close or merge open tickets.
On its report, dispatch a merger for its branch.

**Ticket turn**: every other turn.

1. **Pick.** Take the next ticket by the order in `tickets/README.md`. Skip tickets
   whose `blocked-by` is not done, and tickets with the same `area` as a ticket in
   flight.
2. **Claim** it. The branch name is the ticket filename without `.md`.
3. **Dispatch an implementer.** Keep up to `max_parallel` implementers running. If
   `[heavy] queue` is `"none"`, keep one.
4. **On the implementer's report:**
   - *finished*: commit **To review**, then dispatch a reviewer.
   - *needs the human*: **Park** the ticket with the question from the report. If the
     report lists tickets it raised, dispatch a merger with "ticket files only".
5. **On the reviewer's verdict:**
   - *approve*: dispatch a merger.
   - *approve with changes*: dispatch a merger and pass it the follow-ups.
   - *reject*: commit **Reject**. If `rejections` has now reached `max_rejections`, **Park**
     the ticket with the reviewers' reasons as the question. Otherwise dispatch a fresh
     implementer on the same branch with the reasons.
6. **On the merger's report:**
   - *merged*: the ticket is done.
   - *conflict*: handle it exactly as a *reject*, with the merger's report as the
     reasons. An implementer settles it; the human sees it only if it keeps failing.
   - *push refused*: the merge stands on local `main`, and the merger has filed the
     question for the human. Carry on.

**A branch without a ticket** (`research-*`, `plan-*`, `milestone-*`) that the merger
reports as *conflict* has no ticket to reject. Dispatch a fresh agent with the same role
file on the same branch, with the merger's report as the reasons, then a merger again.
If it fails a second time, leave the branch in place, carry on with whatever can be
worked, and name the branch in your next message to the human.

## Briefs

A brief is everything the agent gets. Keep it to this, leaving out lines that do not
apply:

```text
You are the <role> for this project. Read .loop/LOOP.md and .loop/roles/<role file>.md
first and follow them.
Ticket: tickets/<state>/<file>
Branch: <branch>
Worktree: .loop/worktrees/<branch>
Reasons to address: <a reviewer's or merger's reasons, word for word>
Follow-ups to file: <a reviewer's follow-ups, word for word>
Mode: ticket files only
Feedback: <the human's words on a milestone, word for word>
Report in at most five lines.
```

A reviewer gets the ticket, branch and worktree and nothing else. Never pass it the
implementer's report or opinion. Dispatch each role with the model and effort the
config gives for it.

## Start of a milestone

A milestone whose `Planned` is `not yet` has no tickets written for it. Dispatch an
agent with the `researcher` model and `.loop/roles/milestone-start.md` as its role
file, then a merger for its branch. Then take turns as usual.

## End of a milestone

A milestone is finished when its `Planned` is set and no ticket of that milestone, or
of a milestone signed off earlier, is in `open/`, in `in-progress/`, or in `review/`
with an `owner` other than `human`. Tickets
in `needs-input/`, and tickets in `review/` that wait on the human, do not hold it
open; they go in the pack.

1. Dispatch an agent with the `implementer` model and `.loop/roles/milestone-pack.md`
   as its role file, then a merger for its branch.
2. **If `pause_at_milestone` is true**: start the project yourself with the `run`
   command, in the background, through the queue if it is a heavy command (L9). Tell
   the human where the pack is and where the project is running, and stop. This is
   the loop's one planned stop. When the human next speaks, stop the project before
   anything else.
   **If it is false**: the pack agent has recorded the milestone as signed off
   unattended. Go to step 4.
3. **When the human responds**: dispatch a researcher with their words as `Feedback`,
   then a merger for its branch. It turns feedback into tickets and doc changes in the
   same milestone, and records a sign-off if one was given. Work the new tickets. Come
   back to this step each time the human responds, until the milestone is signed off.
4. The next milestone is now current. Go to "Start of a milestone".

## When to stop

Stop only when no ticket can be worked and nothing is in flight: every remaining ticket
is in `draft/`, in `needs-input/`, waiting on the human in `review/`, or blocked by one
of those. Your final message lists what waits on the human and where. A question, a
failed review or a failed merge is never a reason to stop: park it and pick the next
ticket.
