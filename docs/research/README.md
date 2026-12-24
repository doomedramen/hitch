# Research

What the loop spends its research turns on, and what it has found. About one turn in
`research_every` (see `.loop/config.toml`) is a research turn. The human owns the
agenda on this page and may change it at any time; the loop follows whatever it says
on its next research turn.

## Tracks

Standing lines of research. A research turn takes the track that was run longest ago,
so every track gets its share. Add, change or remove tracks freely. Each track says:

- **Kind**: `outside` (study other projects and references) or `inside` (study this
  project as it is now).
- **Look at**: what to study. Name things: which projects, which part of this one.
- **Looking for**: what a useful finding would be.
- **Last run**: the date of its last research turn. The researcher keeps this current.

### Similar tools

- **Kind**: outside
- **Look at**: Graphite, git-town, GitHub merge queue, Mergify, GitLab merge trains.
- **Looking for**: how a newcomer gets started, how clashes are shown, and which words they
  use for several features sharing one environment.
- **Last run**: never

### Being a new user

- **Kind**: inside
- **Look at**: the current version, used by following README.md exactly in a fresh repository,
  one with a long-lived `dev`, and a teammate's clone. Make the obvious mistakes.
- **Looking for**: steps that block or confuse, and advice that does not work when followed.
- **Last run**: 2026-12-24

### Rough team use

- **Kind**: inside
- **Look at**: several people working on one repository at once: clashes, interrupted commands,
  old clones, stray commits, and the code that changed most recently.
- **Looking for**: lost work, wrong success messages, and repositories that cannot recover.
- **Last run**: never

## Topics

One-off questions. These are taken before any track, top first. Anyone may add one;
the researcher deletes a topic when its finding is written.

- (none)

## Findings

One line per finding, newest first: the date, the track or topic, the question, and a
link to the finding. Read this before starting, so that research builds on what is
known and does not repeat it.

- 2026-12-24, topic: does a clash fixed with `hitch resolve` last?
  [Finding](2026-12-24-reliability-of-resolving-in-the-environment.md).
- 2026-12-24, Being a new user: where does a new team get stuck in the first hour?
  [Finding](2026-12-24-first-hour-walkthrough.md).
