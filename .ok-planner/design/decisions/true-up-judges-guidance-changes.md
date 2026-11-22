---
decision: true-up-judges-guidance-changes
---

# True-up judges each guidance change and records a refactor-ops run as owed

## Choice

Where a true-up plan would rewrite a vendored guidance file the ops
machinery follows, such as the testing standard, the stack helpers'
reference, the suite command's contract, or the test rules in the
vendored skills, diagnose names the area and the command that shows
the change from the vendored copy to the carried one. The agent running
the front door reads each change against criteria the administration
document states, which ask one thing: whether following the change
means rewriting the project's tests, test support, suite command, or
stack tooling (see also: ops-machinery). A new unit the machinery must
form, a new field the suite command must read, or a new check the
machinery must pass meets the criteria, and a rewording does not.
Under `testing.enabled` `off`, a change to the testing standard alone
makes no run owed. The
front door's report names each call and its reason, and the owner may
overrule it there.

Where the agent finds a run owed, true-up writes a committed record in
the estate naming the area, the suite version, and the reasons. Every
later front-door report recommends `/refactor-ops` in one line while
the record stands, and `/refactor-ops` clears it once its
certification passes. A project bootstrapped with tests already in its
tree, which has no earlier vendored copy to compare, gets the record
once.

## Rationale

The vendored copy in the project is the guidance the project trues up
from, and the payload carries the guidance it trues up to, so true-up
holds both texts at the one moment the difference shows. An agent that
reads the change can tell a change the machinery must follow from a
rewording case by case, as it already judges the prose lines true-up
flags (see also: true-up-prose-flags-judged-by-the-agent). A record
keeps the call standing after the vendored copy is rewritten: an owner
who skips the run still sees the recommendation on the next true-up,
which changes no guidance and could not make the call again.

## Alternatives

- A guidance version per area that each release raises by hand where
  the machinery must follow: the person cutting the release judges a
  change against no project's machinery, and a project needs a rule
  and a check to keep the numbers honest.
- A digest of the guidance files: any edit, a reworded sentence
  included, makes a run owed.
- An intake issue per guidance change: the intake fills with upkeep no
  owner needs to judge.
- No record, only a recommendation in the true-up that rewrote the
  file: an owner who skips that run never sees it again.
