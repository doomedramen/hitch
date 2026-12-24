# Docs

These documents say what the project is and what it must do. They are living: they
change whenever the project does (L2), and they are kept complete enough that an agent
with nothing but these files can work a ticket without asking. Where code and docs
disagree, the docs are right (L1).

## Map

| Doc | Holds |
|---|---|
| [`goals.md`](goals.md) | What the project is for, who uses it, and the priority order. |
| [`knowledge.md`](knowledge.md) | What is in scope and out of scope, and every feature, piece of functionality, idea and rejected option, each with a short explanation. |
| [`open-questions.md`](open-questions.md) | Questions still to put to the human while the project is being specified. Empty once the spec is signed off. |
| `assets/` | Sketches, diagrams and mockups that explain an agreed item, linked from the doc they belong to. |
| [`architecture.md`](architecture.md) | The parts, how they fit, the stack, and the constraints. |
| `features/<name>.md` | One file per feature: behaviour, inputs and outputs, states, errors, acceptance. |
| [`decisions/`](decisions/README.md) | Decisions, who made them, and the decision procedure. |
| [`research/`](research/README.md) | The research agenda (what research turns look at) and the findings. Background, not requirements. |

### Also here

| Doc | Holds |
|---|---|
| [`features/json-output.md`](features/json-output.md) | The `--json` contract, with a real example of every document. A test holds its command list to `src/cli.rs`. |
| [`../AGENTS.md`](../AGENTS.md) | The detailed architecture map, conventions and gotchas for working in the code. |
| [`../README.md`](../README.md), [`../SKILL.md`](../SKILL.md) | The user guide and the condensed command reference. |
| [`../DEVELOPMENT.md`](../DEVELOPMENT.md) | Development setup, CI and the release process. |
| [`merge-conflict-handling-plan.md`](merge-conflict-handling-plan.md) | The original design of conflict handling. Partly overturned by the [2026-12-24 decision](decisions/2026-12-24-clashes-are-fixed-in-the-branches.md). Cited from source comments. |
| [`github-pr-workflow-plan.md`](github-pr-workflow-plan.md) | Design of the GitHub pull request workflow (`hitch pr`, `hitch doctor`). |
| [`hitch-setup-commands-plan.md`](hitch-setup-commands-plan.md) | Plan for the `hitch setup` command family. |

History, not requirements. Paths in these are as of when they were written:

| Doc | Holds |
|---|---|
| [`explainable-ux-spec.md`](explainable-ux-spec.md) | The original explainable-UX spec, a verbatim copy. |
| [`superpowers/plans/`](superpowers/plans/) | Finished implementation plans. |
| [`derived-vcs-spec.md`](derived-vcs-spec.md) | A shelved design for a separate version control system. |

## Areas

The values a ticket's `area` field may take. Add an area here before using it.

- `environments`: init, add, set, remove, lock, unlock
- `promote`: promote, demote
- `rebuild`: composing and publishing an environment, recovery
- `release`
- `conflicts`: conflicts, resolve
- `inspection`: status, why, log, tree
- `approvals`
- `github`: pr, setup, guard, doctor
- `housekeeping`: cleanup, push, branch, completion, global flags, JSON output
- `docs`: README, guides, install instructions
- `delivery`: CI, releases, supported systems
- `desktop`

## Writing a doc

- Write what is true or required now, in the present tense. History belongs in
  decisions and tickets.
- One fact lives in one place. Link to it from elsewhere; do not copy it.
- A feature doc is complete when an implementer could build the feature from it and a
  reviewer could check the result against it.
- Mark anything not yet decided as `OPEN:` with a link to its `needs-input` ticket.
  Mark anything inferred from existing code and not yet confirmed by the human as
  `INFERRED:`.
