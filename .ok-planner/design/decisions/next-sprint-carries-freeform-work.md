---
decision: next-sprint-carries-freeform-work
---

# The next sprint carries freeform work as if it had planned it

## Choice

The next sprint's Reconcile lists each approved freeform edit whose
file still matches its recorded blob as approved, and asks the owner
nothing about it; a later change to that file goes through the batch
from the recorded blob. Reconcile carries each file an approved edit
wrote as a delta of the sprint, its body the file as it stands, so the
sprint's sign-off review reads it as it reads a delta the sprint
drafts, and each correction or clarification the review finds changes
that body. Reconcile also writes one work item per freeform request,
marked as built, naming the request, the commits or files that built
it, and the stories it realizes. Before the sprint builds, its code
planner reads the freeform code and asks whether it is the code it
would have planned. Where the code is plainly inefficient, frail, or
hard to maintain, or rebuilds something the project already has, the
planner plans a refactor or rewrite, and the sprint builds it. The
test scope takes the carried stories with no offer, as it takes the
sprint's own. Execution writes the sprint's base as the closing commit
of the newest closed sprint, passing over every refactor-ops run, or
the current commit where the closed-record ledger lists none or the
sprint is itself a refactor-ops run, whose certification returns each
file it changed outside its bounds to the base (see also: closing-
commit-baseline), so sprint certification reviews every change since
the last sprint and drives the carried stories. Certification reads
each refactor-ops run's closing commit inside that change as process
work that run's certification already certified, and reviews only the
rest. The certification close-out removes the record entries the
sprint carried (see also: freeform-work).

## Rationale

The freeform session pays for no sign-off review, no code planning, no
notes review, and no tests, so it stays fast; the next sprint pays for
them once, over everything built since the last sprint. The owner's
approval in the moment is not a sign-off review, and reviewers often
find corrections and clarifications in edits made that way, so the
carried edits face the review the sprint's own deltas face. Reviewing
the code at planning rather than at certification lets a needed rewrite
become planned work the owner approves, since certification's fixers
fix defects and do not redesign. Tests with no offer hold the carried
stories to the bar the sprint's own stories meet; an offer the owner
declines leaves them untested. Reaching the base back makes
certification read code that no review read before.

## Alternatives

- Sign-off review, code planning, and notes review before the freeform build — the freeform session costs what a sprint costs.
- Accept the carried corpus edits as approved, with no sign-off review — the owner's quick read is the only check those edits get.
- Review the code only at certification — a needed rewrite arrives as unplanned work no fixer may do.
- Offer the carried stories' tests — the owner can decline, and the freeform work stays untested.
- Keep the base at the commit execution starts from — certification never reads freeform code.

