# Decisions

This folder records the decisions that shape the project, and who made each one. It
also holds the procedure an agent follows when the docs do not answer a question.

## The decision procedure

When you hit a question the ticket and docs do not answer, run these steps in order
before you put the question to the human.

1. **Is it already decided?** Search `docs/` and this folder. An existing answer wins,
   even if you would have chosen differently.
2. **Does the priority order settle it?** `docs/goals.md` lists the project's
   priorities in order. When two options trade one priority against another, the higher
   one wins. Say which priority decided it.
3. **Do the docs imply it?** If a feature doc, the architecture, or an earlier decision
   points to one option as the consistent one, take it.
4. **Decide and record.** If steps 2 or 3 gave an answer, write a decision record
   marked `made-by: agent`, then carry on with your ticket. A recorded decision that
   follows from the docs is worth more than a question parked on the human.
5. **Escalate only when the answer would do one of these:**
   - change a goal, the scope, or a milestone;
   - make a product choice the user will see that the docs do not imply (naming, look,
     wording, pricing, what a feature does);
   - contradict a decision marked `made-by: human`;
   - be hard to undo: deleting data, a public release, a published interface;
   - cost money, or need an account, a secret or hardware you do not have.

   To escalate, park the question in `tickets/needs-input/` (L6) with the options you
   considered and the one you would choose. Then work on something else.

## A decision record

One file per decision: `<YYYY-MM-DD>-<kebab-slug>.md`. There is no counter, for the
same reason tickets have none.

```markdown
# <the decision, as one sentence>

| Field | Value |
|---|---|
| Date | YYYY-MM-DD |
| Made by | human / agent |
| Ticket | <ticket filename> |
| Status | accepted / to review / overturned by <file> |

## Decision

What was decided, exactly.

## Why

The rule, priority or doc it follows from.

## Alternatives considered

Each option that was not taken, and why not.

## Consequences

What this now requires or rules out, and which docs were updated.
```

An agent-made record starts with status `to review`. The human reviews those at the
milestone gate and sets them to `accepted`, or overturns them. A human-made record
starts as `accepted`. A record is never edited to say something else: a change of mind
is a new record that overturns the old one.
