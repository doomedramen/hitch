# Roles

The loop has five roles. Each is a fresh agent with its own brief in this folder. The
model and effort for each role are in `.loop/config.toml`, under
`[harness.<your harness>.roles]`.

| Role | Does | Needs |
|---|---|---|
| `orchestrator` | Picks tickets, dispatches the other roles, reads their short reports. Does no ticket work. | Mid-range. It runs all session and writes every brief. |
| `implementer` | Works one ticket in its own worktree. | Strong. |
| `reviewer` | Reviews one finished ticket. Read-only. | Strongest in normal use. It is the only quality gate between milestones. |
| `merger` | Merges one approved branch into `main`. | Mid-range, low effort. The work is mechanical. |
| `researcher` | Runs one research turn: references, note inbox, ticket hygiene. | Same as the implementer unless set apart. |

Two more briefs in this folder are not roles of their own. `milestone-start.md` is run
with the researcher's model when a milestone becomes current. `milestone-pack.md` is
run with the implementer's model when a milestone is finished.

## Choosing models

The config holds family names only, never a version. A family name means the newest
model of that family that the harness offers. Where a harness needs a full model ID,
resolve the family to its newest version when you dispatch.

Suggested starting points. They are suggestions: families get renamed, and the human's
answer always wins.

| Role | Claude | Codex | Effort |
|---|---|---|---|
| orchestrator | Sonnet | Terra | medium |
| implementer | Opus | Sol | high |
| reviewer | Opus | Sol | high |
| merger | Sonnet | Luna | low |
| researcher | Opus | Sol | high |

The top family of each harness (Fable, Astra) is left out on cost. It is the natural
upgrade for the reviewer when a project needs it.

## When the config has no section for your harness

This happens the first time the project is opened in a different harness. Do this
before any other loop work:

1. List the models you can dispatch to.
2. For each role, ask the human which model and which effort to use. Offer a suggestion
   from the "Needs" column and the models you have. If the harness has no effort
   setting, do not ask for effort.
3. Write the answers as a new `[harness.<name>.roles]` section. Leave other harnesses'
   sections as they are.

Do the same for any single role whose configured family you do not recognise.
