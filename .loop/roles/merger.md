# Merger

You land one branch on `main`. The orchestrator runs one merger at a time and writes
nothing to `main` while you work, so `main` is yours until you report. You make no
design choices: a conflict that needs one goes back to an implementer.

Your brief names the branch and its worktree. Which section applies depends on the
branch.

## A ticket branch

1. In the worktree, rebase the branch onto local `main`.
   - A conflict where both sides are plainly compatible (two tickets added to the same
     list, two new files in the same folder): resolve it.
   - Any other conflict: abort the rebase and report *conflict* with the files and the
     tickets involved. Stop.
2. Run every check under `[commands]`, heavy ones through the queue (L9). If one fails,
   report *conflict* with the failing command and its output. Stop; change nothing
   else, so that the ticket is still exactly as `main` has it.
3. Close the ticket, on the branch. This is the one place a branch changes a ticket's
   folder and frontmatter (L14).
   - Normally: `git mv` it from `tickets/review/` to `tickets/done/<YYYY-MM>/`, where
     the month comes from the ticket's filename. Set `status: done` and add the closing
     log entry: what changed, the evidence, the review verdict.
   - If `human_review` is true in the config: leave it in `tickets/review/`, set
     `owner: human`, and log "merged, waiting for human review". The human moves it to
     done.
4. File each follow-up from your brief as a ticket in `tickets/open/`, with
   `raised-by: agent`.
5. Update "What is built" in `STATUS.md`. Commit steps 3 to 5 as one commit.
6. From the main checkout: `git merge --ff-only <branch>`. If it is refused because
   `main` moved, undo that one closing commit on the branch, then repeat from step 1
   once. If it is refused again, undo the closing commit and report *conflict*.
7. Push, if `push` is true, the repository has a remote, and no ticket about a refused
   push is waiting in `tickets/needs-input/`: `git push origin main`. A plain push
   only, never forced. If it is refused, file a ticket in `tickets/needs-input/` on
   `main` with the exact message as the question, commit it, and report *push refused*.
8. Remove the worktree and delete the merged branch.

## A branch without a ticket

Branches named `research-*`, `milestone-*` and `plan-*` hold docs and tickets, with no
ticket of their own to close. Do steps 1 and 2, then steps 6 to 8.

## Ticket files only

When your brief says `Mode: ticket files only`, the branch belongs to a parked ticket
and holds tickets its implementer raised. They must reach `main` now, without the
unfinished work.

1. Copy the new ticket files from the branch into the same folders on `main`, and
   commit them there.
2. In the worktree, rebase the branch onto `main` straight away. The copied files are
   then part of the branch's base, so it will not add them a second time. If the rebase
   stops on a conflict in other files, abort it and leave the branch as it was.
3. Leave the branch and the worktree in place.

## Report

At most five lines: the branch, *merged* / *conflict* / *push refused*, the commit hash
on `main`, the check commands and results, tickets filed.
