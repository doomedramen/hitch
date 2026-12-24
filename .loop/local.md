# Local rules

What this project does differently from the loop's defaults. Read this straight after
`.loop/LOOP.md`. Where it disagrees with that file or with a brief in `.loop/roles/`,
this file wins (rule L15). Anything not listed here follows the loop exactly. A refresh
of the loop never replaces this file, and the human may edit it at any time.

## Rules that differ

- **Added: commit messages.** Never add a co-author line to a commit.

## Checks the loop must respect

- `lefthook.yml` defines a pre-commit hook (format, clippy, `cargo audit`,
  `cargo check`) and a pre-push hook (`just build`, `just test`). Each runs only where
  `lefthook install` has been run. Never bypass one with `--no-verify`.
- CI (`.github/workflows/ci.yml`) runs on every push to `main`, including the full suite
  on macOS and Windows. Pushing a version tag publishes a release: only the human runs
  `just release`, `just release-tag` or `just release-desktop`.
- `tests/integration/json_support_tests.rs` reads `docs/features/json-output.md` by
  path and compares its command list with `src/cli.rs`.

## Decided at adoption

2026-12-24, by the human:

- Migrate everything to the loop's way. The two living architecture docs moved to
  `docs/architecture.md` and `docs/features/json-output.md`. Finished plans and specs
  stay where they are, because source comments cite them, and `docs/README.md` maps
  them.
- Work lands by the loop's merger, fast-forward to `main`, not through hitch's own
  `dev` environment.
- There were no existing tickets to migrate.
- Models: Sonnet for every role except the reviewer, which is Opus. This is a deliberate
  exception to the human's general rule that subagents use Sonnet or lower.
