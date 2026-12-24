# `hitch promote` refuses a clash, and the team fixes it in their branches

| Field | Value |
|---|---|
| Date | 2026-12-24 |
| Made by | human |
| Ticket | none (spec interview) |
| Status | accepted |

## Decision

A promote whose branch would be held is refused and declares nothing. The refusal names the
files and the other branch. When the other branch is a peer, it prints two choices:

1. Change the new branch so that it no longer clashes.
2. Merge the peer into the new branch, fix the clash there, demote the peer, and promote the
   new branch. The two then ship together, and the message says so.

## Why

The human's choice in the spec interview, after a test of the alternative
([finding](../research/2026-12-24-reliability-of-resolving-in-the-environment.md)). The fix is
an ordinary commit that can be reviewed, and it lasts through later rebuilds and a release.

## Alternatives considered

- Point to `hitch resolve`, and let it declare the new branch. Tested and turned down: the fix
  disappears when someone else promotes, and a release ignores it. The human does not want
  Hitch to act as a black box.
- Declare the branch and hold it, as a rebuild does.
- Refuse by default, with a flag to hold.

## Consequences

The advice to rebase onto a peer goes away, because it leads to the same refusal and carries
the peer's commits along. `docs/features/promote-demote.md` describes the new message.
