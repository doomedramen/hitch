# The loop

How work runs in this project. Every agent reads this file before it does anything.
Rules have IDs so that a review can cite them ("violates L2").

If `.loop/local.md` exists, read it next. It lists what this project does differently
from the rules below, and it wins (L15).

## Where things are

| Path | Holds |
|---|---|
| `docs/` | What the project is and must do. Start at `docs/README.md`. |
| `docs/decisions/` | Decisions, who made each one, and the procedure for making one. |
| `docs/research/` | The research agenda (`README.md`) and the findings from research turns. |
| `ROADMAP.md` | The milestones, in the order they are built. |
| `STATUS.md` | What is built, what is in flight, what waits on the human. |
| `tickets/` | Every piece of work. Format and states: `tickets/README.md`. |
| `milestones/` | One review pack per finished milestone. |
| `.loop/config.toml` | Commands, settings, and the model for each role. |
| `.loop/roles/` | The brief for each role. |
| `.loop/local.md` | Where this project differs from the loop's defaults. Present only if it does. |
| `.loop/worktrees/` | One git worktree per branch in flight. Not committed. |
| `.loop/state.toml` | The orchestrator's turn counter. Not committed. |
| `.agent-notes/inbox.md` | Thoughts the human dropped in while the loop ran. |

## Rules

- **L1. Docs win.** The docs say what the project must do. Where code and docs disagree,
  the code is wrong. If you believe the doc is the one that is wrong, that is a decision
  (L5), not a silent edit.
- **L2. A change carries its doc change.** Work that changes behaviour updates the docs
  that describe it, in the same ticket and the same branch. A review rejects work whose
  docs no longer match it.
- **L3. Every piece of work is a ticket.** Work without a ticket does not happen. A
  ticket is written for a reader who has none of your context.
- **L4. Record as you go, and keep going.** A gap in the docs, a bug, something that
  slowed you down, work that is out of scope for your ticket: file a ticket for it in
  `tickets/open/`, then finish your own ticket. One ticket closing may open ten. That
  is expected.
- **L5. Decide before you ask.** Run the decision procedure in
  `docs/decisions/README.md`. If the docs support an answer, decide, record the decision
  as agent-made, and carry on. The human reviews agent-made decisions at the milestone.
- **L6. A question never stops the loop.** When only the human can answer, the ticket is
  parked in `tickets/needs-input/` with the question written in it, and work moves to
  another ticket.
- **L7. A fresh agent for every job.** Each ticket, each review, each merge and each
  research turn gets a new agent with no earlier context. Nobody reviews their own work.
- **L8. One ticket, one worktree, one branch.** Work happens in a git worktree under
  `.loop/worktrees/`, on a branch named after the ticket. The main checkout is written
  only by the merger, which lands branches, and the orchestrator, which keeps ticket
  state (L14), and never by both at once.
- **L9. Heavy commands go through the queue.** The commands listed under `[heavy]` in
  `.loop/config.toml` (running the project, long test suites) are run only through the
  queue named there, by every role: put its `prefix` in front of the command. Several
  agents share this machine. Two copies of a heavy job make both slow, and that
  slowness is not a bug in the project. Time spent waiting in the queue is not run
  time.
- **L10. Evidence, not conclusions.** A report or a ticket log names the exact command
  that was run and its result. "Tests pass" with no command is not evidence.
- **L11. The checks gate done.** The commands under `[commands]` in `.loop/config.toml`
  must pass before a ticket is merged. A failing check is never skipped, silenced or
  retried until green without a recorded reason.
- **L12. State lives in files; reports are short.** Everything the loop needs to resume
  is in `tickets/`, `ROADMAP.md`, `STATUS.md` and `.loop/`. An agent's final report to
  the orchestrator is at most five lines: ticket, outcome, branch, evidence, anything
  parked. Detail goes in the ticket log.
- **L13. A milestone is the human's review gate.** When a milestone's tickets are done,
  the loop builds a review pack and waits for the human to sign off. Later milestones
  must not be built on work the human has not looked at.
- **L14. A ticket's state lives on `main`.** Its folder and its frontmatter are changed
  on `main` only, by the orchestrator, so that every agent sees one truth about who
  holds what. On a branch, an agent ticks criteria and appends to the ticket's log, and
  may add new ticket files. Two exceptions: the merger closes a ticket as part of
  landing its branch, and a researcher may close or merge tickets in `open/` and
  `draft/`.
- **L15. Local rules win.** `.loop/local.md` records anything this project does
  differently from this file: something of its own that the human chose to keep, or a
  rule they added. Where `local.md` disagrees with this file or with a brief,
  `local.md` wins. The briefs use the loop's names for files, ticket states and ticket
  fields; where `local.md` gives one a different name here, use that name. Anything
  `local.md` does not mention follows this file exactly.
