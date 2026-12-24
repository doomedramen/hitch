# How reliable is fixing a clash in the environment?

- **Topic**: should a refused `hitch promote` point to `hitch resolve`?
- **Question**: does a fix made with `hitch resolve` last, and can the developer see what
  happened, when other people keep working?
- **How**: Hitch 2.0.1 debug build, throwaway repositories, no origin. `login` and `search`
  change the same line of `app.js`; a third branch, `cara`, arrives at different times.

## Found

| Case | Result |
|---|---|
| Ben resolves the clash | `dev` has both. The developer edits the line, so nothing is automatic |
| Cara then promotes an unrelated branch | The fix disappears: `search` is held again, even when recorded |
| Anyone runs a plain `hitch rebuild dev` | The same. Only `--replay-resolutions` reapplies a recording |
| Rebuild with replay, or `qa` with replay | The fix is reapplied, also when Cara edited another line of the file |
| `search` gets any later edit in the same file | The recording no longer matches, and `search` is held |
| Cara promotes an unrelated branch while Ben resolves | Works: the result has all three |
| Anna pushes to `login` while Ben resolves | Ben's result silently leaves out her new commit. Hitch reports success |
| Cara also clashes on that line, listed after `search` | `--continue` fails until `cara` changes |
| Ben resolves wrongly and drops Anna's line | Published with no warning and no view of the difference |
| `hitch release dev main` after the fix | Refused. A release never reuses a resolution |

## Another way that lasts

Ben merges `login` into `search`, fixes the line, runs `hitch demote login dev`, then
`hitch promote search dev`. `dev` has both, and `hitch release dev main` works. The fix is an
ordinary commit on `search`. The cost: `search` now carries `login`, so the two ship together.

## What it means

A fix made only in the environment is temporary. The team must fix the branches before a
release anyway. Making the environment fix dependable needs remembered resolutions replayed on
every rebuild, a check that no input moved, and a visible difference before publishing.
